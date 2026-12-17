# Aether

A distributed rate limiter and API gateway in Rust, built on Tokio and Hyper.

Aether sits in front of your services and routes requests to pools of upstreams. It enforces one rate limit across every gateway node, and it is designed to keep serving when an upstream, Redis or another gateway node fails.

> **Status: early development.** The repository currently holds only the project skeleton. This README describes the target design; the [roadmap](#roadmap) tracks what is actually built.

## Features

All of these are planned. See the [roadmap](#roadmap) for progress.

- **Reverse proxy:** path-prefix routing to upstream pools, with streamed bodies and timeouts.
- **Distributed rate limiting:** limits per API key or IP, shared across nodes through Redis, with a local fallback.
- **Load balancing:** round-robin, least-connections and power-of-two-choices.
- **Resilience:** active health checks, passive outlier ejection, a circuit breaker per upstream, and retries with backoff for idempotent methods only.
- **Observability:** Prometheus metrics and structured logs.
- **Hot reload:** config changes apply without dropping connections.

## Architecture

```mermaid
flowchart LR
    C[Clients] --> G1[Aether node 1]
    C --> G2[Aether node 2]
    C --> G3[Aether node 3]

    G1 & G2 & G3 <-->|shared limits| R[(Redis)]

    G1 & G2 & G3 --> U1[Upstream A]
    G1 & G2 & G3 --> U2[Upstream B]
    G1 & G2 & G3 --> U3[Upstream C]
```

Nodes share rate-limit state through Redis. Health, breaker and load-balancing state stays local to each node.

Each request passes through these steps:

1. **Route:** match the path prefix to an upstream pool.
2. **Rate limit:** check the local token bucket, then the shared window in Redis. Over the limit, return `429`.
3. **Balance:** pick an upstream that is healthy and whose breaker allows traffic.
4. **Proxy:** stream the request and response, retrying idempotent methods on failure.
5. **Record:** update metrics, breaker state and outlier detection.

## Design

### Rate limiting

| Layer | Algorithm | Purpose |
|---|---|---|
| Local | Token bucket in a `DashMap` | Rejects obvious excess without a network call |
| Shared | Sliding window in Redis | Enforces one limit across all nodes |

The shared check runs as a Lua script. Redis executes scripts atomically, so two nodes cannot both read the same count and both admit a request that only one of them should.

Rejected requests get a `429` with `Retry-After` and `X-RateLimit-*` headers.

**When Redis is down**, behaviour depends on config:

- **Fail open:** keep serving under each node's local limit. The limit is no longer shared, so total accepted traffic can exceed it, up to the sum of the local limits.
- **Fail closed:** reject rate-limited requests until Redis returns.

### Load balancing

| Strategy | Behaviour | Good fit |
|---|---|---|
| Round-robin | Cycles through upstreams | Similar upstreams and request costs |
| Least-connections | Picks the fewest in-flight requests | Uneven request durations |
| Power-of-two-choices | Samples two at random, picks the less loaded | Many upstreams, or several gateways balancing independently |

### Circuit breaker

Each upstream has its own breaker, so one failing instance does not take its pool down.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures reach threshold
    Open --> HalfOpen: cooldown elapses
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
```

### Hot reload

The active config sits behind an `ArcSwap`. A reload swaps in the new config atomically: requests in flight finish on the old one, and new requests use the new one.

## Configuration

Aether will read its routes, pools and limits from `gateway.toml`. This is a draft, and key names may change:

```toml
[server]
listen = "0.0.0.0:8080"

[redis]
url = "redis://redis:6379"
on_failure = "open"          # "open" = use local limits, "closed" = reject

[[routes]]
prefix = "/api/users"
pool = "users"
timeout_ms = 2000
rate_limit = { key = "api_key", requests = 100, window_secs = 60 }

[pools.users]
strategy = "p2c"             # "round_robin", "least_connections" or "p2c"
upstreams = ["http://upstream-1:9000", "http://upstream-2:9000"]
```

## Getting started

You need a Rust toolchain that supports the 2024 edition (1.85 or later).

```sh
git clone https://github.com/Navn2025/Aether.git
cd Aether
cargo build
cargo test
```

A Docker Compose setup with three gateway nodes, Redis and three mock upstreams is on the roadmap.

## Planned layout

```text
src/
  main.rs              start-up, config load, server
  config.rs            routes, pools, limits, hot reload
  proxy.rs             reverse proxy and routing
  balancer.rs          load-balancing strategies
  health.rs            active checks and outlier ejection
  breaker.rs           circuit breaker
  metrics.rs           Prometheus metrics and tracing
  ratelimit/
    local.rs           in-memory token bucket
    redis.rs           distributed sliding window
tests/                 integration tests against mock upstreams
bench/                 load-test scripts and results
docker-compose.yml
gateway.toml
```

**Main crates:** `tokio`, `hyper` and `hyper-util` (proxy), `axum` (admin API), `redis`, `dashmap`, `arc-swap`, `serde` and `toml`, `tracing`, `metrics`.

## Testing and benchmarks

Beyond unit and integration tests, these failure scenarios will run against the three-node setup:

| Scenario | Expected result |
|---|---|
| Traffic spread across 3 nodes | Total accepted is close to the limit, not 3× the limit |
| Redis stops | Nodes switch to local limits without returning errors (fail-open mode) |
| An upstream stops | Its breaker opens and traffic moves to healthy upstreams |
| A gateway node stops | The remaining nodes keep serving and enforcing the shared limit |

Load tests will use [`oha`](https://github.com/hatoo/oha). Throughput, added p99 latency and recovery times will be published in `bench/results.md` once measured.

## Roadmap

- [x] Project skeleton
- [ ] Reverse proxy, routing and config
- [ ] Local token bucket and Redis sliding window
- [ ] Load balancers and health checks
- [ ] Circuit breaker, retries and Redis fallback
- [ ] Metrics and tracing
- [ ] Docker Compose setup and integration tests
- [ ] Benchmarks and failure tests
- [ ] Hot config reload

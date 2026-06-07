---
name: rust-microservice-development
description: Use when building, reviewing, hardening, debugging, or deploying Rust microservices and distributed Rust services, especially axum, tokio, sqlx, DDD/domain-driven design, CQRS, event sourcing, HTTP/gRPC, Docker, tracing, OpenTelemetry, redundancy, fault isolation, type-safe contracts, or production-readiness work for long-running, performance-sensitive systems.
---

# Rust Microservice Development

## Overview

Use production-first judgment for Rust services: make the service correct, observable, and operable before optimizing. Prefer the repository's existing conventions; introduce these defaults only when the project has no stronger local pattern.

## First Pass

1. Inspect `Cargo.toml`, workspace layout, runtime (`tokio`, `async-std`), web framework, database crates, Docker/Kubernetes files, CI, and existing tests.
2. If designing from scratch, check whether Rust is the right tool:
   - Use Rust for high-performance gateways/proxies, real-time processing, resource-constrained services, FFI-heavy systems, and long-running reliability-sensitive services.
   - Recommend Go, Java, or another faster-iteration stack for simple CRUD, fast-changing business workflows, or teams with no Rust experience.
3. If the service has meaningful business rules, identify the domain language before designing tables or handlers: entities, value objects, aggregate boundaries, commands, events, and read models.
4. Identify the failure model before recommending architecture: which nodes, dependencies, requests, queues, or partitions can fail while the system still meets its goal?
5. Establish a verification baseline before changing behavior: usually `cargo fmt --check`, `cargo clippy --all-targets --all-features`, and `cargo test`. Adapt to the repo's CI commands.
6. When changing behavior, add or update tests first. Rust unit tests, integration tests, and handler-level tests are cheap compared with debugging production async behavior.

## Default Choices

| Concern | Default | Use something else when |
| --- | --- | --- |
| Web framework | `axum` on `tokio`, with `tower`/`tower-http` middleware | The repo already uses `actix-web`, `poem`, or another framework consistently |
| Errors | Service-owned `AppError` plus `IntoResponse`; `thiserror` for typed errors | Use `anyhow` only at binary/bootstrap edges, not request boundaries |
| Domain model | DDD-lite with value objects, small aggregate roots, strong IDs, enum domain events, and explicit invariants | Simple CRUD has no meaningful domain rules yet |
| Database | `sqlx` with migrations, checked queries, and explicit pool config | The project already standardizes on Diesel, SeaORM, or another data layer |
| Service calls | HTTP + JSON first, reusable clients, timeouts, and clear error mapping | Use gRPC/`tonic` for bidirectional streaming, extreme serialization throughput, or strict cross-language IDL |
| Resilience | Redundant instances, health thresholds, bounded retries, and failure isolation | A single-process tool or batch job has no distributed availability requirement |
| Observability | `tracing`, request spans, `/health`, `/readiness`, metrics, and OpenTelemetry where distributed tracing matters | Keep simpler logging only for non-production tools |
| Deployment | Multi-stage Docker build, dependency caching, slim runtime image, non-root user | Native deployment or serverless target has its own packaging model |

## Resilience Architecture

Design for partial failure from the beginning.

- Avoid single-instance assumptions for production services. Document the minimum healthy replicas or shards required to serve traffic.
- Define success thresholds for degraded operation: for example, whether the system can continue when one region, shard, queue, or dependency is unavailable.
- Keep failure domains small. One endpoint, dependency, tenant, background worker, queue partition, or database pool exhaustion should not cascade through unrelated traffic.
- Use load balancing, readiness checks, circuit breakers, bounded retries, backoff, rate limits, and bulkheads where they match the repo's stack.
- Treat fallback behavior as product behavior. Specify stale reads, cached responses, partial results, or fail-closed decisions explicitly.
- Prefer idempotent commands and stable request IDs for retryable operations.

Ask during design and review: "If this component fails, what still works, what stops, and how does the caller know?"

## Error Handling

Treat error handling as the main reliability boundary.

- Define one service-owned `AppError` enum for request-facing failures.
- Implement `IntoResponse` so handlers can return `Result<Json<T>, AppError>`.
- Avoid `Box<dyn Error>` at handler/service boundaries; it hides semantics from the compiler.
- Do not use `unwrap()` or `expect()` on request paths. Convert to typed errors with context.
- Map failures by HTTP meaning: validation `400`, auth `401/403`, not found `404`, conflict `409`, dependency/database unavailable `503`, and unknown internal failures `500`.
- Log full internal context, error chains, and span fields; return safe, short client messages.

```rust
use axum::{
    http::StatusCode,
    response::{IntoResponse, Response},
    Json,
};
use serde::Serialize;
use thiserror::Error;
use tracing::error;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("validation failed: {0}")]
    Validation(String),
    #[error("resource not found")]
    NotFound,
    #[error(transparent)]
    Db(#[from] sqlx::Error),
}

#[derive(Serialize)]
struct ErrorBody<'a> {
    code: &'a str,
    message: &'a str,
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, code, message) = match &self {
            Self::Validation(_) => (
                StatusCode::BAD_REQUEST,
                "validation_failed",
                "invalid request",
            ),
            Self::NotFound => (
                StatusCode::NOT_FOUND,
                "not_found",
                "resource not found",
            ),
            Self::Db(_) => {
                error!(error = ?self, "database error");
                (
                    StatusCode::SERVICE_UNAVAILABLE,
                    "database_unavailable",
                    "service temporarily unavailable",
                )
            }
        };

        (status, Json(ErrorBody { code, message })).into_response()
    }
}
```

## Type-Driven Contracts

Use Rust's type system as an early-warning system for distributed boundaries.

- Model request, response, command, event, and state-machine variants with explicit structs/enums instead of loosely typed maps or stringly typed values.
- Prefer exhaustive `match` handling for domain states and protocol messages. Avoid `_` catch-alls when a new variant should force a conscious decision.
- Use newtypes for IDs, money, units, tenant keys, and externally visible identifiers to prevent accidental mixing.
- Keep serialization names deliberate with `serde` attributes; treat renamed JSON fields as API compatibility changes.
- Validate untrusted input at the edge, then pass typed values inward.
- For cross-service contracts, pair compile-time types with integration or contract tests so schema drift is caught before production.

## Domain Modeling And DDD

Use DDD when the service has business rules worth protecting. The goal is not to translate Java-style DDD into Rust; the goal is to make code structure reflect business structure while letting Rust enforce invariants.

- Start with value objects. Use newtypes and small structs for concepts such as `Email`, `Money`, `OrderId`, `CustomerId`, tenant IDs, quantities, and status values.
- Put validation in constructors (`new`, `try_from`) so invalid domain values cannot be built. Avoid scattered `validate()` calls after construction.
- Keep value objects immutable by default. Prefer methods that return a new value or `Result<Self, DomainError>` over setters.
- Use strongly typed IDs for aggregate references. Store `CustomerId` inside `Order`, not an owned `Customer`, unless both truly belong to the same aggregate.
- Keep aggregate roots small. Each aggregate should guard one consistency boundary; large Java-style aggregate graphs fight Rust's ownership model and make borrowing painful.
- Put mutations behind aggregate methods (`order.add_item(...)`, `order.pay(...)`) so invariants stay in one place. Do not let handlers or repositories mutate child collections directly.
- Model domain events as enums with named fields. Prefer `enum OrderEvent { Created { ... }, Paid { ... } }` over trait-object event hierarchies unless dynamic plugins require it.
- Define repository traits at the domain/application boundary; implement them in infrastructure. Repositories should hide persistence details, not domain rules.
- Prefer explicit SQL and mapping (`sqlx`, `FromRow`, `into_domain`) over magical ORM mapping for aggregate roots. Keep database rows and domain objects separate when persistence shape differs from business shape.
- Use CQRS when reads and writes naturally diverge: commands load aggregates and return domain events; queries return read DTOs directly.
- Use event sourcing only when the audit trail, replay, temporal debugging, or event-driven integration is a real requirement. Consider crates such as `cqrs-es`; otherwise, ordinary state persistence plus domain events is simpler.

Common Rust DDD shape:

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Email(String);

impl TryFrom<String> for Email {
    type Error = DomainError;

    fn try_from(value: String) -> Result<Self, Self::Error> {
        if !value.contains('@') {
            return Err(DomainError::InvalidEmail);
        }
        Ok(Self(value))
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct OrderId(uuid::Uuid);

#[derive(Debug, Clone)]
pub enum OrderEvent {
    Created { order_id: OrderId },
    Paid { order_id: OrderId, amount: Money },
    Cancelled { order_id: OrderId, reason: String },
}
```

## Async Safety

- Do not hold a `MutexGuard`, `RwLock` guard, transaction, or other scarce resource across `.await` unless the design explicitly requires it and the contention is understood.
- Prefer extracting/cloning the needed data, dropping the guard, then awaiting.
- Use `tokio::sync` locks for async waiting; use `std::sync` locks only for short non-awaiting critical sections.
- Never call `tokio::runtime::Handle::block_on()` inside `async fn`. Make the call chain async or use `tokio::task::spawn_blocking` for blocking CPU/file/legacy work.
- Add timeouts around outbound I/O and long-running work.
- Check spawned tasks for cancellation, panic, and `JoinHandle` errors.

## Database And Pools

- Keep migrations in the repo and run them in CI or deployment.
- Use `sqlx::query!`/checked queries where practical; otherwise keep SQL close to tests.
- Start pool sizing conservatively: often `max_connections = cpu_count * 2 + disk_count`, capped around `20-50` for ordinary microservices. Do not assume larger pools improve QPS.
- Use `acquire_timeout` around `3-5s`, `idle_timeout` around `5-10m`, and `max_lifetime` around `30m` as starting points, then tune with load tests.
- Keep transactions short. Avoid outbound network calls while a transaction is open.
- For performance issues, check indexes, query plans, pool saturation, slow queries, and serialization before touching Rust-level micro-optimizations.

## Service Communication

- Prefer HTTP + JSON until there is measured evidence that it is the bottleneck. It is easier to test with `curl`, inspect in logs, and debug across teams.
- Reuse HTTP clients; configure connect/read timeouts and bounded retries only for idempotent operations.
- Use gRPC/`tonic` when the service needs bidirectional streaming, very high message throughput, or strict typed contracts across languages.
- Document public APIs with OpenAPI/Swagger when HTTP endpoints are consumed by other teams or frontend clients.

## Observability

- Add request logs with method, path, status code, latency, request ID/trace ID, and error class.
- Prefer `tracing` spans over plain `log` calls.
- Provide `/health` for process liveness and `/readiness` for dependency readiness.
- Expose metrics for QPS, error rate, latency percentiles (`P95`, `P99`, and `P999` when tail latency matters), pool usage, queue depth, and dependency errors.
- Add metrics for replica/shard health, fallback usage, retry counts, circuit-breaker state, and degraded-mode decisions when the service is distributed.
- Use OpenTelemetry when requests cross multiple services.
- Make production log levels explicit; noisy `debug` logs can become a performance problem.

## Deployment

- Use multi-stage Docker builds so the runtime image contains only the binary and required runtime libraries.
- Use `cargo-chef` or equivalent layer caching when Docker build time matters.
- Prefer slim runtime images such as `debian:bookworm-slim` unless the project is intentionally targeting musl/Alpine.
- Install only needed runtime packages, commonly `ca-certificates` and OpenSSL libraries if dynamically linked.
- Run as a non-root user.
- Handle graceful shutdown: stop accepting traffic, drain in-flight requests, close pools, and respect orchestrator timeouts.

## Performance Work

Optimize only after measuring. Most Rust microservice bottlenecks are I/O, database, serialization, or logging, not CPU.

Check in this order:

1. Database indexes, query plans, and pool settings.
2. External service latency, retries, and timeouts.
3. Large JSON serialization/deserialization and unnecessary copies.
4. Production log level and request-span volume.
5. Hot-path allocations, repeated string building, and buffering.

For Rust-level optimization, use `String::with_capacity`, `std::fmt::Write`, `bytes::Bytes`/`BytesMut`, streaming bodies, or profiling tools. Do not suggest a non-Rust `StringBuilder`.

## Review Checklist

Before calling a Rust microservice change complete, verify or explicitly report why skipped:

- `cargo fmt --check`
- `cargo clippy --all-targets --all-features`
- `cargo test`
- Domain concepts with invariants are modeled as value objects, strong IDs, enums, or small aggregates rather than raw strings/maps.
- Aggregate mutations go through aggregate methods and preserve invariants.
- Repository traits live outside infrastructure details; SQL/row mapping does not leak into domain logic.
- Production services document redundancy assumptions, failure domains, and degraded-mode behavior.
- No `unwrap()`/`expect()` on request paths.
- Request-facing errors use a typed error and HTTP mapping.
- Cross-service request/response/command/event contracts are explicit Rust types with validation at boundaries.
- Async code does not hold locks, transactions, or pool connections across unrelated awaits.
- Outbound calls and database acquisition have timeouts.
- Connection pool values are intentional and documented.
- `/health`, `/readiness`, request logs, metrics, and tracing are present for production services.
- Docker image uses multi-stage build, minimal runtime packages, and a non-root user.
- Public APIs have tests and OpenAPI/Swagger docs when consumed externally.

## Common Mistakes

| Mistake | Correction |
| --- | --- |
| Choosing Rust for fast-changing CRUD because it is fast | Choose Rust for reliability, resource control, FFI, and long-running performance-sensitive services |
| Porting Java DDD class hierarchies directly | Use Rust newtypes, enums, traits, and explicit ownership boundaries |
| Using raw `String`/`Uuid`/`i64` for domain concepts | Wrap them in value objects and strong IDs with constructors |
| Building large aggregate graphs | Keep aggregate roots small and reference other aggregates by typed ID |
| Letting handlers mutate aggregate internals | Put business mutations behind aggregate methods |
| Expecting ORM magic to rebuild aggregates | Use explicit SQL and mapping; keep persistence rows separate from domain objects |
| Using trait objects for every domain event | Prefer enums and exhaustive `match` for closed event sets |
| Adding event sourcing because it sounds architectural | Use it only when replay, audit, or event-driven integration justifies the complexity |
| Assuming one healthy instance is enough | Define replica, shard, or region redundancy and minimum healthy thresholds |
| Letting one dependency failure cascade everywhere | Use failure isolation, timeouts, bulkheads, fallback behavior, and clear degraded-mode semantics |
| Encoding protocol states as strings and maps | Use enums, structs, newtypes, exhaustive `match`, and contract tests |
| Returning every failure as `500` | Preserve HTTP semantics in `AppError` and `IntoResponse` |
| Increasing `max_connections` until QPS drops | Size pools conservatively and tune with load tests |
| Holding a lock while awaiting | Move data out, drop the guard, then await |
| Calling `block_on` inside async code | Make the path async or isolate blocking work with `spawn_blocking` |
| Starting with gRPC for every service | Use HTTP + JSON first unless streaming, throughput, or IDL requirements justify gRPC |
| Optimizing Rust code before checking I/O | Measure, then fix database, network, serialization, and logging bottlenecks first |
| Shipping without tail-latency metrics | Track at least `P99`; add `P999` for rare timeout investigations |

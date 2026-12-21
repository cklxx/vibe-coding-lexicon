# 03a · General SWE, Architecture & Backend

> The difference between a 3-day demo and a 3-year production system lives inside these terms.

---

## 1. Architecture & System Design

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Separation of Concerns (SoC)** | Keep business logic, I/O, presentation, and config cleanly decoupled | "Pull business logic out of HTTP handlers for clean separation of concerns." |
| **Finite State Machine (FSM)** | Explicit states and legal transitions instead of tangled boolean flags | "Refactor these 6 conflicting `isLoading/isError/isPaid` booleans into an explicit FSM." |
| **Make Illegal States Unrepresentable** | Use tagged unions / enums so invalid combinations fail at compile time | "Refactor the return type into a discriminated union to make illegal states unrepresentable." |
| **Dependency Injection (DI)** | Pass external dependencies (DB, clock, HTTP client) in as parameters | "Inject clock and HTTP client via DI so unit tests are 100% deterministic." |
| **Hexagonal / Ports & Adapters** | Core domain stays framework- and DB-agnostic behind clean interfaces | "Use Ports & Adapters for persistence so we can swap SQLite and Postgres cleanly." |
| **Event-Driven / Pub-Sub** | Decouple producers and consumers via asynchronous events | "Emit an `OrderCompleted` event instead of synchronously calling email and billing services." |
| **CQRS** | Separate strict write paths from high-throughput read projections | "Introduce CQRS with a materialized read view for the slow analytics dashboard." |
| **Backpressure** | Downstream signals upstream to slow down before memory blows up | "Add bounded queues and backpressure to this streaming pipeline." |
| **Circuit Breaker** | Fail fast when a downstream dependency is unhealthy to prevent cascading failure | "Wrap third-party payment calls with a circuit breaker and exponential backoff." |
| **Bulkhead** | Isolate thread/connection pools per workload so one slow path can't sink the ship | "Put CSV export jobs in their own bulkhead pool so they never starve checkout." |
| **Graceful Degradation** | Fall back to reduced functionality instead of crashing the whole page | "Gracefully degrade to cached popular items when the recommendation service times out." |
| **Strangler Fig Pattern** | Incrementally replace a legacy system route by route instead of a risky big-bang rewrite | "Migrate the legacy API incrementally using the Strangler Fig pattern." |

---

## 2. Concurrency & Distributed Systems

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Linearizability** | Operations appear atomic and globally ordered — every read sees the latest completed write | "Balance deductions and inventory reservations require linearizability, not eventual consistency." |
| **Eventual Consistency** | Replicas may lag briefly but converge once writes stop | "Like counts and view counters can be eventually consistent for throughput." |
| **Liveness vs Safety** | Safety = nothing bad ever happens; Liveness = something good eventually happens | "Verify this lock/retry design preserves both safety (no double-spend) and liveness (no permanent stall)." |
| **Deadlock / Livelock / Starvation** | Mutual freeze / endless polite yielding with zero progress / one task never scheduled | "Enforce canonical lock ordering to prevent deadlock and add aging to prevent starvation." |
| **Race Condition / TOCTOU** | Time-Of-Check to Time-Of-Use gap where concurrent writes corrupt state | "Eliminate the check-then-act TOCTOU race using an atomic conditional SQL update." |
| **CAS / Optimistic Locking** | Check version hasn't changed on write; retry on conflict instead of holding heavy locks | "Use version-based optimistic locking instead of long-held row locks." |
| **Idempotency Key** | Client-generated request UUID preventing duplicate charges on network retries | "Require an `Idempotency-Key` header on all order creation and billing endpoints." |
| **Fencing Token** | Monotonically increasing lease token rejecting stale writers after GC pauses | "Attach fencing tokens to distributed locks and reject stale tokens at the storage layer." |
| **Split-Brain** | Network partition causes two nodes to both believe they are the leader | "Enforce quorum-based leader election to eliminate split-brain writes." |
| **Outbox Pattern / Saga** | Reliable DB + message-broker publishing and compensating multi-service transactions | "Use the Transactional Outbox pattern so DB commits and MQ events never drift out of sync." |
| **Singleflight** | Coalesce concurrent cache misses for the same key into a single upstream fetch | "Wrap hot-key cache rebuilds with singleflight to prevent cache stampedes." |

---

## 3. API, Security & Testing Engineering

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Cursor vs Offset Pagination** | $O(1)$ stable pagination on large tables without skipped or duplicated rows | "Replace `OFFSET` with `(created_at, id)` cursor pagination." |
| **Rate Limiting (Token Bucket / Sliding Window)** | Smooth per-tenant traffic shaping that tolerates controlled bursts | "Implement per-tenant sliding-window rate limiting with standard `Retry-After` headers." |
| **Zero-Trust / Least Privilege** | Verify every request explicitly and grant only the minimum required permissions | "Scope service credentials down to least privilege — zero wildcard `*` policies." |
| **Defense in Depth** | Layered security controls so a single bypass never compromises the system | "Never rely on UI hiding alone — enforce object-level authorization (IDOR protection) server-side." |
| **CSRF / XSS / SSRF / SQLi** | Core web vulnerability classes | "Block private/link-local IP ranges on user-supplied URLs to shut down SSRF." |
| **Property-Based Testing** | Auto-generate thousands of randomized edge inputs to verify invariants (Hypothesis / fast-check) | "Turn every bug we just fixed into a property-based test running 1,000 random inputs." |
| **Fuzzing** | Feed malformed byte streams continuously to expose parser crashes and memory bugs | "Add a fuzz target for the binary protocol parser to catch panics and OOB reads." |
| **Contract Testing** | Lock API schemas between producer and consumer to stop silent breaking changes | "Enforce frontend/backend API schemas with OpenAPI/Zod contract testing." |
| **Golden Test / Snapshot Test** | Diff outputs against human-verified baseline files to catch regressions cleanly | "Add golden tests for compiler/formatter output." |
| **Deterministic / Hermetic Test** | Zero network, system clock, or unseeded randomness — 100% reproducible anywhere | "Convert flaky integration tests into hermetic tests with injected clocks and fixtures." |

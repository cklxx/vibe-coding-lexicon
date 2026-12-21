# 03a · General SWE, Architecture & Backend

> Foundation words ship clean production services. Mastery words unlock the exact weapons of FoundationDB, TigerBeetle, Rust compilers, and Staff distributed-systems engineers.
>
> - **🟢 Foundation Tier**: Core architecture, resilience, API, and testing discipline
> - **🔥 Mastery Tier**: Type-level state machines, deterministic simulation, mechanical sympathy & formal concurrency (includes 🥔 `@poteto` canon)

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Separation of Concerns (SoC)** | Decouple business rules, I/O, transport, and config cleanly | "Pull business logic out of HTTP handlers for clean separation of concerns." |
| **Finite State Machine (FSM)** | Explicit states and legal transitions replacing tangled booleans | "Refactor these 6 conflicting `isLoading/isError/isPaid` flags into an explicit FSM." |
| **Dependency Injection (DI)** | Pass clocks, DBs, and clients in as parameters for deterministic tests | "Inject clock and HTTP client via DI so unit tests are 100% reproducible." |
| **Hexagonal / Ports & Adapters** | Keep core domain agnostic of frameworks and concrete databases | "Isolate storage behind Ports & Adapters so we can swap SQLite and Postgres cleanly." |
| **Event-Driven / CQRS / Outbox** | Async decoupling, separate read/write models, and atomic DB+MQ publishing | "Use the Transactional Outbox pattern so DB commits and MQ events never drift." |
| **Backpressure** | Downstream signals upstream to slow down before memory explodes | "Add bounded queues and backpressure to this streaming consumer." |
| **Circuit Breaker & Bulkhead** | Fail fast on sick dependencies + isolate pools so slow jobs never starve core paths | "Wrap payment calls in a circuit breaker and isolate CSV exports in a dedicated bulkhead pool." |
| **Graceful Degradation** 🥔 `@poteto` | Fall back to reduced utility instead of crashing the whole experience | "Gracefully degrade to cached popular items when recommendations time out." |
| **Idempotency Key & Singleflight** | Block duplicate retry charges + coalesce concurrent hot-key cache misses | "Require `Idempotency-Key` on billing endpoints and wrap cache rebuilds with singleflight." |
| **Cursor Pagination & Rate Limiting** | Stable $O(1)$ deep paging + smooth per-tenant traffic shaping | "Replace `OFFSET` with cursor pagination and add sliding-window per-tenant rate limiting." |
| **Zero-Trust / Defense in Depth** | Never trust client input; layer authorization to shut down IDOR/SSRF/XSS/SQLi | "Enforce server-side object-level auth and block internal IP ranges against SSRF." |
| **Golden / Contract / Hermetic Test** | Verified baseline diffs, locked API schemas, and zero external-environment flakiness | "Convert flaky tests into hermetic tests and add golden tests for serializer output." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **Liveness vs Safety** 🥔 `@poteto` | Twin pillars of concurrency proofs: Safety = nothing bad ever happens; Liveness = good progress eventually happens | "Prove both safety (no double-spend) and liveness (no permanent stall) for this lock/retry design." |
| **Deadlock-Free / Lock-Free / Wait-Free** 🥔 `@poteto` | Three tiers of concurrency progress: Deadlock-Free < Lock-Free (system progresses) < Wait-Free (every thread finishes in bounded steps) | "Enforce canonical lock ordering for deadlock freedom; make hot counters atomic lock-free." |
| **Linearizability vs Strict Serializability** 🥔 `@poteto` | Single-object real-time atomicity vs multi-object transactional real-time order — ends vague "strong consistency" hand-waving | "Balance updates need linearizability; cross-account transfers need strict serializability, not snapshot isolation." |
| **Parse, Don't Validate** | Validation returns a boolean and forces downstream null checks forever; parsing returns a **typed proof object** so invalid data cannot exist downstream | "Refactor input handling using Parse, Don't Validate: produce `VerifiedEmail` / `NonEmptyList` at the boundary." |
| **Typestate Pattern** | Encode state machines directly into the compiler type system (`Draft -> Paid -> Shipped`) so calling `ship(draft)` won't even compile | "Model order lifecycle with the Typestate pattern so illegal transitions are compile-time errors." |
| **Make Illegal States Unrepresentable** | Algebraic sum/product types make impossible states structurally unconstructible | "Replace loose optional fields with a discriminated union to make illegal states unrepresentable." |
| **Deterministic Simulation Testing (DST)** | FoundationDB & TigerBeetle's superpower: virtualize clocks, packet drops, and disk faults to simulate **10 years of distributed disasters in 1 second** with 100% seed replay | "Abstract time, RNG, and network I/O behind a deterministic simulator and fuzz consensus with DST." |
| **Metamorphic Testing** | Test systems with **no known ground-truth oracle** (search, compilers, ML) by checking relational invariants across input transforms | "Write metamorphic tests verifying that permuting independent inputs or adding irrelevant docs preserves ranking invariants." |
| **Differential Testing / Fuzzing** | Run a tiny, obviously-correct slow reference oracle alongside your hyper-optimized engine over 100k random inputs — any 1-bit divergence lights up instantly | "Write a 20-line brute-force oracle and run fuzz-driven differential testing against the fast engine." |
| **Property-Based Testing + Shrinking** 🥔 `@poteto` | Bombards invariants with 1,000+ randomized inputs and automatically **shrinks** any failure to the smallest possible minimal counterexample | "Turn every bug we fixed into a property-based test with shrinking over 1,000 random inputs." |
| **Structured Concurrency** | Child tasks cannot outlive their lexical parent scope — cancellation and cleanup propagate automatically, killing orphan task leaks | "Replace detached background goroutines/promises with Structured Concurrency (`TaskGroup` / `Nursery`)." |
| **Mechanical Sympathy** | Designing software in harmony with CPU cache lines, branch predictors, and prefetchers for 5–20x speedups | "Audit the hot loop with mechanical sympathy: pack data contiguously and kill pointer chasing." |
| **False Sharing (Cache Line Ping-Pong)** | Two threads mutate *different* variables that happen to share one 64-byte CPU cache line, causing cores to invalidate each other and tanking speed 10x | "Pad per-thread counters to 64-byte cache-line boundaries (`alignas(64)`) to eliminate false sharing." |
| **Fencing Token & Hybrid Logical Clock (HLC)** | Monotonic lease tokens stopping post-GC zombie writes + clocks combining physical time with causal ordering | "Attach monotonic fencing tokens to locks and order distributed events with Hybrid Logical Clocks." |
| **ABA Problem & Epoch-Based Reclamation** | The stealthiest lock-free bug (A→B→A fools CAS) and the modern safe way to free memory in lock-free structures | "Audit this lock-free queue for the ABA problem; protect with tagged pointers or epoch-based reclamation." |
| **Hyrum's Law & Postel's Law** | With enough users, *every* observable quirk (even bugs and map order) becomes a de-facto contract | "Remember Hyrum's Law on this public SDK: don't leak internal ordering or accidental fields." |
| **Capability-Based Security (OCap)** | Instead of ambient global ACLs, pass unforgeable minimal-privilege handles explicitly — cures Confused Deputy attacks | "Sandbox agent tools via capability-based security: pass scoped handles instead of ambient credentials." |
| **Strangler Fig & Expand-Contract Migration** | The only zero-downtime way to alter live DB schemas: expand (dual-write) → migrate reads → contract (drop old column) | "Execute this schema refactor as a 3-phase Expand-Contract migration with full backward compatibility." |

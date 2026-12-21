# 01 · Math, Statistics, Optimization & Formal Methods

> Vague prompts produce brittle code. Mathematical and formal vocabulary forces an LLM to guard boundaries, prove correctness, and avoid silent numerical collapse.
>
> - **🟢 Foundation Tier**: Core daily math/stats terms that stop AI from hand-waving
> - **🔥 Mastery Tier**: Jaw-dropping formal verification, probabilistic & numerical weapons (includes 🥔 `@poteto` canon)

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Invariant** | A condition that must hold true before and after every state transition | "List every implicit invariant of this ledger state machine and lock them down with assertions." |
| **Precondition / Postcondition** | Input contract required before a call and output guarantee after return | "Add explicit precondition validation and postcondition tests to all core APIs." |
| **Idempotency** | Running an operation 1 time or 100 times produces the exact same result | "Make all payment webhooks and retry workers strictly idempotent." |
| **Monotonicity** | Output moves strictly in one direction as input increases — never reverses unexpectedly | "Guarantee monotonicity for progress bars, scores, and timestamp generators." |
| **Bijection / Round-Trip** | A lossless one-to-one mapping between two representations | "Ensure serialize/deserialize is a strict bijection and write a round-trip test." |
| **Tail Latency (P95 / P99 / P999)** | The slowest 5%/1%/0.1% of requests — far more honest than averages | "Stop reporting only mean latency; log P50/P95/P99 and the 10 slowest traces." |
| **Confidence Interval** | Range where the true metric sits, separating real lift from noise | "Run 5 trials and report 95% confidence intervals so we know the speedup isn't jitter." |
| **Simpson's Paradox** | A trend appears in every subgroup but reverses when aggregated | "Stratify conversion rates by platform and region to rule out Simpson's Paradox." |
| **Survivorship Bias** | Analyzing only successes while silently dropping timeouts or failures | "Include timed-out and failed requests in latency stats to avoid survivorship bias." |
| **Heavy-Tail / Zipfian Distribution** | A tiny set of hot keys drives the vast majority of traffic | "Don't benchmark with uniform keys — use a Zipfian power-law workload." |
| **Numerical Stability** | Rounding errors never blow up into NaN or Inf | "Audit softmax and variance routines for numerical stability edge cases." |
| **Log-Sum-Exp Trick** | Computing normalized exponentials safely in log space to prevent overflow/underflow | "Move probability products into log space and apply the Log-Sum-Exp trick." |
| **Pareto Frontier** | The optimal tradeoff curve where improving metric A inevitably hurts metric B | "Plot accuracy vs throughput as a Pareto frontier instead of cherry-picking one config." |
| **Dimensional Analysis** | Checking that physical or billing units match on both sides of an equation | "Run dimensional analysis on all physics and pricing formulas — never mix ms and seconds." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **Vacuous Truth** 🥔 `@poteto` | "For all elements in an empty set, P holds" evaluates to `true` — the #1 hidden fake-green bug in AI-written test suites | "Audit the entire test suite for vacuous truth where empty arrays/sets silently pass assertions." |
| **Soundness vs Completeness** | Sound = zero false positives; Complete = zero false negatives. Every analyzer must explicitly choose its tradeoff | "Prioritize soundness in this static rule (zero false alarms) and document its completeness boundary." |
| **Fixed Point & Lattice** | The mathematical engine behind compiler dataflow analysis, permission merges, and guaranteed CRDT convergence | "Model config merges as a Join-Semilattice and prove convergence to a unique fixed point." |
| **Bisimulation** | Far stronger than "same final output": proves a refactored state machine behaves identically at every observable interaction step | "Verify the refactored async protocol is observationally equivalent (weak bisimulation) to the original." |
| **Goodhart's Law** | When a measure becomes a target, it ceases to be a good measure — the mathematical root of AI reward hacking | "Check whether optimizing this metric triggers Goodhart's Law and pair it with counter-metrics." |
| **Little's Law ($L = \lambda W$)** | Average concurrency = arrival rate × average latency — one line of math sizes queues and thread pools accurately | "Use Little's Law from peak QPS and P99 latency to size connection pools and bounded queues." |
| **Amdahl's Law vs Gustafson's Law** | Proves how the serial fraction caps fixed-size speedup vs scaled-workload speedup | "Compute the serial fraction via Amdahl's Law first — don't optimize a module that's only 2% of runtime." |
| **Catastrophic Cancellation & Kahan Summation** | Subtracting two nearly equal floats wipes out precision; Kahan summation removes drift across millions of adds cheaply | "Use Kahan summation or Welford's online algorithm for variance/accounting to kill catastrophic cancellation." |
| **Hysteresis** | Separate upper/lower thresholds creating a deadband that cures boundary oscillation in caches and autoscalers | "Add hysteresis bands to hot/cold tiering and autoscaling to eliminate boundary thrashing." |
| **Conformal Prediction** | Wraps *any* black-box model (including LLMs) in **distribution-free, mathematically guaranteed** coverage intervals | "Wrap our classifier in Split Conformal Prediction for guaranteed 95% coverage sets." |
| **Lipschitz Continuity** | Caps the maximum sensitivity of outputs to input perturbations — critical for control stability, pricing, and diffusion | "Bound the Lipschitz constant of this curve/layer so tiny input jitter never explodes output." |
| **Jensen's Inequality** | Explains why $f(\mathbb{E}[X]) \neq \mathbb{E}[f(X)]$ — foundational to ELBO, risk modeling, and avoiding bogus average-of-medians | "Don't average per-shard medians or nonlinear rates — watch out for Jensen bias." |
| **Condition Number & Preconditioning** | Ill-conditioned linear systems explode numerically; a good preconditioner accelerates convergence 100x | "Check matrix condition number before inverting; use SVD or Jacobi/ILU preconditioning." |
| **Optimal Transport / Wasserstein (Sinkhorn)** | Clean geometric distance between distributions that stays smooth even when supports don't overlap (unlike KL) | "Measure discrete distribution shift with Sinkhorn Optimal Transport instead of exploding KL." |
| **Formal Verification (TLA+ / Lean / Z3 SMT)** | Hands impossible-to-eyeball concurrency interleavings and policy conflicts to an automated solver that outputs exact counterexamples | "Encode this RBAC policy in Z3 SMT to prove zero privilege escalation or return a concrete counterexample." |
| **Bregman Divergence & Proper Scoring Rules** | Geometric unification of MSE/KL/Cross-Entropy plus Brier Score / ECE to test true probabilistic calibration | "Evaluate model probability calibration with Brier Score and ECE, not just argmax accuracy." |

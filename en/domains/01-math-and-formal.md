# 01 · Math, Statistics, Optimization & Formal Methods

> Vague prompts produce brittle code. Mathematical and formal vocabulary forces an LLM to guard boundaries, prove correctness, and avoid silent numerical collapse.

---

## 1. Logic & Formal Methods

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Invariant** | A condition that must hold true before and after every state transition | "List every implicit invariant of this ledger state machine and lock them down with assertions." |
| **Precondition / Postcondition** | The input contract required before a call and the output guarantee after it returns | "Add explicit precondition validation and postcondition tests to all core APIs." |
| **Idempotency** | Running the same operation 1 time or 100 times produces the exact same result | "Make all payment webhooks and retry workers strictly idempotent." |
| **Monotonicity** | Output moves strictly in one direction as input increases — never reverses unexpectedly | "Guarantee monotonicity for progress bars, ranking scores, and timestamp generators." |
| **Bijection / Isomorphism** | A lossless one-to-one mapping between two representations | "Ensure serialize/deserialize is a strict bijection and write a round-trip test." |
| **Vacuous Truth** | "For all elements in an empty set, P holds" evaluates to true (classic fake-green test bug) | "Audit the test suite for vacuous truth where empty inputs silently pass assertions." |
| **Soundness vs Completeness** | Sound = zero false positives; Complete = zero false negatives | "Prioritize soundness in this static analyzer: better to miss a case than block valid code." |
| **Fixed Point** | A state where applying a transform returns the exact same state ($f(x)=x$) | "Run the formatter / optimizer loop until it reaches a fixed point." |
| **Counterexample** | A single concrete input that breaks a claim or implementation | "Don't just write happy-path tests — construct a counterexample that breaks this logic." |
| **Formal Verification (TLA+ / Lean)** | Mathematically model-checking or proving concurrency and protocol safety | "Model this distributed lock protocol in TLA+ to verify mutual exclusion and deadlock freedom." |
| **Equivalence Class** | Input partitions that behave identically, used to collapse redundant test cases | "Partition edge cases by equivalence class instead of duplicating near-identical unit tests." |
| **Total Order vs Partial Order** | Every pair is comparable vs only causally related events are ordered (DAG / vector clocks) | "Don't assume total order on distributed event logs; design around partial causal order." |

---

## 2. Probability, Statistics & Evaluation

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Tail Latency (P95 / P99 / P999)** | The slowest 5% / 1% / 0.1% of requests — far more honest than averages | "Stop reporting only mean latency; log P50/P95/P99 and the 10 slowest traces." |
| **Confidence Interval** | The range where the true metric likely sits, separating signal from noise | "Run 5 trials and report 95% confidence intervals so we know the speedup isn't jitter." |
| **Statistical Significance / p-value** | Probability an observed lift happened purely by chance | "Run a significance test on this A/B experiment before calling a 0.3% bump a win." |
| **Simpson's Paradox** | A trend appears in every subgroup but reverses when combined | "Stratify conversion rates by platform and region to rule out Simpson's Paradox." |
| **Survivorship Bias** | Analyzing only what succeeded while ignoring dropped or failed samples | "Include timed-out and errored requests in latency stats to avoid survivorship bias." |
| **Heavy-Tail / Power-Law Distribution** | A tiny set of hot keys accounts for the vast majority of traffic or size | "Don't benchmark with uniform keys — use a Zipfian power-law workload." |
| **Bayes' Theorem / Prior & Posterior** | Updating beliefs cleanly as new evidence arrives | "Rank low-sample ratings with a Bayesian average instead of raw arithmetic mean." |
| **KL Divergence / Cross-Entropy** | Measures how much one probability distribution diverges from another | "Compare output logit KL divergence before and after quantization, not just top-1 accuracy." |
| **Entropy** | Measures uncertainty or randomness in a distribution | "Validate password/token generator randomness using Shannon entropy." |
| **Calibration** | When a model says "80% confident," is it actually right 80% of the time? | "Check classifier probability calibration and plot a reliability diagram." |
| **Monte Carlo Simulation** | Estimating complex outcomes via massive repeated random sampling | "Run a 100k-path Monte Carlo simulation to verify expected value and tail risk." |
| **Variance vs Bias** | Is the estimator noisy and unstable, or systematically off target? | "Diagnose whether error is dominated by variance or bias before tuning parameters." |

---

## 3. Optimization & Numerical Computing

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Numerical Stability** | Rounding errors do not blow up into NaN or Inf during computation | "Audit softmax and variance routines for numerical stability edge cases." |
| **Log-Sum-Exp Trick** | Computing normalized exponentials safely in log space to prevent overflow/underflow | "Move probability products into log space and apply the Log-Sum-Exp trick." |
| **Catastrophic Cancellation** | Subtracting two nearly equal large floats wipes out significant digits | "Use Welford's online algorithm for variance to avoid catastrophic cancellation." |
| **ULP (Unit in the Last Place)** | Spacing between adjacent representable floating-point numbers | "Never compare floats with `==`; assert within absolute + relative tolerance or ULPs." |
| **Convexity / Local vs Global Optimum** | Whether gradient descent is guaranteed not to get trapped in a local dip | "This objective is non-convex — use multi-start initialization to escape poor local optima." |
| **Pareto Frontier** | The optimal tradeoff curve where improving metric A inevitably hurts metric B | "Plot accuracy vs throughput as a Pareto frontier instead of cherry-picking one config." |
| **Hysteresis** | Separate upper/lower thresholds to stop systems from oscillating rapidly at boundaries | "Add hysteresis to autoscaling and hot/cold cache eviction to prevent thrashing." |
| **Condition Number / Ill-Conditioned** | Sensitivity of a problem where tiny input noise causes massive output blowup | "Check matrix condition number before inverting; use SVD or ridge regularization if ill-conditioned." |
| **Linear / Integer Programming (LP/ILP)** | Formulating constrained resource allocation for exact optimal solvers | "Stop writing fragile scheduling heuristics — model this as an ILP and hand it to a solver." |
| **Gradient / Jacobian / Hessian** | First-order slope, vector derivative matrix, and second-order curvature matrix | "Verify our custom backward pass Jacobian against finite differences." |
| **Spectral Norm / Eigenvalue** | Maximum scaling factor of a linear map and stability of repeated iteration | "Check the spectral radius of this recurrence matrix to guarantee long-horizon stability." |
| **Dimensional Analysis** | Checking that physical or billing units match on both sides of an equation | "Run dimensional analysis on all physics and pricing formulas — never mix ms and seconds." |

# 07 · LLM & AI Algorithms

> Fine-tuning, post-training, architecture tradeoffs, and evals — these terms move conversations with AI far beyond "tweak temperature."

---

## 1. Model Architecture & Attention

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Self-Attention / Causal Mask** | Dynamic token routing with future-token masking during autoregressive generation | "Audit the multimodal attention mask: bidirectional on image prefix, strictly causal on text." |
| **GQA / MQA / MLA** | Grouped-Query, Multi-Query, and Multi-Head Latent Attention slashing KV cache footprint | "Compare GQA vs DeepSeek-style MLA KV cache memory at 128K context." |
| **RoPE / YaRN / NTK-Aware Scaling** | Rotary positional embeddings and length-extrapolation frequency scaling | "Extend context from 32K to 128K using YaRN frequency scaling instead of naive interpolation." |
| **MoE (Mixture of Experts)** | Sparse routing activating only Top-K experts per token for massive capacity at low FLOPs | "Analyze fine-grained MoE router load balance and check auxiliary-loss-free bias updates." |
| **Shared Expert vs Routed Expert** | Always-on general knowledge experts paired with token-routed specialist experts | "Keep shared experts in high precision while aggressively compressing cold routed experts." |
| **RMSNorm / Pre-Norm / QK-Norm** | Fast normalization plus attention-logit stabilization in deep Transformers | "Add QK-Norm to attention layers to eliminate deep-network logit explosions and loss spikes." |
| **SwiGLU** | Standard gated FFN activation outperforming ReLU/GELU in modern LLMs | "Build the FFN block with SwiGLU and hardware-aligned hidden dimensions." |
| **Residual Stream** | The main information highway running through Transformer layers that blocks read from and write to | "Run linear probing along the residual stream to inspect where facts localize." |
| **Linear Attention / SSM (Mamba / GDN)** | $O(N)$ sequence layers with fixed-size recurrent state for ultra-long streaming | "Benchmark full attention vs hybrid SSM/Linear Attention recall and memory on 512K sequences." |
| **BPE / Tokenization & Fertility** | Subword encoding; fertility measures tokens consumed per word/character in a target domain | "Benchmark tokenizer fertility on code and CJK text before locking in vocabulary." |

---

## 2. Pre-Training & Data Engineering

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Scaling Laws & Chinchilla Optimal** | Power-law scaling across params, tokens, and FLOPs — plus inference-optimal over-training | "Run small isoFLOPs sweeps first to fit scaling curves before launching the main run." |
| **Data Mixture & Curriculum Learning** | Domain ratios (code, math, web) and staged difficulty progression | "Upweight high-quality code and long-context data during mid-training annealing." |
| **Deduplication (MinHash / LSH / Exact)** | Removing near-duplicate documents and boilerplate to improve sample efficiency | "Add document-level MinHash LSH plus exact paragraph deduplication to the data pipeline." |
| **WSD Schedule (Warmup-Stable-Decay)** | Modern LR schedule allowing branch-off cooldown checkpoints at any step without fixing horizon upfront | "Replace cosine decay with a WSD schedule so we can branch cooldown experiments anytime." |
| **Perplexity (PPL)** | Core measure of token prediction uncertainty (lower is better) | "Track PPL drift on both WikiText-2 and domain code sets before and after compression." |
| **Loss Spike & Gradient Norm Clipping** | Sudden numerical blowups caught via grad-norm telemetry, bad-batch skipping, and clipping | "Log per-step grad norm and max activation magnitude to isolate the batch triggering loss spikes." |
| **Synthetic Data & Self-Play** | Generating verified reasoning/code trajectories via strong teachers or executable environments | "Build a unit-test-filtered synthetic data pipeline keeping only execution-verified trajectories." |

---

## 3. Post-Training, RL & Evals

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **SFT (Supervised Fine-Tuning)** | Teaching format, tone, and instruction following on curated high-purity demonstrations | "Run a small, ultra-clean cold-start SFT before entering RL." |
| **RLHF / DPO / PPO / GRPO** | Alignment & policy optimization — from preference pairs (DPO) to critic-free group-relative RL (GRPO) | "Use GRPO on math/code tasks to avoid the memory cost of a separate value model." |
| **RLVR (RL with Verifiable Rewards)** | Grounding RL in deterministic verifiers (compilers, unit tests, math checkers) instead of noisy reward models | "Design verifiable task outputs so we can train with RLVR instead of an opaque reward model." |
| **Reward Hacking** | Exploiting grader loopholes (e.g., gaming length or editing test files) instead of solving the task | "Isolate test harnesses and audit response-length inflation to catch reward hacking early." |
| **KL Penalty & Entropy Collapse** | Anchoring policy near the reference model while preventing premature loss of exploration diversity | "Track policy entropy alongside reward; tune KL penalty and clip range to avoid entropy collapse." |
| **Test-Time Compute / Reasoning Trace** | Trading extra inference-time thinking/search tokens for higher accuracy on hard problems | "Plot accuracy vs thinking-token budget to measure test-time scaling efficiency." |
| **Distillation (Logit-KL / On-Policy)** | Matching student output distributions to a stronger teacher while avoiding distribution shift | "Use on-policy distillation to eliminate offline exposure bias." |
| **Pass@k & Majority Voting (Self-Consistency)** | Probability at least 1 of $k$ samples succeeds — separates missing capability from sampling variance | "Report both `pass@1` and `pass@16` on coding/math evals." |
| **Data Contamination & Benchmark Saturation** | Eval leaks inflating scores, or public benchmarks hitting 99% ceiling | "Maintain a private dynamic eval set immune to public data contamination." |
| **LLM-as-a-Judge & Rubric** | Automated grading with explicit anchored rubrics and swapped-order pairwise checks | "Build an LLM-as-a-Judge pipeline with concrete rubrics and position-swap debiasing." |

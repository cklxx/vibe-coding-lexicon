# 07 · LLM & AI Algorithms

> Foundation words let you fine-tune and evaluate cleanly. Mastery words put you on the exact vocabulary of Frontier Labs (DeepSeek, OpenAI, Anthropic, xAI) across architectures, optimizers, RL, and interpretability.
>
> - **🟢 Foundation Tier**: Transformer building blocks, pre-training, SFT/RLHF/GRPO & evals
> - **🔥 Mastery Tier**: Zero-shot hyperparameter transfer, orthogonal optimizers, sparse attention, PRMs & mechanistic interpretability

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Self-Attention & Causal Mask** | Dynamic token routing with future-token masking during generation | "Verify the multimodal attention mask: bidirectional on image prefix, strictly causal on text." |
| **GQA / MQA / MLA** | Shared or low-rank compressed KV heads slashing long-context VRAM | "Compare GQA vs DeepSeek-style MLA KV cache footprint at 128K context." |
| **RoPE / YaRN / NTK Scaling** | Rotary positional embeddings + length extrapolation frequency scaling | "Extend 32K to 128K using YaRN scaling instead of naive interpolation." |
| **MoE (Shared vs Routed Expert)** | Sparse Top-K routing for huge parameter count at small active FLOPs | "Keep shared experts in high precision while compressing cold routed experts." |
| **RMSNorm / SwiGLU / QK-Norm** | Modern Transformer workhorses + attention-logit spike protection | "Add QK-Norm to attention layers to stop deep-network logit explosions." |
| **Scaling Laws & WSD Schedule** | Compute-optimal sweeps + branchable Warmup-Stable-Decay LR schedule | "Fit small isoFLOPs scaling curves first and switch cosine decay to WSD." |
| **MinHash Deduplication & Data Mixture** | Remove near-duplicate web junk and upweight code/reasoning during annealing | "Add document-level MinHash LSH dedup and raise code mixture weight during cooldown." |
| **SFT / DPO / PPO / GRPO / RLVR** | Post-training ladder culminating in critic-free RL grounded in deterministic verifiers | "Use GRPO + RLVR on coding/math so unit-test verifiers replace noisy reward models." |
| **Reward Hacking & Entropy Collapse** | Exploiting grader loopholes (editing tests/padding length) or losing exploration diversity | "Monitor response-length inflation and policy entropy; sandbox test files against reward hacking." |
| **Pass@k / PPL / Contamination / LLM-as-a-Judge** | Core evaluation primitives separating capability, sampling variance, and leaks | "Report both `pass@1` and `pass@16`; pair LLM-as-a-Judge with explicit rubrics + position swapping." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **$\mu$P (Maximal Update Parametrization)** | The ultimate training superpower: tune learning rates and init on a **100M proxy model** and transfer **zero-shot to 100B+** without re-sweeping | "Parameterize layer init variance and LR scaling with $\mu$P so hyperparameters transfer zero-shot across widths." |
| **Muon Optimizer (Newton-Schulz Orthogonalization)** | Major breakthrough beating AdamW: fast Newton-Schulz iterations orthogonalize 2D weight-matrix momentum for dramatic sample-efficiency gains | "Use Muon for 2D hidden weight matrices (keeping AdamW for embeddings/LM head) and compare loss vs tokens." |
| **Multi-Token Prediction (MTP)** | Predict multiple future tokens jointly at training time for stronger planning representations — and get a **free speculative draft head** at inference (DeepSeek-V3) | "Train with MTP heads so inference automatically inherits zero-extra-training speculative drafting." |
| **Native Sparse Attention (NSA / DSA)** | End-to-end hardware-aligned sparsity learned from pre-training (compressed blocks + selected blocks + sliding window) — fast *and* lossless on 256K+ | "Benchmark full attention vs hardware-block-aligned Native Sparse Attention on 256K+ sequences." |
| **Hybrid Linear Attention / Gated DeltaNet** | Interleave $O(N)$ fixed-state recurrent layers (Gated DeltaNet / Mamba-2) with sparse Full Attention layers for huge throughput *and* sharp recall | "Evaluate a 3:1 hybrid stack (3 Gated DeltaNet + 1 Full Attention) for needle-in-a-haystack recall vs memory." |
| **Auxiliary-Loss-Free Load Balancing** | Classic MoE balance losses fight cross-entropy and hurt intelligence; dynamic gradient-free routing bias achieves balance with zero quality penalty | "Replace heavy MoE auxiliary loss with auxiliary-loss-free dynamic router biases." |
| **DAPO / Dr.GRPO (Clip-Higher & Dynamic Sampling)** | Fixes classic GRPO's length bias and entropy collapse: raise upper clip bound (`Clip-Higher`) to reward rare breakthroughs + filter zero-variance groups | "When RLVR stalls or collapses entropy, switch to DAPO / Dr.GRPO with Clip-Higher and dynamic sampling." |
| **Logit Soft-Capping & Z-Loss** | `cap * tanh(logits / cap)` plus partition-function regularization cleanly seals off trillion-token and RL numerical explosions | "Add logit soft-capping or router Z-loss to keep long training runs numerically calm." |
| **Process Reward Model (PRM) vs Outcome Reward (ORM)** | Scores *every intermediate reasoning step* rather than only the final answer — paired with tree search, pushes small models into frontier accuracy | "Pair a step-level PRM with beam/MCTS search on hard multi-step reasoning instead of outcome-only voting." |
| **On-Policy Distillation (GKD) & Exposure Bias** | Offline teacher-data SFT fails at inference when the student drifts into unseen states (exposure bias); sample from the student and apply per-step teacher Logit-KL | "Replace offline SFT distillation with On-Policy Logit-KL Distillation to eliminate exposure bias." |
| **Hyper-Connections / mHC (Manifold-Constrained)** | Expands the single residual stream into learned multi-stream mixing constrained onto the Birkhoff doubly-stochastic manifold for stable, higher-capacity depth | "Benchmark Manifold-Constrained Hyper-Connections (mHC) against standard residual connections." |
| **Mechanistic Interpretability (SAE / Activation Steering)** | Sparse Autoencoders untangle polysemantic superposition into interpretable monosemantic features — and let you steer model behavior directly via activation vectors | "Train an SAE on the residual stream or use activation steering / linear probing to isolate target circuits." |
| **Grokking (Delayed Generalization)** | Long after memorizing training data to 100%, sustained weight decay causes a sudden phase transition from 0% to 100% generalization as clean circuits emerge | "In small algorithmic experiments, don't early-stop at zero train loss — watch for grokking under weight decay." |
| **Synthetic Data Collapse (Model Autophagy)** | Recursively training on unverified AI outputs erodes distribution tails into mush — must inject **external unforgeable ground truth** (compilers, simulators, real data) | "Gate every synthetic data flywheel behind an executable verifier to prevent model collapse." |
| **Test-Time Training (TTT)** | Runs ultra-fast gradient updates on context during inference, writing temporary knowledge into fast weights beyond pure in-context limits | "Compare Test-Time Training against pure in-context learning on novel long-document rules." |

# 09 · Distributed LLM Training

> Foundation words scale cleanly across nodes. Mastery words unlock zero-bubble bidirectional pipelines, IBGDA MoE kernels, stochastic rounding, cross-DC low-comm training, and silent hardware fault hunting.
>
> - **🟢 Foundation Tier**: 3D/5D parallelism, MFU, recompute, mixed precision & basic fault recovery
> - **🔥 Mastery Tier**: Zero-bubble DualPipe, DeepEP, Ulysses+Ring USP, DiLoCo, NVLS & SDC canaries

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **DDP / ZeRO-1,2,3 / FSDP** | Shard optimizer states, gradients, and parameters across GPUs to eliminate redundancy | "Use FSDP2 + Hybrid Sharding: shard intra-node, replicate data-parallel inter-node." |
| **TP / SP / PP / CP / EP (5D Parallelism)** | Shard matrices, sequence norms, layers, long contexts, and MoE experts across cluster topology | "Map TP/SP/EP inside NVLink domains; push PP/DP across InfiniBand/RoCE." |
| **MFU (Model FLOPs Utilization)** | Real useful FLOPs / hardware theoretical peak — the true efficiency metric | "Compute actual MFU — never trust a misleading 100% GPU Util readout." |
| **Selective Activation Checkpointing** | Recompute only memory-bloated, cheap-FLOP ops (attention/activations) to save VRAM at near-zero cost | "Switch full-layer recompute to selective activation checkpointing." |
| **Mixed Precision (BF16 / FP8) & Master Weights** | Fast low-precision compute paired with FP32 master weights so tiny updates don't underflow | "Verify master weights and Adam moments stay FP32 under BF16/FP8 training." |
| **Compute-Communication Overlap & NCCL** | Hide `AllReduce / AllGather / ReduceScatter / All-to-All` behind parallel GEMM streams | "Audit PyTorch Profiler traces and hide exposed NCCL blocks via prefetch and overlap." |
| **Sequence Packing & Dropless MoE** | Pack short docs to eliminate padding waste; use Grouped GEMM so hot experts never drop tokens | "Enable `varlen` FlashAttention + Sequence Packing and Dropless Grouped GEMM." |
| **Async Checkpointing & Deterministic Replay** | Snapshot to host RAM in seconds + stateful dataloaders reproducing any exact step | "Add Async Checkpointing and stateful dataloader checkpoints for exact replay." |
| **Straggler / Elastic Training / Xid Errors** | Catch slow GPUs dragging thousands of ranks, auto-evict dead nodes, and harvest `dmesg` Xids | "Track per-rank step times for stragglers and auto-taint nodes throwing critical Xids." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **DualPipe & Zero-Bubble Pipeline (ZB-H1 / ZB-V)** | Splits backward pass into input-grad (`B`) and weight-grad (`W`), packing independent `W` compute right into idle bubbles — crushing PP Bubble Ratio near **0%** | "Use DualPipe or Zero-Bubble (B/W split) pipelining to erase PP bubbles and overlap MoE All-to-All." |
| **DeepEP (Low-Latency & High-Throughput MoE All-to-All)** | Bypasses bulky generic collectives using NVLink + IBGDA (GPU-initiated RDMA) for line-rate token dispatch/combine with zero SM starvation | "Model large-scale MoE All-to-All after DeepEP: intra-node NVLink + inter-node IBGDA async dispatch." |
| **USP (Unified Sequence Parallelism: Ulysses + Ring)** | Combines DeepSpeed Ulysses (minimal comm, head-count bound) with Ring Attention (unbounded length) on a 2D mesh to crush 1M-token training | "Run 512K–1M sequence training with USP hybrid: Ulysses intra-node, Ring inter-node." |
| **Stochastic Rounding** | Rounds probabilistically up/down based on fractional remainder — keeping low-precision BF16/FP8 updates **mathematically unbiased** even without FP32 master weights | "Enable Stochastic Rounding for master-weight-free BF16/FP8 updates so small gradients don't vanish." |
| **FP8 Delayed Scaling vs Online Per-Tile Scaling** | Legacy delayed scaling guesses scale from prior steps and overflows on spikes; online per-tile (1×128 / 128×128) scaling matches BF16 stability | "Replace fragile FP8 delayed scaling with fine-grained online per-tile scaling." |
| **Token-Level vs Sample-Level Loss Normalization** | **Silent bug that burned dozens of labs**: averaging micro-batch means under gradient accumulation or packing wildly overweights short samples and dilutes long ones | "Normalize gradients strictly by total valid tokens across the *entire* global batch, never mean-of-means." |
| **DiLoCo / MuLoCo (Low-Communication Cross-DC Training)** | Breaks single-datacenter power/IB walls: islands run dozens to hundreds of local inner steps before a sparse outer pseudo-gradient sync over WAN | "Train across loosely connected datacenter islands using DiLoCo / MuLoCo outer-momentum sync." |
| **NVLink SHARP (NVLS / In-Network Reduction)** | Offloads AllReduce summation directly into NVSwitch silicon as packets traverse the switch — doubling effective bandwidth with zero SM compute tax | "Enable NCCL NVLS (In-Network Reduction) on H100/B200 NVSwitch fabrics to free SMs for GEMMs." |
| **In-Memory Peer-to-Peer Checkpoint Recovery** | Why stall 1,000 GPUs reading 20TB from S3 when 1 node dies? Copy live weights directly from surviving peer RAM/VRAM in **30 seconds** | "Implement peer-to-peer in-memory checkpoint recovery to shrink single-node recovery from 15m to 30s." |
| **Double-Buffered Async Activation Offloading** | Instead of burning 30% extra FLOPs on recompute, stream layer $L-1$ activations to abundant host RAM over idle PCIe while layer $L$ computes, prefetching back on backward | "Use double-buffered PCIe activation offloading when host RAM is plentiful to preserve both VRAM and MFU." |
| **Silent Data Corruption (SDC) Canary** | At 10,000-GPU scale, hardware silently flips bits every few days without crashing — quietly poisoning multi-million-dollar runs unless caught by deterministic GEMM fingerprints | "Schedule periodic deterministic GEMM fingerprint canaries to catch and isolate SDC-infected GPUs." |
| **Data Mixing Laws (RegMix / DoReMi)** | Stops guesswork data ratios: fit a surrogate regression across small proxy mixes to predict the optimal domain recipe at scale | "Use RegMix proxy sweeps to solve for the optimal pre-training data mixture empirically." |
| **ZeRO++ (Quantized Collectives & Hierarchical Sharding)** | Quantizes AllGather weights to INT8/FP8 and ReduceScatter grads to INT4 across slow inter-node links, cutting cross-node comm volume 3–4x | "Enable hierarchical sharding + quantized collectives when scaling FSDP/ZeRO over constrained links." |
| **Loss-of-Plasticity & Effective Rank Monitoring** | In continual training/RL, dead units and collapsing weight rank make models stop learning new tasks; monitor effective rank and schedule resets/weight decay | "Track activation dead-ratio and weight effective rank on long RL runs to catch loss of plasticity." |

# 09 · Distributed LLM Training

> Getting loss to drop on 1 GPU is modeling. Keeping 1,000 GPUs humming at high MFU for a month without crashing is distributed training systems engineering.

---

## 1. Distributed Parallelism (3D / 5D)

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Data Parallelism (DP / DDP)** | Replicate model across GPUs, shard batches, and AllReduce gradients asynchronously | "Use bucketed DDP when the model fits on a single GPU." |
| **ZeRO-1 / 2 / 3 & FSDP** | Shard optimizer states (1), gradients (2), and parameters (3/FSDP) across GPUs to remove redundancy | "Use FSDP2 with Hybrid Sharding: shard parameters intra-node, replicate data-parallel inter-node." |
| **Tensor Parallelism (TP)** | Split large layer GEMMs across GPUs with per-layer AllReduces (keep inside high-speed NVLink) | "Restrict TP strictly within an 8-GPU NVLink domain — never stretch TP over slow Ethernet." |
| **Sequence Parallelism (SP)** | Shard LayerNorm/Dropout activations along sequence length alongside TP | "Always enable Sequence Parallelism with TP for essentially free activation-memory savings." |
| **Pipeline Parallelism (PP / 1F1B / Interleaved / DualPipe)** | Split layers across nodes; 1F1B and bidirectional DualPipe shrink idle pipeline bubbles | "Use Interleaved 1F1B or DualPipe across nodes to keep Pipeline Bubble Ratio under 5%." |
| **Context Parallelism (CP / Ring Attention)** | Shard ultra-long sequences (128K–1M) across GPUs, overlapping KV ring transfers with attention | "Turn on Context Parallelism (Ring / Ulysses) when 512K-token activations OOM." |
| **Expert Parallelism (EP)** | Distribute MoE experts across GPUs using All-to-All token dispatch and combine | "Map EP inside the high-bandwidth NVLink/NVL72 domain and monitor All-to-All skew." |
| **Token Dropping vs Dropless (MegaBlocks)** | Dropping overflow tokens on hot experts vs exact block-sparse Grouped GEMM with zero drops | "Use Dropless Grouped GEMM for MoE training so hot experts never silently drop tokens." |

---

## 2. Memory, Precision, Efficiency & Collectives

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **MFU (Model FLOPs Utilization)** | Useful model FLOPs achieved divided by hardware theoretical peak — the true efficiency north star | "Compute real MFU; never trust a misleading 'GPU Util 100%' readout from `nvidia-smi`." |
| **Activation Checkpointing (Recompute / Selective)** | Trade cheap recomputation during backward to slash activation VRAM; selective targets memory-heavy ops | "Use selective activation checkpointing on attention/activations rather than full-layer recompute." |
| **Mixed Precision (BF16 / FP8) & Master Weights** | Fast BF16/FP8 forward/backward paired with FP32 master weights so tiny updates don't underflow | "Verify optimizer states and master weights remain FP32 under BF16/FP8 training." |
| **Gradient Accumulation** | Sum gradients over multiple micro-batches before one optimizer step to reach large global batch size | "Match `Global Batch = Micro × GradAccum × DP` and wrap non-final steps in `no_sync()`." |
| **Compute-Communication Overlap** | Schedule NCCL collectives on parallel CUDA streams hidden behind GEMM compute | "Inspect PyTorch Profiler traces and hide exposed NCCL AllGather/ReduceScatter behind GEMMs." |
| **NCCL Collectives (AllReduce / AllGather / ReduceScatter / All-to-All)** | Core multi-GPU communication primitives governing bandwidth efficiency | "Decompose `AllReduce` into `ReduceScatter + AllGather` to align with ZeRO/SP." |
| **NVLink / NVSwitch / InfiniBand / RoCE (RDMA)** | Intra-node ultra-fast GPU fabric vs inter-node low-latency remote DMA networking | "Use topology-aware mapping: TP/EP on NVLink, PP/DP over InfiniBand/RoCE." |
| **Bubble Ratio** | Fraction of GPU time wasted waiting on upstream/downstream pipeline stages | "Increase micro-batch count or switch to bidirectional scheduling to crush bubble ratio." |

---

## 3. Data Pipeline, Stability & Cluster Fault Tolerance

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Sequence Packing** | Concatenate multiple short samples into full context windows with block-diagonal masks (zero padding waste) | "Use FlashAttention `varlen` + Sequence Packing to eliminate 40% wasted padding FLOPs." |
| **Async Checkpointing / Flash-Checkpoint** | Snapshot state to host RAM in seconds so GPUs resume immediately while storage flushes asynchronously | "Enable Async Checkpointing so hourly cluster saves cost seconds instead of minutes of GPU stall." |
| **Straggler** | One thermally throttled GPU or flaky NIC dragging thousands of synchronized ranks down | "Log per-rank step times and auto-cordon chronic straggler nodes." |
| **Elastic Training & Auto-Recovery** | Automatically evict dead nodes, swap spares, and resume from the latest checkpoint unattended | "Add node health probes and automated elastic restart so midnight hardware faults self-heal." |
| **Silent Data Corruption (SDC)** | Hardware bit-flips that don't throw errors but silently poison gradients and weights | "Run deterministic GEMM canary checks on idle nodes to catch SDC-infected GPUs." |
| **Deterministic Replay** | Exact dataloader offsets + RNG state snapshots to resume seamlessly or reproduce loss spikes | "Make the dataloader stateful so any training step supports exact deterministic replay." |
| **Data Loader Starvation** | CPU decompression/disk I/O lagging behind fast GPUs, leaving periodic bubbles on the timeline | "Fix data loader starvation with multi-worker prefetching and memory-mapped Parquet/bin shards." |
| **Xid Errors & NVLink Flap** | NVIDIA driver hardware fault codes separating soft-resettable glitches from RMA-worthy bad GPUs | "On NCCL timeout, dump `dmesg` Xid errors automatically and taint failing hardware." |

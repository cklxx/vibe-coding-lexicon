# 08 · Inference & Inference Acceleration

> LLM serving is a battle against hardware memory bandwidth, VRAM capacity, latency SLOs, and kernel launch overhead. Speak Roofline and hardware terms, and AI starts writing production CUDA/Triton/serving code.

---

## 1. Metrics & Performance Modeling

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Prefill vs Decode** | Parallel prompt ingestion (compute-bound) vs token-by-token autoregressive generation (memory-bandwidth-bound) | "Profile prefill and decode separately — their bottlenecks and optimizations are opposites." |
| **Compute-Bound vs Memory-Bandwidth-Bound** | Waiting on Tensor Core FLOPs vs waiting on HBM to stream weights onto the chip | "Batch=1 decode is strictly memory-bandwidth-bound: cutting weight bytes beats cutting FLOPs 10:1." |
| **Roofline Model & Arithmetic Intensity** | FLOPs/Byte ratio proving whether a kernel hits the bandwidth slope or compute ceiling | "Calculate this kernel's arithmetic intensity and plot it on the GPU roofline before optimizing." |
| **TTFT / TPOT / ITL** | Time-To-First-Token, Time-Per-Output-Token, and Inter-Token Latency | "Set explicit SLOs: TTFT < 300ms for responsiveness and P99 ITL < 35ms for smooth streaming." |
| **Goodput** | Real useful throughput achieved *while meeting* TTFT and TPOT SLOs (not raw over-batched TPS) | "Plot maximum SLO-compliant Goodput instead of unconstrained peak TPS." |
| **Latency-Throughput Tradeoff** | Bigger batches boost GPU efficiency at the expense of per-user token speed | "Sweep batch size 1..256 and plot single-user TPOT vs aggregate throughput." |

---

## 2. KV Cache & Serving Engine Architecture

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **KV Cache** | Cached Key/Value tensors of past tokens avoiding quadratic recomputation per generated token | "Compute exact KV cache GB at 128K context, batch 32, and decide whether to enable FP8 KV." |
| **PagedAttention** | OS-style virtual memory paging for non-contiguous KV blocks eliminating VRAM fragmentation (vLLM) | "Manage KV memory in fixed-size pages via block tables to stop mixed-length fragmentation." |
| **Prefix Caching / RadixAttention** | Reusing already-computed KV prefixes across shared system prompts and multi-turn chats (SGLang) | "Keep system prompts and tool schemas byte-identical to maximize Prefix Caching hit rate." |
| **Continuous Batching** | Iteration-level scheduling inserting new requests the instant any slot finishes | "Replace static batching with iteration-level continuous batching." |
| **Chunked Prefill** | Splitting giant prompts into chunks interleaved with decode so one long input never freezes other users | "Enable Chunked Prefill so a 64K upload doesn't spike ITL for every active user." |
| **Disaggregated Prefill-Decode** | Dedicated prefill nodes streaming KV cache over RDMA/NVLink to dedicated decode nodes | "Adopt disaggregated prefill-decode to eliminate prefill/decode interference under heavy load." |
| **FlashAttention / FlashDecoding** | SRAM-tiled online softmax avoiding $O(N^2)$ HBM writes; FlashDecoding splits long KV sequences across SMs | "Use FlashDecoding (Split-KV) to saturate all SMs during single-request long-context decode." |
| **KV Cache Offloading / Compression / Eviction** | Async tiering of cold session KV to CPU RAM/NVMe or importance-based token eviction | "Offload idle agent-session KV asynchronously to host RAM/NVMe with prefetching on resume." |

---

## 3. Quantization, Speculative Decoding & GPU Kernels

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **PTQ vs QAT** | Post-Training Quantization (fast calibration) vs Quantization-Aware Training (essential at ultra-low bits) | "Validate 4-bit with PTQ first; drop to QAT or logit-KL distillation when pushing to 2-bit/1-bit." |
| **Weight-Only (W4A16) vs W8A8 / FP8 / MXFP4 / NVFP4** | Bandwidth-saving weight compression vs low-precision Tensor Core compute acceleration | "Use W4A16/MXFP4 for low-batch edge decode; use FP8 W8A8 for high-throughput serving." |
| **AWQ / GPTQ / SmoothQuant / Vector Quantization (VQ)** | Salient channel protection, Hessian error compensation, outlier smoothing, and multi-D codebook VQ | "Apply SmoothQuant or Hadamard rotation before quantizing layers with severe activation outliers." |
| **Speculative Decoding (Draft / Eagle / Medusa)** | Draft K tokens cheaply and verify in one parallel target forward pass — mathematically lossless | "Attach Eagle-3 speculative decoding for 2–3x lossless speedup on latency-sensitive low-batch traffic." |
| **Kernel Fusion** | Combining small ops (RMSNorm + Quant + Residual Add) into one kernel to skip round-trips to HBM | "Fuse dequantization directly into the GEMV kernel so dequantized weights never touch HBM." |
| **CUDA Graph** | Capturing and replaying the full forward launch sequence in one call to kill Python/CPU overhead | "Wrap the decode loop in CUDA Graphs to eliminate millisecond-scale kernel launch overhead." |
| **Tensor Cores / Warp / SRAM / HBM** | Matrix units, 32-thread lockstep warps, on-chip shared memory, and off-chip high-bandwidth memory | "Do warp-level reductions, stage tiles in shared memory, and pad to avoid bank conflicts." |
| **Memory Coalescing & Occupancy** | Contiguous per-warp HBM loads plus enough active warps to hide memory latency | "Verify coalesced HBM access and real achieved bandwidth in Nsight Compute." |
| **Tiling & Double Buffering (TMA / Async Copy)** | Prefetching the next tile asynchronously into SRAM while computing on the current tile | "Add multi-stage software pipelining / double buffering in the Triton kernel to hide HBM latency." |
| **Structured Sparsity (2:4) & Pruning** | Zeroing 2 of every 4 weights to unlock real 2x NVIDIA Sparse Tensor Core hardware speedups | "Unstructured sparsity gives zero speedup on GPUs — prune strictly to 2:4 structured sparsity." |

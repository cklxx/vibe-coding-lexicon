# 08 · Inference & Inference Acceleration

> Foundation words make vLLM / SGLang fly. Mastery words drop straight into Hopper/Blackwell Tensor Cores, warp specialization, Hadamard rotation quantization, VQ LUT kernels, and disaggregated RDMA KV architectures.
>
> - **🟢 Foundation Tier**: Roofline modeling, KV cache, batching, standard quantization & fusion
> - **🔥 Mastery Tier**: Hopper/Blackwell async kernels, ultra-low-bit VQ/rotation, zero-overhead scheduling & grammar decoding

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Prefill vs Decode** | Compute-bound parallel prompt ingestion vs memory-bandwidth-bound token generation | "Profile prefill and decode separately — their bottlenecks are polar opposites." |
| **Roofline Model & Arithmetic Intensity** | FLOPs/Byte ratio proving whether a kernel hits bandwidth or compute ceilings | "Calculate arithmetic intensity and locate the kernel on the GPU roofline before tuning." |
| **TTFT / TPOT / ITL / Goodput** | First-token, per-token, inter-token latency, and maximum SLO-compliant throughput | "Plot maximum Goodput under TTFT and ITL SLOs — not unconstrained peak TPS." |
| **KV Cache & PagedAttention** | Cached historical K/V tensors managed like OS virtual memory pages to kill fragmentation | "Size 128K KV cache memory and manage blocks with PagedAttention." |
| **Prefix Caching / RadixAttention** | Reuse KV prefixes across shared system prompts and multi-turn conversations (90% TTFT cut) | "Keep system prompts and tool definitions byte-identical to maximize Prefix Caching hits." |
| **Continuous Batching & Chunked Prefill** | Iteration-level slot scheduling + splitting long prompts so one giant upload never stalls decode | "Enable iteration-level Continuous Batching and Chunked Prefill." |
| **FlashAttention / FlashDecoding** | SRAM-tiled online softmax avoiding $O(N^2)$ HBM writes; Split-KV saturates SMs on long single decode | "Use FlashDecoding (Split-KV) to keep all SMs busy during single-request long-context decode." |
| **PTQ / QAT / W4A16 / FP8 / MXFP4** | Quantization recipes & precision formats for bandwidth vs Tensor Core speedups | "Use W4A16/MXFP4 for low-batch edge decode; use FP8 W8A8 for high-throughput serving." |
| **Speculative Decoding (Draft / Eagle / Medusa)** | Draft K tokens cheaply and verify in one target forward pass — mathematically lossless 2–3x speedup | "Attach Eagle-3 speculative decoding for lossless low-batch latency reduction." |
| **Kernel Fusion & CUDA Graph** | Fuse small ops to skip HBM round-trips + capture launch graphs to eliminate Python/CPU overhead | "Fuse dequantization into GEMV and wrap the decode loop in CUDA Graphs." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **Warp Specialization (Producer-Consumer Kernels)** | The defining Hopper/Blackwell kernel paradigm (FlashAttention-3/4): dedicated producer warps stream tiles via TMA while consumer warps feed Tensor Cores continuously with **zero stalls** | "Structure the Hopper kernel with Producer-Consumer Warp Specialization overlapping TMA loads and WGMMA." |
| **Persistent Kernels / Megakernel** | Keep one persistent kernel resident across all SMs scheduling entire Transformer layers via on-GPU work queues, crushing launch and global barrier overhead to microseconds | "For extreme low-batch latency, explore fusing an entire layer into a Persistent Megakernel." |
| **TMA (Tensor Memory Accelerator) & WGMMA / `tcgen05`** | Dedicated hardware multi-D tensor copy engine feeding Shared Memory asynchronously, freeing compute threads from address math | "Use TMA async tensor copies with WGMMA / Blackwell `tcgen05` inside CUTLASS/Triton kernels." |
| **Shared Memory Swizzling (Bank Conflict Elimination)** | 32 threads hitting the same Shared Memory bank serialize 32x slower; XOR swizzle layouts drop bank conflicts to exactly zero | "Apply XOR swizzling to Shared Memory tiles and verify zero bank conflicts in Nsight Compute." |
| **Register Pressure & Register Spilling** | Too many registers per thread collapses SM occupancy or spills silently to glacial HBM-backed local memory (`lmem`) | "Inspect `--ptxas-options=-v` for register count and `lmem` spills; trim tile sizes if spilling occurs." |
| **Split-K / Stream-K GEMM** | When tiny-batch decode produces fewer output tiles than SMs, split the reduction K dimension across idle SMs to eliminate wave-quantization waste | "Enable Split-K or Stream-K scheduling on skinny decode GEMMs to eliminate tail-wave stalls." |
| **Hadamard Transform / QuaRot / SpinQuant** | Orthogonal Walsh-Hadamard rotation spreads massive activation/weight outlier spikes uniformly across channels — making **4-bit/FP4 nearly lossless** | "Inject online/offline Hadamard rotation (QuaRot / SpinQuant) before 4-bit quantization to crush outliers." |
| **FP8 Fine-Grained Block-Wise Scaling (1×128 / 128×128)** | Tensor-wide FP8 scaling collapses easily; DeepSeek-style 1×128 activation and 128×128 weight block scaling matches BF16 accuracy | "Upgrade coarse per-tensor FP8 to fine-grained 1×128 / 128×128 block-wise scaling." |
| **Vector Quantization (VQ) & LUT-GEMV** | Breaks scalar 1–2 bit information-theoretic ceilings by packing 4–8 weights into multi-D codebook indices fused into on-chip LUT-GEMV kernels (fitting 500B+ MoEs on 1 box) | "Push past 2-bit with multi-D Vector Quantization + a fused Triton/CUDA LUT-GEMV kernel." |
| **Hysteresis Dual-Tier Hot/Cold Expert Offloading** | Run 500B+ MoEs on a single machine with **zero skipped experts and zero SSD stalls**: keep hot experts in high-precision LRU cache and cold experts resident in 1-bit VQ RAM | "Build a hysteresis Hot-LRU high-precision cache backed by a RAM-resident compressed cold tier for single-box MoEs." |
| **Attention Sinks & KV Eviction (StreamingLLM / SnapKV)** | Models dump huge attention mass onto the first few tokens regardless of meaning (Attention Sinks); pinning sinks + sliding/high-attention tokens enables infinite streaming | "Always pin the first 4 Attention Sink tokens before evicting cold KV blocks via SnapKV/H2O." |
| **Disaggregated PD + RDMA KV Pool (Mooncake / NIXL)** | KV-centric serving: prefill nodes stream KV blocks zero-copy over RDMA to decode nodes or pooled DRAM/NVMe KV stores, isolating TTFT and ITL completely | "Adopt Mooncake/NIXL-style disaggregated PD with RDMA KV transfer and pooled KV caching." |
| **Two-Batch Overlap (TBO) / Micro-Batch Ping-Pong** | Split a batch into micro-batches A & B: while A runs MoE All-to-All communication, B saturates GPU Attention/GEMM — hiding network latency completely | "Enable Two-Batch Overlap (micro-batch ping-pong) in multi-node MoE serving to hide All-to-All." |
| **EPLB (Expert Parallel Load Balancing)** | Live MoE traffic is brutally skewed; dynamically replicate hottest experts across GPUs to flatten straggler tail latency | "Turn on dynamic Expert Parallel Load Balancing (EPLB) replicating hot experts from rolling traffic stats." |
| **Zero-Overhead CPU Scheduler (Async Overlap)** | Prepare step $t+1$'s sampling and inputs asynchronously on CPU while GPU executes step $t$ — zero host-sync green bubbles | "Refactor the serving loop into a Zero-Overhead Async Scheduler — never block GPU waiting on Python `.item()`." |
| **Constrained Decoding FSM (XGrammar / Jump-Forward)** | Compiles JSON Schema/Regex into microsecond bitmask FSMs and **Jump-Forwards** deterministic syntax tokens (`{"name": "`) at zero forward-pass cost | "Wire JSON/tool-call outputs to XGrammar FSM masking + Jump-Forward decoding." |
| **Suffix Decoding / Prompt Lookup Decoding** | Zero-parameter speculative decoding: code edits and agents repeat context heavily — match context suffixes to speculate 5–10 tokens for free | "Enable Suffix / Prompt-Lookup speculative decoding on coding and RAG workloads for free speedups." |

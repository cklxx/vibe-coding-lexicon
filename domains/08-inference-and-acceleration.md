# 08 · 推理与推理加速 (LLM Inference & Acceleration)

> 推理优化的本质是和硬件带宽、显存容量、延迟与吞吐打交道。说出下面这些词，AI 就能从 Roofline 瓶颈出发写 Triton / CUDA / Serving 级代码。

---

## 一、核心指标与系统瓶颈 (Metrics & Performance Model)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Prefill vs Decode** | 预填充 vs 解码阶段 | Prefill 并行吞 Prompt（算力受限）；Decode 逐 Token 自回归生成（显存带宽受限） | 「把 Prefill 和 Decode 分开 profile，两阶段的瓶颈和调优手段完全相反」 |
| **Compute-Bound vs Memory-Bandwidth-Bound** | 算力受限 vs 显存带宽受限 | GPU 是忙着做矩阵乘（GEMM），还是傻等 HBM 把权重搬进芯片 | 「Batch=1 的 Decode 是典型 Memory-Bandwidth-Bound，降权重字节数比砍 FLOPs 管用 10 倍」 |
| **Roofline Model & Arithmetic Intensity** | 屋顶线模型与算术强度 | FLOPs / Bytes 决定算子撞在带宽斜坡还是算力天花板上 | 「先算这个自定义算子的 Arithmetic Intensity，画在 Roofline 上确认优化上限」 |
| **TTFT / TPOT / ITL** | 首字延迟 / 单 Token 耗时 / Token 间延迟 | Time-To-First-Token、Time-Per-Output-Token、Inter-Token Latency | 「分别设 SLA：TTFT < 300ms 控交互响应，ITL P99 < 35ms 保流式打字流畅」 |
| **Goodput** | 有效吞吐 | 在同时满足 TTFT 和 TPOT SLA 约束下的真实有效吞吐（而非硬塞大 Batch 刷假高吞吐） | 「别只报峰值 TPS，画出满足 SLO 下的最大 Goodput 曲线」 |
| **Latency-Throughput Tradeoff** | 延迟-吞吐权衡 | 增大 Batch 提升 GPU 利用率，但会拖慢单请求体验 | 「扫描 Batch Size 1 到 256，画出单请求 TPOT vs 系统总吞吐的权衡曲线」 |

---

## 二、内存、调度与服务引擎优化 (KV Cache & Serving Architecture)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **KV Cache** | 键值缓存 | 缓存历史 Token 的 Key/Value 矩阵，避免每生成一个新词都重算全量上下文 | 「估算 128K 上下文、Batch=32 下 KV Cache 的显存占用，决定是否开 FP8 KV」 |
| **PagedAttention** | 分页注意力 | 借鉴 OS 虚拟内存分页管理 KV Cache，消除显存碎片化浪费（vLLM 核心） | 「用固定 Block Size 的页表管理非连续 KV 块，消除长短请求混跑的显存碎片」 |
| **Prefix Caching / RadixAttention** | 前缀缓存 / 基数树注意力 | 多轮对话、System Prompt、Few-Shot 共享已计算的 KV 前缀，TTFT 直降 90%（SGLang 核心） | 「保持 System Prompt 和工具定义前缀严格不变，最大化 Prefix Caching 命中率」 |
| **Continuous Batching** | 连续批处理（迭代级调度） | 一条请求生成完立刻释放槽位并插入新请求，不再傻等整个静态 Batch 最慢那条 | 「把静态批处理改成 Iteration-Level Continuous Batching」 |
| **Chunked Prefill** | 分块预填充 | 把超长 Prompt 切成小块与 Decode 混批调度，避免长请求到来瞬间卡死所有在线用户 | 「开启 Chunked Prefill，防止一个 64K 文档输入导致全机 ITL 飙升」 |
| **Disaggregated Prefill-Decode (PD 分离)** | PD 分离架构 | 专门的 Prefill 节点算首字，通过高速网络/RDMA 把 KV Cache 传给专门的 Decode 节点 | 「高并发长上下文场景采用 PD 分离，彻底消除 Prefill 和 Decode 互相干扰」 |
| **FlashAttention / FlashDecoding** | 闪存注意力与解码加速 | 通过 Tiling 在片上 SRAM 内完成注意力在线 Softmax，避免把 $O(N^2)$ 中间矩阵写回 HBM；FlashDecoding 在超长序列上沿序列维并行切分 | 「长上下文单请求 Decode 用 FlashDecoding（Split-KV）打满所有 SM」 |
| **KV Cache Offloading / Compression / Eviction** | KV 卸载、压缩与驱逐 | 冷会话 KV 异步换出到 CPU RAM/NVMe，或按注意力重要度驱逐低价值 Token | 「多轮 Agent 历史会话上异步 CPU/SSD KV Offloading，做到零感知回温」 |

---

## 三、量化、解码加速与底层算子 (Quantization, Speculative Decoding & Kernels)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **PTQ vs QAT** | 训练后量化 vs 量化感知训练 | 训完直接校准压缩（快）vs 训练中模拟量化噪声（极低比特保精度） | 「4-bit 先跑 PTQ 验证精度，若压到 2-bit/1-bit 掉点明显再补 QAT 或蒸馏」 |
| **Weight-Only (W4A16) vs W8A8 / FP8 / MXFP4 / NVFP4** | 权重量化 vs 权重激活双量化 | Decode 阶段 W4A16 省带宽立竿见影；Prefill/大 Batch 需 FP8/W8A8 吃满低精度 Tensor Core | 「端侧单并发优先 W4A16/MXFP4；大吞吐集群线上推理上 FP8 W8A8」 |
| **AWQ / GPTQ / SmoothQuant / Vector Quantization (VQ)** | 主流量化算法 | 保护显著权重通道（AWQ）、Hessian 误差补偿（GPTQ）、平滑激活离群值（SmoothQuant）、高维码本矢量量化（VQ） | 「激活存在明显 Outlier 通道时，先做 SmoothQuant / Hadamard 旋转再量化」 |
| **Speculative Decoding (Draft / Eagle / Medusa)** | 投机解码 | 小模型/预测头一次草拟 K 个 Token，大模型单次并行验证，数学上保证输出分布 100% 等价 | 「低 Batch 延迟敏感场景加 Eagle-3 Speculative Decoding，实现 2–3x 无损加速」 |
| **Kernel Fusion** | 算子融合 | 把多个小算子（如 RMSNorm + Quant + Residual Add）合成一个 GPU Kernel，省掉反复读写 HBM | 「把解量化和 GEMV 融合成单个 Fused Kernel，杜绝中间结果写回 HBM」 |
| **CUDA Graph** | CUDA 图捕获 | 录下整个推理前向的 GPU Kernel 发射序列，单次提交执行，消除 Python/CPU Launch Overhead | 「小模型和 Decode 循环必须包一层 CUDA Graph，干掉毫秒级 CPU 调度开销」 |
| **Tensor Cores / Warp / SRAM (Shared Memory) / HBM** | GPU 硬件层级 | 矩阵加速单元 / 32 线程锁步调度单元 / 片上超高速缓存 / 片外高带宽显存 | 「按 Warp 粒度做归约，把复用 tile 放进 Shared Memory，严防 Bank Conflict」 |
| **Memory Coalescing & Occupancy** | 内存合并访问与占用率 | 相邻线程访问连续显存地址合并事务；平衡寄存器用量保持足够活跃 Warp 掩盖访存延迟 | 「检查 Kernel 访存步幅确保 Memory Coalescing，用 Nsight Compute 看真实带宽利用率」 |
| **Tiling & Double Buffering (TMA / Async Copy)** | 分块与双缓冲异步预取 | 边算当前数据块边异步搬下一块进 SRAM，把访存延迟藏在计算背后 | 「在 Triton / CUTLASS Kernel 里加多级流水线 Double Buffering 掩盖 HBM 延迟」 |
| **Structured Sparsity (2:4) & Pruning** | 结构化稀疏与剪枝 | 每 4 个权重置零 2 个，直接吃上 NVIDIA Sparse Tensor Core 硬件 2x 加速 | 「非结构化稀疏硬件吃不到加速，要做稀疏就按 2:4 Structured Sparsity 剪枝」 |

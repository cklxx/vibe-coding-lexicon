# 08 · 推理与推理加速 (LLM Inference & Acceleration)

> 基础词让你把 vLLM / SGLang 跑得飞起；高阶词直接穿透到 Hopper/Blackwell Tensor Core、Warp 专业化、Hadamard 旋转量化、向量量化 LUT Kernel 与 PD 分离架构最深处。
>
> - **🟢 基础组**：Roofline 建模、KV Cache、批处理、常规量化与算子基础
> - **🔥 高阶提升组**：Hopper/Blackwell 硬件黑魔法、极低比特 VQ/旋转量化、零开销调度与结构化解码

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Prefill vs Decode** | 预填充 vs 解码阶段 | Prefill 算力受限（Compute-Bound）；Decode 显存带宽受限（Memory-Bandwidth-Bound） | 「把 Prefill 和 Decode 分开 profile，两阶段瓶颈完全相反」 |
| **Roofline Model & Arithmetic Intensity** | 屋顶线模型与算术强度 | FLOPs / Bytes 决定算子撞在带宽斜坡还是算力天花板上 | 「先算这个自定义 Kernel 的 Arithmetic Intensity 再决定怎么优化」 |
| **TTFT / TPOT / ITL / Goodput** | 首字/单词/词间延迟与有效吞吐 | 在同时满足 TTFT 与 TPOT SLO 约束下的真实有效吞吐 | 「别只报峰值 TPS，画出满足 SLO 约束的最大 Goodput 曲线」 |
| **KV Cache & PagedAttention** | 键值缓存与分页注意力 | 缓存历史 KV 避免重算 + 虚拟内存分页消灭长短请求混跑显存碎片 | 「按固定 Block Size 分页管理 KV Cache，算出 128K 上下文显存上限」 |
| **Prefix Caching / RadixAttention** | 前缀缓存 / 基数树复用 | 多轮对话和共享 System Prompt 直接复用历史 KV，TTFT 暴降 90% | 「固定 System Prompt 和工具 Schema 前缀不变，拉满 Prefix Caching 命中率」 |
| **Continuous Batching & Chunked Prefill** | 连续批处理与分块预填充 | 迭代级即时插队 + 把超长输入切块与 Decode 混批防全机卡顿 | 「开启 Iteration-Level Continuous Batching 和 Chunked Prefill」 |
| **FlashAttention / FlashDecoding** | 闪存注意力与长序列 Split-KV 解码 | SRAM 分块在线 Softmax 不把 $O(N^2)$ 矩阵写回 HBM；长序列沿 KV 切分打满 SM | 「单请求长上下文 Decode 启用 FlashDecoding (Split-KV) 打满全部 SM」 |
| **PTQ / QAT / W4A16 / FP8 / MXFP4** | 量化方法与常见精度格式 | 训练后量化 vs 感知训练；权重量化省带宽 vs W8A8/FP8 吃满低精度 Tensor Core | 「单并发 Decode 优先 W4A16/MXFP4 压带宽，高吞吐线上服务上 FP8」 |
| **Speculative Decoding (Draft / Eagle / Medusa)** | 投机解码 | 便宜草稿头一次猜 K 个词、主模型单次并行验证，数学 100% 无损提速 2–3x | 「低 Batch 延迟敏感场景加 Eagle-3 Speculative Decoding」 |
| **Kernel Fusion & CUDA Graph** | 算子融合与图捕获 | 合并小算子省掉 HBM 反复读写 + 录制发射序列干掉 Python/CPU 调度开销 | 「把解量化和 GEMV 融合，整个 Decode 循环包进 CUDA Graph」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Warp Specialization (Producer-Consumer Kernels)** | Warp 专业化（生产者-消费者异步核） | Hopper/Blackwell 时代写巅峰算子（FlashAttention-3/4）的核心范式：一部分 Warp 专职用 TMA 异步搬数据，另一部分 Warp 专职喂 Tensor Core 算矩阵乘，**零空等** | 「Hopper Kernel 改用 Producer-Consumer Warp Specialization，把 TMA 访存与 WGMMA 计算彻底解耦重叠」 |
| **Persistent Kernels / Megakernel** | 持久化核函数 / 超级融合核 | 不再让 CPU 反复 Launch 几百个小 Kernel，而是常驻占满所有 SM 的一个 Persistent Kernel，在 GPU 内部用软队列直接调度全层推理，压榨到微秒级延迟 | 「极低 Batch 极限延迟场景，探索把整个 Transformer 层融合成 Persistent Megakernel 消除 Launch 与全局同步开销」 |
| **TMA (Tensor Memory Accelerator) & WGMMA / `tcgen05`** | 张量内存加速器与异步矩阵指令 | 硬件级多维张量搬运引擎直接从 HBM 异步灌入 Shared Memory，彻底解放计算线程的索引计算与地址寄存器 | 「在 CUTLASS/Triton 核里用 TMA 替代手动向量加载，配合 WGMMA / Blackwell `tcgen05` 吃满峰值」 |
| **Shared Memory Swizzling (Bank Conflict Elimination)** | 共享内存交错排布（消除体冲突） | 32 个线程同时访问同一个 Shared Memory Bank 会瞬间串行化暴跌 32 倍速度；按 XOR Swizzle 公式错位存储彻底归零 Bank Conflict | 「给 Shared Memory Tile 加上 XOR Swizzling 布局，在 Nsight Compute 里把 Shared Bank Conflicts 压到 0」 |
| **Register Pressure & Register Spilling** | 寄存器压力与溢出 | 单个线程用了太多寄存器会导致 SM 活跃 Warp 数骤降（Occupancy 崩盘），甚至把变量溢出到慢如蜗牛的 Local Memory（实为 HBM） | 「用 `--ptxas-options=-v` 检查每线程寄存器用量与 `lmem` 溢出，必要时减 Tile 尺寸或调 `maxrregcount`」 |
| **Split-K / Stream-K GEMM** | 沿归约维切分与流式负载均衡矩阵乘 | 当 Batch 很小（如 Decode 的瘦高矩阵）导致输出块数远少于 SM 数时，把内部 K 维切分到闲置 SM 并行算再归约，直接救活 GPU 利用率 | 「瘦小矩阵 Decode GEMM 启用 Split-K 或 Stream-K 调度，消灭 Wave Quantization 尾波浪费」 |
| **Hadamard Transform / QuaRot / SpinQuant** | 阿达玛正交旋转去离群值量化 | 激活/权重里总有几个超大 Outlier 通道毁掉低比特量化；乘一个计算不变的正交 Hadamard 矩阵瞬间把尖峰能量均匀摊平，**4-bit 几乎零精度损失** | 「4-bit / FP4 量化掉点时，在线/离线注入 Walsh-Hadamard 旋转（QuaRot / SpinQuant）平滑离群通道」 |
| **FP8 Fine-Grained Block-Wise Scaling (1×128 / 128×128)** | 细粒度分块缩放 FP8 | 整张张量共用一个 Scale 极易精度崩溃；DeepSeek 式激活 1×128、权重 128×128 块级动态缩放直接把 FP8 精度拉平到 BF16 | 「FP8 GEMM 抛弃粗糙 Per-Tensor 缩放，升级到 1×128 / 128×128 Block-Wise Scaling」 |
| **Vector Quantization (VQ) & LUT-GEMV** | 多维矢量量化与查表矩阵向量乘 | 突破传统标量 1-bit/2-bit 信息论极限：把 4–8 个权重打包成高维向量查小码本（Codebook），在片上寄存器/SRAM 用查表（LUT）融合解量化，实现单机跑 500B+ MoE | 「极限显存压缩（1–2 bit）上高维 Vector Quantization + Fused Triton/CUDA LUT-GEMV Kernel」 |
| **Hysteresis Dual-Tier Hot/Cold Expert Offloading** | 滞回双层冷热专家缓存 | 针对超大规模 MoE 单机部署：热点专家驻留高精度热层、长尾冷专家常驻超低比特（如 1-bit VQ）内存冷层，配合滞回 LRU 做到**零跳过专家、零 SSD 卡顿** | 「单机跑超大 MoE 时设计 Hot-LRU 高精度热缓存 + 常驻压缩冷层，并用滞回机制防频繁换入换出」 |
| **Attention Sinks & KV Eviction (StreamingLLM / SnapKV)** | 注意力汇点与智能 KV 驱逐 | 神奇现象：哪怕前几个初始 Token 毫无语义，模型也会把巨量注意力分数锚定在上面（Attention Sinks）；保留 Sink + 局部滑窗/高注意力 Token 可无限续写不崩溃 | 「超长流式代理会话必须永远钉死前 4 个 Attention Sinks Token，再按 SnapKV/H2O 驱逐低分历史 KV」 |
| **Disaggregated PD + RDMA KV Transfer (Mooncake / NIXL)** | PD 分离与池化 KV 缓存（以 KV 为中心的架构） | Prefill 节点算完 KV 直接通过 RDMA 零拷贝灌入 Decode 节点或分布式 DRAM/NVMe KV 池，彻底解耦算力配比与 SLO 干扰 | 「多机高并发推理按 Mooncake/NIXL 范式分离 Prefill 与 Decode 池，通过 RDMA 异步直传 KV Block」 |
| **Two-Batch Overlap (TBO) / Micro-Batch Ping-Pong** | 双微批乒乓掩盖 | 把一个 Batch 劈成 A/B 两个微批：A 在做 MoE All-to-All 通信时 B 正好占满 GPU 算 Attention/GEMM，把分布式通信完全藏进计算间隙 | 「大 MoE 多机推理开启 Two-Batch Overlap，用双微批 Ping-Pong 彻底掩盖 All-to-All 延迟」 |
| **EPLB (Expert Parallel Load Balancing)** | 专家并行动态冗余负载均衡 | 线上真实流量极度偏斜，少数热门专家把整组卡拖垮；动态复制最热的专家副本分散到多张卡，瞬间拉平尾延迟 | 「大 MoE 推理开启 EPLB，按滑动窗口统计热门专家访问分布并动态布置冗余副本」 |
| **Zero-Overhead CPU Scheduler (Async Overlap)** | 零开销异步重叠调度器 | 让 CPU 在 GPU 跑第 $t$ 步计算的同时，异步提前把第 $t+1$ 步的采样调度与输入打包准备好，彻底消除步间 GPU 绿色空泡 | 「重构推理引擎主循环为 Zero-Overhead Async Scheduler，绝不让 GPU 等 Python 逐 Token 同步 `item()`」 |
| **Constrained / Grammar-Guided Decoding (XGrammar / Jump-Forward)** | 语法受限结构化解码与快进 | 把 JSON Schema / Regex 编译成极速位掩码 FSM（微秒级遮罩非法 Token），遇到固定模板字符（如 `{"name": "`）直接 **Jump-Forward 跳过推理零成本填入** | 「结构化 JSON/Tool-Call 输出接入 XGrammar 零开销 FSM 掩码 + Jump-Forward 提速」 |
| **Suffix Decoding / Prompt Lookup Decoding** | 后缀树投机与原文查表解码 | 无需训练任何小 Draft 模型：代码编辑、RAG 和 Agent 场景大量文本直接复现上下文片段，用后缀树零算力瞬间猜中 5–10 个 Token | 「代码改写和 Agent 工具调用场景默认开启 Suffix / Prompt-Lookup Speculative Decoding，零显存白嫖加速」 |

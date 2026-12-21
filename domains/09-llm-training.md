# 09 · 大模型训练与分布式系统 (LLM Training & Distributed Systems)

> 单卡跑通叫写模型，千卡集群稳跑一个月不掉 MFU 叫训练系统工程。这些词决定你能不能跟 AI 一起拆穿显存 OOM、通信瓶颈与集群抖动。

---

## 一、分布式并行策略 (Distributed Parallelism: 3D / 5D)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Data Parallelism (DP / DDP)** | 数据并行 | 每张卡放完整模型，切分不同数据 Batch 算梯度后做 AllReduce 同步 | 「模型单卡放得下时优先 DDP，通信只在反向阶段按 Bucket 异步同步」 |
| **ZeRO-1 / 2 / 3 & FSDP** | 零冗余优化器与完全分片数据并行 | 按阶段把优化器状态（ZeRO-1）、梯度（ZeRO-2）、模型参数（ZeRO-3/FSDP）切分到各卡消除冗余显存 | 「用 FSDP2（Per-Parameter Sharding）配合 Hybrid Sharding，机内切参数、机间做 DP」 |
| **Tensor Parallelism (TP)** | 张量并行 | 把单层大矩阵沿行列切开放到多卡协作算，每层需两次高频 AllReduce（通常限机内 NVLink） | 「TP 严格限制在单机 8 卡 NVLink 内，绝不要跨低速以太网拉 TP」 |
| **Sequence Parallelism (SP)** | 序列并行 | 把 TP 之外的 LayerNorm/Dropout 激活也沿序列维度切分，消除重复激活显存 | 「开 TP 时顺手把 Sequence Parallelism 打开，几乎零成本再省一大块激活显存」 |
| **Pipeline Parallelism (PP / 1F1B / Interleaved / DualPipe)** | 流水线并行 | 按层切分模型到不同机器；1F1B 与双向 DualPipe 用来极限压缩流水线空泡（Bubble） | 「跨机扩展用 Interleaved 1F1B 或 DualPipe 压缩 Pipeline Bubble Ratio」 |
| **Context Parallelism (CP / Ring Attention)** | 上下文并行 / 环形注意力 | 超长序列（128K–1M）沿序列维切分到多卡，边传 KV 块边算注意力掩盖通信 | 「单条 512K 序列训练激活爆显存，上 Context Parallelism（Ring / Ulysses）」 |
| **Expert Parallelism (EP)** | 专家并行 | MoE 不同专家分散在不同 GPU，通过 All-to-All Token Dispatch/Combine 路由计算 | 「大 MoE 优先把 EP 铺满高带宽域（NVLink/GB200 NVL72），优化 All-to-All 负载均衡」 |
| **Token Dropping vs Dropless (MegaBlocks)** | 丢弃 Token vs 无丢弃路由 | 专家超载时是直接截断丢弃，还是用块稀疏矩阵（Grouped GEMM）全算保精度 | 「MoE 训练用 Dropless Grouped GEMM，避免热点专家 Token Dropping 伤精度」 |

---

## 二、显存、精度、效率与底层通信 (Memory, Precision & Communication)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **MFU (Model FLOPs Utilization)** | 模型算力利用率 | 实际有效模型计算吞吐占硬件理论峰值算力的比例（衡量训练效率的终极标尺） | 「算清楚当前集群的真实 MFU，别被 GPU Utilization 100% 假象骗了」 |
| **Activation Checkpointing (Recompute / Selective)** | 激活重计算（选择性） | 省下反向传播要用的中间激活显存，反向时按需重算；Selective 只重算便宜的 Attention | 「用 Selective Activation Checkpointing，只重算显存最肥、算力占比最低的算子」 |
| **Mixed Precision (BF16 / FP8) & Master Weights** | 混合精度与 FP32 主权重 | 前反向用 BF16/FP8 飙速度，优化器里保留 FP32 Master Weights 防止小梯度更新下溢消失 | 「开 BF16/FP8 训练时确认 Optimizer States 和 Master Weights 保持 FP32」 |
| **Gradient Accumulation** | 梯度累积 | 用多步小 Micro-Batch 累加梯度再更新一次，等效实现大 Global Batch Size | 「按 `Global Batch = Micro × GradAccum × DP` 对齐超参，注意只在最后一步同步梯度（`no_sync`）」 |
| **Compute-Communication Overlap** | 计算与通信掩盖 | 让梯度 AllReduce / 参数 AllGather 与矩阵乘法在不同 CUDA Stream 并行，把通信耗时藏起来 | 「用 PyTorch Profiler 看 Timeline，把暴露在外的 NCCL 通信块通过 Prefetch 和 Overlap 藏进 GEMM 里」 |
| **NCCL Collectives (AllReduce / AllGather / ReduceScatter / All-to-All)** | 集合通信原语 | 分布式训练的核心通信动作，决定多卡协同的带宽模型 | 「把 `AllReduce` 拆成 `ReduceScatter + AllGather` 配合 ZeRO/SP 降低冗余流量」 |
| **NVLink / NVSwitch / InfiniBand / RoCE (RDMA)** | 高速互联拓扑 | 机内极高速 GPU 互联与机间低延迟远程直接内存访问网络 | 「按物理拓扑做 Topology-Aware Mapping：TP/EP 走 NVLink，PP/DP 走 IB/RoCE」 |
| **Bubble Ratio** | 流水线空泡率 | 流水线并行中 GPU 干等上下游的空闲时间占比 | 「增大 Micro-Batch 数量或切双向调度，把 PP Bubble Ratio 压到 5% 以下」 |

---

## 三、数据管线、稳定性与大规模容错 (Data, Stability & Fault Tolerance)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Sequence Packing** | 序列打包 | 把多条短样本首尾拼满整个上下文窗口（配块对角掩码），消灭 Padding 算力浪费 | 「用 FlashAttention `varlen` + Sequence Packing，消除 40% 的 Padding 空算」 |
| **Async Checkpointing / Flash-Checkpoint** | 异步快照存储 | 训练把状态秒级拷进主机内存后立刻继续跑，后台异步刷盘/传对象存储，不卡 GPU | 「千卡集群每小时存盘一次，必须上 Async Checkpointing，把停机刷盘时间压到秒级」 |
| **Straggler** | 慢节点 / 拖后腿卡 | 集群里一张过热降频或网卡丢包的卡，就能把几千张好卡全部拖慢同步等待 | 「加每步各 Rank 耗时监控，自动揪出并隔离降频的 Straggler 节点」 |
| **Elastic Training & Auto-Recovery** | 弹性训练与故障自愈 | 某台机器 GPU 硬件挂掉后自动剔除、补机、从最近 Checkpoint 无缝续训 | 「接入节点健康探针和自动重启编排，保证半夜掉卡不用人工起床救火」 |
| **Silent Data Corruption (SDC)** | 静默数据损坏 | 硬件偶发比特翻转不报错但悄悄算错数，长期积累毒化模型权重 | 「定期在空闲节点跑确定性矩阵乘自检，筛查存在 SDC 的问题 GPU」 |
| **Deterministic Replay** | 确定性重放 | 精确记录数据读取偏移与随机种子，确保中断续训和复现 Loss Spike 严丝合缝 | 「给 Stateful DataLoader 做好断点持久化，支持任意 Step 的 Deterministic Replay」 |
| **Data Loader Starvation** | 数据加载饥饿 | GPU 算太快，CPU 解压/读盘喂数据跟不上导致 GPU 周期性空等 | 「检查 GPU 空泡是不是 Data Loader Starvation，上多进程预取 + 内存映射格式（mmap/Parquet）」 |
| **Xid Errors & NVLink Flap** | GPU 硬件故障码与链路抖动 | NVIDIA 驱动报出的硬件异常代码，区分可软重置错误与必须报修的物理坏卡 | 「训练脚本捕获 NCCL Timeout 时自动采集 `dmesg` Xid 错误并隔离异常节点」 |

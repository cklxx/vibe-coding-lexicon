# 09 · 大模型训练与分布式系统 (Distributed LLM Training)

> 基础词让你把多卡训练跑通；高阶词直接对齐万卡集群的零空泡双向流水线、低延迟 MoE All-to-All、跨数据中心低通信优化器与防静默比特翻转工程。
>
> - **🟢 基础组**：3D/5D 分布式并行、显存优化、MFU 与集群容错基础
> - **🔥 高阶提升组**：零空泡流水线、硬件级集合通信、随机舍入、低通信跨城训练与隐藏数值陷阱

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **DDP / ZeRO-1,2,3 / FSDP** | 数据并行与分片数据并行 | 按阶段把优化器状态、梯度、权重切分到多卡消除冗余显存 | 「用 FSDP2 + Hybrid Sharding：机内切参数、机间做 DP」 |
| **TP / SP / PP / CP / EP (5D Parallelism)** | 张量 / 序列 / 流水 / 上下文 / 专家并行 | 分别沿矩阵维、序列激活维、层维、超长上下文维、MoE 专家维切分集群 | 「按拓扑映射：TP/SP/EP 锁在 NVLink 域内，PP/DP 走跨机 IB/RoCE」 |
| **MFU (Model FLOPs Utilization)** | 模型算力利用率 | 有效计算吞吐占硬件理论峰值比例——衡量训练效率的终极真相 | 「永远算真实 MFU，别被 `nvidia-smi` 的 GPU Util 100% 假象忽悠」 |
| **Selective Activation Checkpointing** | 选择性激活重计算 | 只重算显存最肥、算力占比最低的 Attention/激活层，省显存几乎不掉速 | 「用 Selective Recompute 替代全层重计算，兼顾显存与 MFU」 |
| **Mixed Precision (BF16 / FP8) & Master Weights** | 混合精度与 FP32 主权重 | 前反向高速低精度，优化器保留 FP32 主权重防止微小梯度更新消失 | 「确认 BF16/FP8 训练下 Master Weights 与 Adam 一二阶矩维持 FP32」 |
| **Compute-Communication Overlap & NCCL** | 计算通信掩盖与集合通信 | 把 `AllReduce / AllGather / ReduceScatter / All-to-All` 藏在 GEMM 后面并行 | 「看 Profiler Trace，把裸露在外的 NCCL 通信通过 Prefetch 和 Overlap 藏掉」 |
| **Sequence Packing & Dropless MoE** | 序列打包与无丢弃 MoE | 拼满上下文消灭 Padding 空算；Grouped GEMM 全算热点专家不丢 Token | 「开 `varlen` FlashAttention + Sequence Packing，MoE 用 Dropless Grouped GEMM」 |
| **Async Checkpointing & Deterministic Replay** | 异步快照与确定性重放 | 秒级拷进主机内存不卡 GPU + Stateful DataLoader 支持任意步精确复现 | 「千卡训练必上 Async Checkpointing 和 Stateful DataLoader」 |
| **Straggler / Elastic Training / Xid Errors** | 慢节点、弹性自愈与硬件故障码 | 监控单卡拖后腿、自动踢坏卡续训、自动采集 `dmesg` Xid 判别物理坏卡 | 「加每步 Rank 耗时监控揪 Straggler，NCCL 超时自动查 Xid 隔离问题机」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **DualPipe & Zero-Bubble Pipeline (ZB-H1 / ZB-V)** | 双向流水线与零空泡调度 | 把反向传播拆成**对输入的梯度（B）**和**对权重的梯度（W）**两部分，把不依赖下游的 `W` 精准塞进原本干等的流水线空泡里，直接把 PP Bubble 压到近乎 **0%** | 「跨机大模型训练用 DualPipe 或 Zero-Bubble (B/W Split) 流水线，彻底消灭 PP 空泡并双向掩盖 EP All-to-All」 |
| **DeepEP (Low-Latency & High-Throughput MoE All-to-All)** | 极致 MoE 专家通信内核 | 绕过笨重的通用集合通信开销，直接基于 NVLink/IBGDA（GPU 直接发起 RDMA 网卡操作）把 Token 分发与聚合做到硬件线速，且零 SM 争抢 | 「大 MoE 训练/推理的 All-to-All 通信优化参考 DeepEP 思路：机内 NVLink + 机间 IBGDA 异步直发」 |
| **USP (Unified Sequence Parallelism: Ulysses + Ring)** | 混合上下文并行 | Ring Attention 吃通信延时但无头数限制；DeepSpeed Ulysses 通信量极小但受限于 Attention Head 数——把两者按 2D 网格拼起来通吃百万级上下文 | 「512K–1M 超长上下文训练采用 Ulysses × Ring 混合 USP 策略，机内跑 Ulysses、机间跑 Ring」 |
| **Stochastic Rounding** | 随机舍入 | 把低精度训练（BF16/FP8 无 FP32 Master Weights）救活的数学魔法：按小数部分概率向上/向下随机取整，保证**期望无偏**，微小梯度累加不再永远被截断归零 | 「极低显存无 Master Weights 的 BF16/FP8 参数更新必须引入 Stochastic Rounding，否则后期收敛停滞」 |
| **FP8 Delayed Scaling vs Online Per-Tile Scaling** | 延迟缩放 vs 在线分块实时缩放 | 旧式 Delayed Scaling 拿上一步历史最大值猜这一步容易溢出；现代在线 Block/Tile Scaling（1×128 / 128×128）实时求极值，稳如 BF16 | 「FP8 训练抛弃脆弱的 Delayed Scaling，切到 Fine-Grained Online Per-Tile Scaling」 |
| **Token-Level vs Sample-Level Loss Normalization** | Token 级 vs 样本级损失归一化陷阱 | **无数团队踩过的隐蔽巨坑**：开 Gradient Accumulation 或 Sequence Packing 时，把每个 Micro-Batch 平均 Loss 再平均会导致短样本权重暴涨、长样本被严重稀释 | 「严格审计打包与梯度累积代码：按 Global Batch 内**真实有效 Token 总数**统一归一，杜绝 Sample-Level Loss 偏差」 |
| **DiLoCo / MuLoCo (Low-Communication Cross-DC Training)** | 跨数据中心低通信分布式训练 | 突破单机房电力与 InfiniBand 墙的前沿范式：多个岛屿各自本地跑几十到几百步 Inner Optimizer，再稀疏做一次外层伪梯度同步（Outer Momentum），跨广域网也能训大模型 | 「面对跨机房低带宽算力池，采用 DiLoCo / MuLoCo 局部多步更新 + 稀疏外层同步协议」 |
| **NVLink SHARP (NVLS / In-Network Reduction)** | 交换机网内硬件归约 | 不再让 GPU 自己搬来搬去做环形归约，直接把数据发给 NVSwitch 交换芯片在**网络硬件里边传边加和**，有效带宽直接翻倍、零 SM 算力占用 | 「在 H100/B200 NVSwitch 集群开启 NCCL NVLS（In-Network Reduction），释放被 AllReduce 占用的 SM 算力」 |
| **In-Memory Peer-to-Peer Checkpoint Recovery** | 内存级对等闪电续训 | 坏了一张卡为什么全集群要从慢吞吞的对象存储重读几十 TB Checkpoint？直接从**存活兄弟节点的显存/内存里秒级拷贝权重副本**，故障恢复从 15 分钟缩到 30 秒 | 「千卡集群实现 In-Memory Peer-to-Peer Checkpoint 恢复，单机掉卡 30 秒内原地拉起续训」 |
| **Activation Offloading with Double-Buffered PCIe Overlap** | 双缓冲 PCIe 异步激活卸载 | 与其花 30% 算力做 Activation Recompute，不如在计算第 $L$ 层时用空闲 PCIe 带宽把第 $L-1$ 层激活异步卸载到超大主机内存，反向提前一帧预取回来 | 「当主机内存富余且 PCIe 空闲时，用 Double-Buffered Async Activation Offloading 替代重算，同时保显存和 MFU」 |
| **Silent Data Corruption (SDC) Canary & Checksum** | 静默数据损坏金丝雀巡检 | 万卡规模下每几天必现一次硬件静默算错数（不报错、不宕机，直接悄悄毒死千万美元训练）；需在空闲/同步间隙插确定性矩阵乘指纹巡检 | 「建立周期性确定性 GEMM Fingerprint 金丝雀自检，自动捕获并剔除存在 SDC 的暗病 GPU」 |
| **Data Mixing Laws (RegMix / DoReMi)** | 数据配比预测定律 | 告别拍脑袋配比语料：用小代理模型拟合不同领域配比与验证集 Loss 的映射函数，科学求解最优预训练数据配方 | 「用 RegMix 思路在小规模多配比实验上拟合代理回归模型，直接预测大模型最优 Data Mixture」 |
| **ZeRO++ (Quantized Weights & Hierarchical Partitioning)** | 量化通信与分层分片 ZeRO | 跨机低带宽环境下，把 AllGather 权重动态量化到 INT8/FP8 传、把 ReduceScatter 梯度量化到 INT4 传，跨机通信流量暴砍 3–4 倍 | 「在非顶级互联集群跑 FSDP/ZeRO-3 时，引入分层分片 + 量化梯度/参数集合通信降带宽瓶颈」 |
| **Loss-of-Plasticity & Weight Decay Annealing** | 可塑性丧失与权重衰减退火 | 长训或持续强化学习后期，神经元逐渐死亡、有效秩塌陷导致模型"学不动新东西"；通过监控 Effective Rank 与定期重置/动态权重衰减保持活力 | 「长周期持续训练监控各层激活死亡率与权重有效秩（Effective Rank），防 Loss of Plasticity」 |

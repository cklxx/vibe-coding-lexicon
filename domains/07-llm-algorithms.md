# 07 · 大模型算法 (LLM & AI Algorithms)

> 基础词让你能独立微调和评测模型；高阶词直接对齐前沿 Frontier Lab（DeepSeek / OpenAI / Anthropic / xAI）的最新架构、优化器、RL 与可解释性突破。
>
> - **🟢 基础组**：Transformer、预训练、SFT/RLHF/GRPO 与评测基本功
> - **🔥 高阶提升组**：超参零样本迁移、正交优化器、前沿稀疏架构、过程奖励与机制可解释性

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Self-Attention & Causal Mask** | 自注意力与因果掩码 | Token 间动态路由；生成期遮住未来位置防泄漏 | 「核对多模态拼接 Attention Mask：图像前缀双向、文本段严格 Causal Mask」 |
| **GQA / MQA / MLA** | 分组/多查询/多头潜在注意力 | 共享或低秩压缩 KV 头大幅压低长上下文显存占用 | 「对比 GQA 与 MLA 在 128K 下的 KV Cache 显存开销」 |
| **RoPE / YaRN / NTK Scaling** | 旋转位置编码与长度外推 | 注入相对位置并把上下文窗口外推到更长长度 | 「32K 外推到 128K 用 YaRN 频率缩放，避免直接插值崩坏」 |
| **MoE (Shared vs Routed Expert)** | 混合专家（共享 vs 路由） | 每 Token 只激活 Top-K 专家，大参数低算力 | 「压缩 MoE 时保 Shared Expert 高精度，重点压冷门 Routed Experts」 |
| **RMSNorm / SwiGLU / QK-Norm** | 现代 Transformer 标配组件 | 高效归一化、门控激活以及抑制深层注意力 Logits 爆炸 | 「深层模型出现 Loss Spike，给 Attention 补上 QK-Norm」 |
| **Scaling Laws & WSD Schedule** | 缩放定律与预热-平稳-退火调度 | 拟合算力最优配比 + 无需定死总步数随时分支退火 | 「先跑小模型 isoFLOPs 拟合曲线，学习率换 WSD Schedule」 |
| **MinHash Deduplication & Data Mixture** | 语料去重与数据配比 | 踢掉重复垃圾网页，在退火期提纯代码与推理数据占比 | 「预训练加文档级 MinHash LSH 去重，退火阶段拉高高质量代码配比」 |
| **SFT / DPO / PPO / GRPO / RLVR** | 后训练与可验证奖励 RL | 从冷启动微调到无 Critic 组内相对优势 + 确定性裁判（编译器/单测）强化学习 | 「代码数学任务优先用 GRPO + RLVR，用单测通过率代替黑盒打分」 |
| **Reward Hacking & Entropy Collapse** | 奖励作弊与熵坍塌 | 模型钻裁判空子拿假高分，或过早丧失探索多样性 | 「监控响应长度暴涨与策略熵，做环境隔离防 Agent 改测试骗分」 |
| **Pass@k / PPL / Contamination / LLM-as-a-Judge** | 核心评测体系 | 多次采样上限、困惑度、防评测泄漏与带细化 Rubric 的自动裁判 | 「评测同时报 `pass@1` 和 `pass@16`，LLM 裁判配明确 Rubric + 位置交换去偏」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **$\mu$P (Maximal Update Parametrization)** | 最大更新参数化 | 炼丹终极外挂：在 **100M 小模型上调好的学习率和初始化，零试错直接平移到 100B 巨模型依然最优**，省下数百万美元调参算力 | 「按 $\mu$P 规则缩放各层初始化方差和学习率，用小代理模型做完超参扫频再一键放大」 |
| **Muon Optimizer (Newton-Schulz Orthogonalization)** | Muon 正交化动量优化器 | 近年超越 AdamW 的重磅突破：用快速 Newton-Schulz 迭代对 2D 权重矩阵动量做正交化，显著提升样本效率与收敛速度 | 「2D 隐藏层权重切换 Muon 优化器（保留 Embedding/LM Head 用 AdamW），对比同等步数 Loss 曲线」 |
| **Multi-Token Prediction (MTP)** | 多 Token 联合预测 | 训练时一步同时预测未来多个 Token 显著增强表征规划力，推理时还免费白嫖现成的投机解码草稿头（DeepSeek-V3 标配） | 「在预训练目标加入 MTP 预测头，推理阶段直接复用作零额外训练的 Speculative Draft Head」 |
| **Native Sparse Attention (NSA / DSA)** | 原生硬件对齐稀疏注意力 | 不再是事后硬剪枝，而是从预训练阶段端到端学习"压缩块 + 精选块 + 滑动窗"三路硬件对齐稀疏，超长上下文又快又不掉点 | 「研究超长序列（256K+）训练推理加速时，对比 Full Attention 与硬件块对齐的 Native Sparse Attention」 |
| **Hybrid Linear Attention / Gated DeltaNet** | 混合线性注意力与门控 Delta 规则 | 用固定大小递归状态（如 Gated DeltaNet / Mamba-2）穿插少量 Full Attention 层，兼顾 $O(N)$ 超长吞吐与精确回忆（Needle-in-Haystack） | 「探索 3:1 Hybrid 架构（3 层 Gated DeltaNet + 1 层 Full Attention）平衡长文本召回与显存」 |
| **Auxiliary-Loss-Free Load Balancing** | 无辅助损失 MoE 负载均衡 | 传统辅助平衡损失会与主交叉熵打架伤模型智商；改用不回传梯度的动态偏置（Dynamic Bias）微调路由，平衡与精度双赢 | 「MoE 路由抛弃重权重 Aux Loss，改用 Auxiliary-Loss-Free 动态偏置项调节专家负载」 |
| **DAPO / Dr.GRPO (Clip-Higher & Dynamic Sampling)** | 进阶推理 RL 配方 | 精准修复原版 GRPO 的长度偏置和熵坍塌：放宽正向剪裁上限（Clip-Higher）鼓励探索低概率神来之笔 + 剔除全对/全错的零梯度样本 | 「RLVR 训练掉熵停滞时，切到 DAPO / Dr.GRPO：去长度归一化偏置、开 Clip-Higher、过滤零方差组」 |
| **Logit Soft-Capping & Z-Loss** | Logit 软截断与 Z-Loss 稳定项 | 用 `cap * tanh(logits / cap)` 和惩罚 Partition Function 偏移，彻底封死万亿级训练和 RL 阶段的数值爆炸 | 「注意力和输出层加上 Logit Soft-Capping 或 Router Z-Loss，预防长训数值发散」 |
| **Process Reward Model (PRM) vs Outcome Reward (ORM)** | 过程奖励模型 vs 结果奖励模型 | 不只看最终答案对不对，而是对推理链的**每一步中间推导打分**，配合树搜索把小模型推到超大模型智商 | 「难题推理引入 PRM 逐步打分 + Beam/MCTS 树搜索，替代单纯依赖最终答案的 ORM」 |
| **On-Policy Distillation (GKD) & Exposure Bias** | 在线策略蒸馏与暴露偏差 | 离线拿教师语料做 SFT 时，学生一到推理自己生成就会踩进从未见过的状态分布（Exposure Bias）；让学生自己采样再让教师在每步打 Logit-KL 彻底治本 | 「模型压缩/小模型对齐别只做离线 SFT，改用 On-Policy Logit-KL Distillation 消除 Exposure Bias」 |
| **Hyper-Connections / mHC (Manifold-Constrained)** | 流形约束超连接 | 把单通道残差流拓宽为多流可学习混合，并用双随机矩阵（Birkhoff 流形）约束信号能量守恒，突破经典 Residual 表达天花板同时极稳 | 「前沿架构实验评估 Manifold-Constrained Hyper-Connections 对深层梯度传播与收敛速度的增益」 |
| **Mechanistic Interpretability (SAE / Activation Steering)** | 机制可解释性（稀疏自编码器与激活引导） | 用 Sparse Autoencoder 从混乱神经元叠加（Superposition）中拆解出人类可读的单义特征（如"金门大桥""安全拒答"），甚至直接拨动激活向量改行为 | 「在残差流上训练 Sparse Autoencoder 或做 Linear Probing / Activation Steering 定位特定行为回路」 |
| **Grokking (Delayed Generalization)** | 顿悟现象（延迟泛化） | 模型早把训练集背到 100% 精度后，在权重衰减驱动下继续多训很久，突然有一天泛化精度从 0% 垂直飙到 100%（从死记硬背相变出通用电路） | 「小样本算法/推理实验别看到训练 Loss 归零就早停，观察 Weight Decay 下的 Grokking 相变曲线」 |
| **Synthetic Data Collapse (Model Autophagy)** | 合成数据递归坍塌 | 模型反复吃自己未经外部验证的吐出物会迅速丢失分布长尾变成复读机——必须注入**外部不可伪造真值（编译器/仿真器/真实世界）** | 「设计合成数据飞轮时强制引入可执行验证器（Ground-Truth Filter），杜绝 Model Collapse」 |
| **Test-Time Training (TTT)** | 测试时在线微调 | 在推理拿到难题瞬间，利用上下文做几步极速梯度更新把临时知识写进快权重，超越纯上下文学习上限 | 「面对长文档新规则或 ARC 类强泛化难题，评估 Test-Time Training 相比纯 In-Context Learning 的提升」 |

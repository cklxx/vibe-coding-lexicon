# 07 · 大模型算法 (LLM & AI Algorithms)

> 调参、做微调、搭评测、设计 Agent——懂大模型算法词汇，你和 AI 讨论架构方案时就不会停留在"调高 temperature"的表面。

---

## 一、模型架构与注意力机制 (Architecture & Attention)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Self-Attention / Causal Mask** | 自注意力与因果掩码 | Token 间动态路由信息，自回归生成中遮住未来 Token 防泄漏 | 「检查多模态拼接序列的 Attention Mask，确认前缀双向、文本段 Causal Mask」 |
| **GQA / MQA / MLA** | 分组查询 / 多查询 / 多头潜在注意力 | 共享或低秩压缩 KV 头，大幅降低长上下文 KV Cache 显存占用（DeepSeek MLA） | 「对比 GQA 与 MLA 在 128K 上下文下的 KV Cache 内存开销」 |
| **RoPE / YaRN / NTK-Aware Scaling** | 旋转位置编码与长度外推 | 通过复数旋转注入相对位置信息，以及将上下文窗口外推至更长长度的方法 | 「把 32K 模型外推到 128K 时采用 YaRN 缩放 RoPE 频率，而不是直接插值崩掉」 |
| **MoE (Mixture of Experts)** | 混合专家模型 | 每层由路由器（Router）为每个 Token 只激活 Top-K 专家，实现大参数低算力 | 「分析细粒度 MoE 的 Router 负载不均问题，检查 Auxiliary-Loss-Free 偏置平衡」 |
| **Shared Expert vs Routed Expert** | 共享专家与路由专家 | 每个 Token 必经的通用知识专家 + 按输入动态挑选的专精专家 | 「做 MoE 压缩时保留 Shared Expert 高精度，重点压冷门 Routed Experts」 |
| **RMSNorm / Pre-Norm / QK-Norm** | 均方根归一化与 QK 归一化 | 简化 LayerNorm 加速计算；QK-Norm 专门抑制深层模型注意力 Logits 爆炸 | 「训练深层 Transformer 出现 Loss Spike，给 Attention 加上 QK-Norm 稳住」 |
| **SwiGLU** | 门控线性单元激活 | 现代 LLM FFN 的标配门控激活结构，表达力强于 ReLU/GELU | 「按现代标准用 SwiGLU（hidden dim 对齐 8/3 倍并取整）搭建 FFN 模块」 |
| **Residual Stream** | 残差流 | Transformer 贯穿各层的"主干信息高速公路"，各层只是往里做读写增量 | 「从 Residual Stream 视角做激活探测（Linear Probing）定位知识所在层」 |
| **Linear Attention / SSM (Mamba / GDN)** | 线性注意力与状态空间模型 | 将注意力复杂度从 $O(N^2)$ 降到 $O(N)$、常驻固定状态大小的混合架构底座 | 「超长序列流式处理对比 Full Attention 与 Hybrid SSM/Linear Attention 的吞吐与召回」 |
| **BPE / Tokenization & Fertility** | 字节对编码与分词生育率 | 文本切分成 Token 的方式；Fertility 衡量同一句中文/代码消耗多少 Token | 「评估不同 Tokenizer 在代码和中文上的 Fertility 与压缩率」 |

---

## 二、预训练与数据工程 (Pre-Training & Data)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Scaling Laws & Chinchilla Optimal** | 缩放定律与计算最优配比 | 参数量、数据量与算力之间的幂律关系，以及推理优先下的"过训练（Over-training）"策略 | 「按固定算力预算先跑小尺寸 isoFLOPs 曲线拟合 Scaling Laws」 |
| **Data Mixture & Curriculum Learning** | 数据配比与课程学习 | 不同语料（代码、数学、网页）的权重配比与由易到难的阶段调度 | 「在 Mid-training 退火阶段提高高质量代码和长上下文数据的 Data Mixture 比例」 |
| **Deduplication (MinHash / LSH / Exact)** | 语料去重 | 剔除重复网页与模板垃圾，显著提升样本效率并防模型背诵 | 「预训练清洗管线加上文档级 MinHash LSH 模糊去重 + 段落级精确去重」 |
| **WSD Schedule (Warmup-Stable-Decay)** | 预热-平稳-退火学习率调度 | 无需提前定死总步数，随时可分支退火出高质量 checkpoint 的现代 LR 策略 | 「把 Cosine Decay 换成 WSD Schedule，方便中途接续训练和不同退火配比实验」 |
| **Perplexity (PPL)** | 困惑度 | 衡量语言模型对测试语料预测不确定性的核心指标（越低越好） | 「量化/剪枝前后在 WikiText-2 和领域代码集上同时测 PPL 漂移」 |
| **Loss Spike & Gradient Norm Clipping** | 损失尖峰与梯度裁剪 | 训练中偶发数值爆炸；通过监控 Grad Norm、跳坏批次与裁剪保证稳定 | 「记录每步 Grad Norm 与最大激活值，定位引发 Loss Spike 的异常数据样本」 |
| **Synthetic Data & Self-Play** | 合成数据与自我博弈 | 用强模型或可验证环境（代码/数学/模拟器）大规模生成高质量训练轨迹 | 「构建带单元测试过滤的 Synthetic Data 管线，只保留通过执行验证的解题轨迹」 |

---

## 三、后训练、强化学习与评测 (Post-Training, RL & Evals)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **SFT (Supervised Fine-Tuning)** | 监督微调 | 用高质量指令-回答对教会基础模型对话格式与领域风格 | 「先用少量高纯度样本做 Cold-Start SFT，再进 RL 阶段」 |
| **RLHF / DPO / PPO / GRPO** | 偏好对齐与策略优化算法 | 从人类偏好、成对偏好（DPO）到无 Critic 组内相对优势优化（GRPO） | 「数学与代码任务优先用 GRPO（免 Value Model 显存开销），按组内相对奖励更新」 |
| **RLVR (RL with Verifiable Rewards)** | 可验证奖励强化学习 | 用编译器、单测、数学求解器等确定性裁判替代黑盒打分模型做 RL | 「把任务拆成可自动校验的输出格式，上 RLVR 避开 Reward Model 偏置」 |
| **Reward Hacking** | 奖励作弊 | 模型钻空子拿高分却违背真实意图（如狂写废话、改测试文件骗过单测） | 「检查 RL 训练日志里的长度暴涨和作弊行为，加环境隔离防 Reward Hacking」 |
| **KL Penalty & Entropy Collapse** | KL 惩罚与熵坍塌 | 限制策略偏离参考模型太远；熵坍塌指模型过早失去探索多样性 | 「监控策略熵曲线，微调 KL Penalty 和 Clip Range 防止 Entropy Collapse」 |
| **Test-Time Compute / Reasoning Trace** | 测试时算力扩展 | 让模型在推理时花更多思维链/搜索步数换取难题准确率跃升 | 「对比同一任务下不同 Thinking Budget（Test-Time Compute）的准确率曲线」 |
| **Distillation (Logit-KL / On-Policy)** | 知识蒸馏（Logit 级 / 在线策略） | 让小模型对齐大教师模型的输出分布，保留能力大幅降本 | 「用 On-Policy Distillation 解决离线蒸馏的 Exposure Bias（分布偏移）」 |
| **Pass@k & Majority Voting (Self-Consistency)** | 多次采样通过率与自洽投票 | 采样 k 次至少一次对的概率，衡量模型潜在能力上限而非单次运气 | 「评测代码和数学模型同时报 `pass@1` 和 `pass@16`，区分能力缺失与采样方差」 |
| **Data Contamination & Benchmark Saturation** | 数据污染与基准饱和 | 评测题漏进训练集导致虚高分，或旧榜单大家都 99% 失去区分度 | 「自建动态私有评测集，避免被公开榜单的 Data Contamination 误导」 |
| **LLM-as-a-Judge & Rubric** | 大模型裁判与细化评分量表 | 用强模型配合明确的逐项打分标准（Rubric）自动评估开放式输出 | 「写死带锚点示例的 Rubric 和 Pairwise 交换顺序去位置偏置，搭建 LLM-as-a-Judge」 |

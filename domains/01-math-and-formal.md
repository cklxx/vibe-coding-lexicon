# 01 · 数学、统计、优化与形式化思维 (Math & Formal Methods)

> 模糊的需求会生出脆弱的代码；数学与形式化词汇能逼迫 AI 守住边界、证明正确性、远离数值崩溃。
>
> - **🟢 基础组**：日常工程防 AI 糊弄的必备底层词汇
> - **🔥 高阶提升组**：一词封神的形式化、概率与数值分析核武器（含 🥔 `@poteto` 原话收录）

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Invariant** | 不变量 | 系统在任何状态转换前后都必须永远成立的条件 | 「列出这个账本状态机的所有隐式 Invariants，并用断言锁死」 |
| **Precondition / Postcondition** | 前置 / 后置条件 | 调用前必须满足的输入契约，以及返回后保证的输出契约 | 「给核心 API 补全显式的 Precondition 校验和 Postcondition 测试」 |
| **Idempotency** | 幂等性 | 同一个操作执行 1 次和执行 100 次结果完全相同 | 「保证所有支付回调和重试任务严格满足 Idempotency」 |
| **Monotonicity** | 单调性 | 输出随输入单向递增或递减，不出现反常折返 | 「确保评分/进度条/时间戳生成器满足 Monotonicity」 |
| **Bijection / Round-Trip** | 双射 / 无损互转 | 两个结构一一对应且可无损互转 | 「保证序列化与反序列化是严格 Bijection，写 round-trip 测试」 |
| **Tail Latency (P95 / P99 / P999)** | 尾延迟 | 最慢 5%/1%/0.1% 请求的耗时上限，比平均值真实得多 | 「别只报平均延迟，把 P50/P95/P99 和最慢 10 个请求打出来」 |
| **Confidence Interval** | 置信区间 | 真实指标大概率落入的区间，区分真提升还是噪声抖动 | 「跑 5 次 benchmark 给出 95% Confidence Interval」 |
| **Simpson's Paradox** | 辛普森悖论 | 分组看都上升，汇总看反而下降的统计陷阱 | 「按渠道和机型分层拆解转化率，排除 Simpson's Paradox」 |
| **Survivorship Bias** | 幸存者偏差 | 只统计成功样本、忽略超时/流失样本导致的误判 | 「把超时失败请求纳入统计，避免 Survivorship Bias」 |
| **Heavy-Tail / Zipfian Distribution** | 重尾 / 幂律分布 | 极少数热点占据绝大部分流量或体积 | 「压测别用均匀分布，按 Zipfian Power-Law 模拟真实热点」 |
| **Numerical Stability** | 数值稳定性 | 计算过程中舍入误差不被放大到 NaN / Inf | 「检查 Softmax 和方差计算有没有 Numerical Stability 隐患」 |
| **Log-Sum-Exp Trick** | 对数和指数技巧 | 在 log 空间安全求归一化，防止指数上溢/下溢 | 「把概率连乘改成 log 空间并用 Log-Sum-Exp Trick 稳定求归一化」 |
| **Pareto Frontier** | 帕累托前沿 | 无法在不牺牲指标 A 的前提下继续提升指标 B 的最优权衡曲线 | 「把吞吐和精度画成 Pareto Frontier，而不是只给单点配置」 |
| **Dimensional Analysis** | 量纲分析 | 检查公式两边物理或业务单位是否自洽 | 「给物理和计费公式做 Dimensional Analysis，避免毫秒和秒混算」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Vacuous Truth** 🥔 `@poteto` | 空真 | 当集合为空时，"所有元素都满足 P"在逻辑上自动为真——AI 写测试最常造出的**假绿炸弹** | 「审计全部单测，揪出空数组/空集合引发的 Vacuous Truth 假通过」 |
| **Soundness vs Completeness** | 可靠性 vs 完备性 | Sound = 零误报；Complete = 零漏报。任何检测器都必须在二者之间显式站队 | 「这个静态规则优先保 Soundness（宁漏勿误），给出形式化边界」 |
| **Fixed Point & Lattice** | 不动点与格理论 | 编译器数据流分析、权限合并与 CRDT 自动收敛的底层数学引擎 | 「把配置合并规则建模成 Join-Semilattice，证明必然收敛到唯一 Fixed Point」 |
| **Bisimulation** | 互模拟等价 | 比"输出一样"强一万倍的等价性：证明重构后的状态机在每一步交互都与原系统行为等价 | 「验证重构后的异步协议和原协议满足观测等价（Weak Bisimulation）」 |
| **Goodhart's Law** | 古德哈特定律 | 当一个指标变成考核/优化目标，它就不再是好指标（AI 奖励作弊的数学根源） | 「审视这套评分指标会不会触发 Goodhart's Law，补上反向护栏指标」 |
| **Little's Law ($L = \lambda W$)** | 利特尔法则 | 系统中平均并发数 = 到达率 × 平均耗时——一行公式秒算队列容量与线程池大小 | 「用 Little's Law 按峰值 QPS 和 P99 耗时反推连接池和队列上限」 |
| **Amdahl's Law vs Gustafson's Law** | 阿姆达尔定律 vs 古斯塔夫森定律 | 揭示串行比例如何锁死加速比上限，区分固定负载加速与扩展负载加速 | 「先用 Amdahl's Law 算串行段占比，别在只占 2% 耗时的模块上白忙活」 |
| **Catastrophic Cancellation & Kahan Summation** | 灾难性抵消与卡汉补偿求和 | 两个相近大数相减瞬间吞掉有效精度；Kahan 求和用极低代价消除百万次浮点累加漂移 | 「金融与梯度累加改用 Kahan Summation / Welford 在线算法，杜绝 Catastrophic Cancellation」 |
| **Hysteresis** | 滞回 / 迟滞 | 开启和关闭采用不同阈值形成死区，根治自动扩缩容、缓存换入换出的边界高频抖动 | 「给热冷专家切换和自动扩缩容加上 Hysteresis 阈值，彻底消灭 thrashing」 |
| **Conformal Prediction** | 保形预测 | **无需任何分布假设**，就能给任意黑盒模型（含 LLM）套上严格数学覆盖率保证的预测区间 | 「给预测接口包一层 Split Conformal Prediction，给出严格 95% 覆盖率置信集」 |
| **Lipschitz Continuity** | 利普希茨连续性 | 严格限制函数对输入扰动的最大放大倍数——对抗鲁棒性、扩散模型与控制稳定的核心约束 | 「检查自定义网络层和定价曲线的 Lipschitz 常数，防止微小输入扰动引发输出爆炸」 |
| **Jensen's Inequality** | 琴生不等式 | 解释为什么"平均值的函数 ≠ 函数的平均值"（ELBO、变分推断、期望风险的底层推手） | 「别把各分片延迟中位数直接求平均，注意非线性聚合中的 Jensen 偏差」 |
| **Condition Number & Preconditioning** | 条件数与预处理 | 病态矩阵会让数值解彻底发散；加一层 Preconditioner 可让收敛速度暴涨 100 倍 | 「求解线性系统前先查 Condition Number，病态时改用 SVD 或 Jacobi/ILU Preconditioning」 |
| **Optimal Transport / Wasserstein (Sinkhorn)** | 最优传输 / 推土机距离 | 比 KL 散度优雅得多的分布距离（即使两个分布毫无重叠依然可微） | 「评估两个离散分布偏移时用 Sinkhorn Optimal Transport 替代发散的 KL」 |
| **Formal Verification (TLA+ / Lean / Z3 SMT)** | 形式化验证与 SMT 求解 | 把人工肉眼绝不可能穷举的并发交错与约束冲突，交给数学求解器自动找反例 | 「用 Z3 SMT 求解器验证这套 RBAC 权限规则是否存在越权反例（Counterexample）」 |
| **Bregman Divergence & Calibration** | 布雷格曼散度与概率校准 | 统一欧氏距离、KL 散度与交叉熵的几何框架，配合 Proper Scoring Rules 衡量真概率校准 | 「评估模型置信度用 Brier Score / ECE 等 Proper Scoring Rules 做 Calibration 校验」 |

# 01 · 数学与形式化思维 (Mathematics, Statistics, Optimization & Formal Methods)

> 模糊的需求会生出脆弱的代码；数学与形式化词汇能逼迫 AI 守住边界、证明正确性、远离数值崩溃。

---

## 一、逻辑与形式化方法 (Logic & Formal Methods)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Invariant** | 不变量 | 系统在任何状态转换前后都必须永远成立的条件 | 「列出这个账本状态机的所有隐式 Invariants，并用断言锁死」 |
| **Precondition / Postcondition** | 前置 / 后置条件 | 函数调用前必须满足的输入契约，以及返回后保证的输出契约 | 「给核心 API 补全显式的 Precondition 校验和 Postcondition 测试」 |
| **Idempotency** | 幂等性 | 同一个操作执行 1 次和执行 100 次结果完全相同 | 「保证所有支付回调和重试任务严格满足 Idempotency」 |
| **Monotonicity** | 单调性 | 输出随输入单向递增或递减，不出现反常折返 | 「确保评分/进度条/时间戳生成器满足 Monotonicity」 |
| **Bijection / Isomorphism** | 双射 / 同构 | 两个结构之间存在一一对应且可无损互转的映射 | 「保证序列化与反序列化是严格 Bijection，写 round-trip 测试」 |
| **Vacuous Truth** | 空真 | 当集合为空时，"所有元素都满足 P"在逻辑上自动为真（常见测试假绿坑） | 「检查测试里有没有空输入导致的 Vacuous Truth 假通过」 |
| **Soundness vs Completeness** | 可靠性 vs 完备性 | Sound = 不误报（判对的一定对）；Complete = 不漏报（对的一定能判出来） | 「这个静态检查优先保证 Soundness，宁可漏报不能误杀」 |
| **Fixed Point** | 不动点 | 经过某个变换后输出等于输入本身的状态（$f(x)=x$） | 「让格式化器/编译器优化循环收敛到 Fixed Point 再退出」 |
| **Counterexample** | 反例 | 推翻一个假设或实现只需一个反例 | 「不要只写正常用例，给我构造能击穿这段逻辑的 Counterexample」 |
| **Formal Verification (TLA+ / Lean)** | 形式化验证 | 用数学模型穷举或证明并发/算法没有违背性质 | 「用 TLA+ 对这个分布式锁协议建模，验证无死锁和互斥性」 |
| **Equivalence Class** | 等价类 | 行为完全一致的输入分组，用于压缩测试空间 | 「按 Equivalence Class 划分边界输入，不要堆砌重复单测」 |
| **Total Order vs Partial Order** | 全序 vs 偏序 | 任意两元素都能比大小 vs 仅部分元素可比较（如 DAG / 向量时钟） | 「事件日志不能假设 Total Order，按 Partial Order（因果序）设计」 |

---

## 二、概率、统计与评测 (Probability, Statistics & Evaluation)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Tail Latency (P95 / P99 / P999)** | 尾延迟 | 95%/99%/99.9% 请求的延迟上限，比平均值真实得多 | 「别只报平均延迟，把 P50/P95/P99 和最慢 10 个请求打出来」 |
| **Confidence Interval** | 置信区间 | 估计值大概率落入的范围，用来判断提升是不是噪声 | 「跑 5 次 benchmark 给出 95% Confidence Interval，证明不是抖动」 |
| **Statistical Significance / p-value** | 统计显著性 | 观测到的差异并非纯随机偶然的概率指标 | 「对 A/B 实验结果做显著性检验，不要看 0.3% 就宣布胜利」 |
| **Simpson's Paradox** | 辛普森悖论 | 分组看都上升，汇总看反而下降（或相反）的统计陷阱 | 「按渠道/机型分层拆解转化率，排除 Simpson's Paradox」 |
| **Survivorship Bias** | 幸存者偏差 | 只分析留存样本而忽略流失/失败样本导致的误判 | 「把超时失败的请求也纳入统计，避免 Survivorship Bias」 |
| **Heavy-Tail / Power-Law Distribution** | 重尾 / 幂律分布 | 极少数热点占据绝大部分流量或体积 | 「压测数据不要用均匀分布，按 Power-Law（Zipf）模拟热点」 |
| **Bayes' Theorem / Prior & Posterior** | 贝叶斯定理 / 先验后验 | 结合先验概率与新观测证据动态更新判断 | 「小样本评分排序别直接算均值，用 Bayesian Average 平滑」 |
| **KL Divergence / Cross-Entropy** | KL 散度 / 交叉熵 | 衡量两个概率分布差异的核心指标 | 「对比量化前后输出分布的 KL Divergence，而不仅仅看 Top-1」 |
| **Entropy** | 信息熵 | 衡量不确定性或信息混乱度 | 「检测密码/Token 随机性时计算 Shannon Entropy」 |
| **Calibration** | 校准度 | 模型说"有 80% 把握"时，实际上是否真的对 80% | 「检查分类器的置信度 Calibration，画一张 Reliability Diagram」 |
| **Monte Carlo Simulation** | 蒙特卡洛模拟 | 通过大量随机采样估算复杂系统的分布或期望 | 「用 Monte Carlo 模拟 10 万次抽卡/交易路径验证期望与方差」 |
| **Variance vs Bias** | 方差 vs 偏差 | 模型/估计是"不稳定乱抖"还是"系统性跑偏" | 「分析误差主要来自高 Variance 还是高 Bias，再决定调参方向」 |

---

## 三、优化与数值计算 (Optimization & Numerical Computing)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Numerical Stability** | 数值稳定性 | 计算过程中舍入误差不被放大到 NaN / Inf 的性质 | 「检查 Softmax 和方差计算有没有 Numerical Stability 隐患」 |
| **Log-Sum-Exp Trick** | 对数和指数技巧 | 在 log 空间防上溢/下溢的标准数值写法 | 「把概率连乘改成 log 空间并用 Log-Sum-Exp Trick 稳定求归一化」 |
| **Catastrophic Cancellation** | 灾难性抵消 | 两个相近的大浮点数相减导致有效精度瞬间丢失 | 「用 Welford 在线算法算方差，避免公式 $\mathbb{E}[X^2]-\mathbb{E}[X]^2$ 的 Catastrophic Cancellation」 |
| **ULP (Unit in the Last Place)** | 末位精度单位 | 浮点数相邻可表示值之间的最小间隔 | 「浮点数对比不要用 `==`，按绝对误差 + 相对容差 / ULP 断言」 |
| **Convexity / Local vs Global Optimum** | 凸性 / 局部与全局最优 | 是否保证梯度下降不会卡死在局部坑里 | 「这个目标函数是非凸的，加多起点初始化避免陷入 Local Optimum」 |
| **Pareto Frontier** | 帕累托前沿 | 无法在不牺牲指标 A 的前提下继续提升指标 B 的最优权衡曲线 | 「把吞吐和精度画成 Pareto Frontier，而不是只给一个单点配置」 |
| **Hysteresis** | 滞回 / 迟滞 | 触发开启和关闭采用不同阈值，防止边界高频抖动 | 「自动扩缩容和热冷缓存切换加上 Hysteresis，避免 thrashing」 |
| **Condition Number / Ill-Conditioned** | 条件数 / 病态问题 | 输入微小扰动引发输出剧烈爆炸的敏感度指标 | 「矩阵求逆前先检查 Condition Number，必要时改用 SVD 或加正则项」 |
| **Linear / Integer Programming (LP/ILP)** | 线性 / 整数规划 | 在线性约束下求全局最优分配的数学建模工具 | 「排班和资源调度别硬写启发式 if-else，建模成 ILP 交给求解器」 |
| **Gradient / Jacobian / Hessian** | 梯度 / 雅可比 / 黑塞矩阵 | 一阶变化率、向量函数导数矩阵、二阶曲率矩阵 | 「用数值有限差分核对自定义反向传播的 Jacobian 是否正确」 |
| **Spectral Norm / Eigenvalue** | 谱范数 / 特征值 | 衡量线性变换最大缩放倍率与系统稳定性 | 「检查递推矩阵的最大特征值，确认长期迭代不会发散」 |
| **Dimensional Analysis** | 量纲分析 | 检查公式两边物理/业务单位是否自洽 | 「给物理和计费公式做 Dimensional Analysis，避免毫秒和秒混算」 |

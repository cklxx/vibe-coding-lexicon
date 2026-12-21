# 03a · 通用软件工程、架构与后端 (General SWE, Architecture & Backend)

> 基础词让你写出「结构清晰能上线的工程」；高阶词直接解锁 FoundationDB、TigerBeetle、Rust 编译器和顶级分布式系统团队的降维打击手段。
>
> - **🟢 基础组**：现代后端与工程架构标配
> - **🔥 高阶提升组**：形式化类型设计、确定性仿真测试与并发底层大师词（含 🥔 `@poteto` 原话收录）

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Separation of Concerns (SoC)** | 关注点分离 | 业务逻辑、IO、展示、配置各司其职，不搅成一锅粥 | 「把业务逻辑从 HTTP Handler 里拆出来，做好 Separation of Concerns」 |
| **Finite State Machine (FSM)** | 有限状态机 | 显式定义所有合法状态与状态转移，消灭互相打架的布尔标志位 | 「把这 6 个 `isLoading/isError/isPaid` 布尔值重构成一个显式 FSM」 |
| **Dependency Injection (DI)** | 依赖注入 | 把时钟、DB、HTTP Client 作为参数传入，让测试 100% 可控 | 「把 `Date.now()` 和存储客户端通过 DI 传入，消除测试随机性」 |
| **Hexagonal / Ports & Adapters** | 六边形架构 | 核心领域逻辑不绑死具体框架和数据库，通过适配器对接外部 | 「按 Ports & Adapters 解耦存储层，方便在 SQLite 和 Postgres 间切换」 |
| **Event-Driven / CQRS / Outbox** | 事件驱动 / 读写分离 / 发件箱 | 异步解耦、读写路径分离以及保证写库和发消息不丢不重 | 「用 Transactional Outbox Pattern 保证写库和发 MQ 强一致」 |
| **Backpressure** | 背压 | 下游处理不过来时向上游传递减速信号，防止内存队列打爆 | 「流式消费管道加上 Backpressure 和有界队列」 |
| **Circuit Breaker & Bulkhead** | 熔断器与舱壁隔离 | 下游故障时快速失败 + 隔离线程池防止慢接口拖死全站 | 「给第三方支付加 Circuit Breaker，给导出任务独立连接池做 Bulkhead」 |
| **Graceful Degradation** 🥔 `@poteto` | 优雅降级 | 非核心依赖挂掉时自动切换简化能力，而不是整页白屏崩盘 | 「推荐服务超时时触发 Graceful Degradation，回退到静态热门列表」 |
| **Idempotency Key & Singleflight** | 幂等键与请求合并 | 防止网络重试重复扣款 + 合并热点缓存击穿并发回源 | 「下单强制校验 Idempotency Key，热点缓存回源包一层 Singleflight」 |
| **Cursor Pagination & Rate Limiting** | 游标分页与限流 | 大表深翻页 $O(1)$ 不丢不重 + 按租户平滑限流 | 「列表别用 `OFFSET`，改成游标分页，网关加 Sliding Window 限流」 |
| **Zero-Trust / Defense in Depth** | 零信任与纵深防御 | 永不信任前端入参，多层鉴权堵死 IDOR / SSRF / XSS / SQLi | 「后端按 Defense in Depth 做对象级鉴权，屏蔽内网 IP 堵死 SSRF」 |
| **Golden / Contract / Hermetic Test** | 黄金 / 契约 / 密封测试 | 锁死基准输出、锁定接口 Schema、不依赖外网和系统时钟 | 「把 flaky test 改造成 Hermetic Test，核心输出补 Golden Test」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Liveness vs Safety** 🥔 `@poteto` | 活性 vs 安全性 | 并发与分布式证明的双支柱：Safety = 坏事绝不发生；Liveness = 好事最终一定会发生 | 「分析这个分布式锁与重试协议：分别证明 Safety（绝不双花）和 Liveness（绝不永久卡死）」 |
| **Deadlock-Free / Lock-Free / Wait-Free** 🥔 `@poteto` | 无死锁 / 无锁 / 无等待 | 并发进度保证的三重境界：无死锁 < 无锁（系统总有进展）< 无等待（每个线程有界步内必完成） | 「检查多锁路径保证 Deadlock-Free；热点计数器改成原子 Lock-Free」 |
| **Linearizability vs Strict Serializability** 🥔 `@poteto` | 线性一致性 vs 严格可串行化 | 单对象实时原子序 vs 多对象跨事务全局实时序——彻底厘清数据库一致性级别 | 「余额扣减要 Linearizability，跨账户转账要 Strict Serializability，绝不能用快照隔离糊弄」 |
| **Parse, Don't Validate** | 解析，而非校验 | 校验只返回 `bool`，后续代码还得反复判空；解析直接返回**强类型凭证对象**，下游零防御代码 | 「按 Parse, Don't Validate 重构入参层：解析出 `VerifiedEmail` / `NonEmptyList` 类型再往下传」 |
| **Typestate Pattern** | 类型状态模式 | 把状态机直接编码进编译器类型系统（如 `DraftOrder -> PaidOrder -> ShippedOrder`），未付款根本调不到发货函数 | 「用 Typestate Pattern 重构订单生命周期，让非法状态流转在编译期直接报错」 |
| **Make Illegal States Unrepresentable** | 让非法状态无法表示 | 用代数数据类型（Sum/Product Types）从根源消灭"既 loading 又 error 又 success"的畸形对象 | 「用 Discriminated Union 重写状态结构，Make Illegal States Unrepresentable」 |
| **Deterministic Simulation Testing (DST)** | 确定性仿真测试 | FoundationDB / TigerBeetle 封神大招：虚拟化时钟、网络丢包和磁盘故障，**1 秒跑完现实 10 年的分布式灾难演练且 100% 可靠种子复现** | 「把时钟、随机源和网络 I/O 全部抽象成可控仿真器，用 Deterministic Simulation Testing 压测共识与重试逻辑」 |
| **Metamorphic Testing** | 蜕变测试 | 当你根本不知道"正确答案是什么"（如搜索引擎、编译器、AI）时，验证输入变换后的**关系不变量**（如打乱输入顺序结果不变） | 「给排序和搜索排名写 Metamorphic Testing：验证等价改写和增删无关项后的单调性关系」 |
| **Differential Testing / Fuzzing** | 差分测试与模糊测试 | 用一个极简慢速参考实现（Oracle）和你的极致优化实现同时跑 10 万组随机输入，任何 1 bit 差异瞬间现形 | 「写一个 20 行暴力 Reference Oracle，配合 Fuzzing 对优化后的快速引擎做 Differential Testing」 |
| **Property-Based Testing + Shrinking** 🥔 `@poteto` | 属性测试与反例自动收缩 | 不止自动生成上千组随机输入击穿逻辑，一旦失败还能自动**把庞大失败用例收缩到最小复现核** | 「把这次修过的每一类 Bug 转成 Property-Based Testing（支持 Shrinking），跑 1,000 组随机输入」 |
| **Structured Concurrency** | 结构化并发 | 子任务的生命周期严格受限于父作用域，退出即自动取消并回收，彻底消灭孤儿协程和任务泄漏 | 「把散落的 `go func()` / detached Promise 改造成 Structured Concurrency（TaskGroup / Nursery）」 |
| **Mechanical Sympathy** | 机械同理心 | 写软件时顺应 CPU 缓存行、分支预测、预取器和内存布局的物理天性，代码直接快 5–20 倍 | 「用 Mechanical Sympathy 审视热点路径：紧凑内存布局、减少虚函数跳转和堆分配」 |
| **False Sharing (Cache Line Ping-Pong)** | 伪共享 | 两个线程改的明明是不同变量，却凑巧落在同一条 64B CPU Cache Line 上，引发核间疯狂缓存失效暴跌 10 倍性能 | 「给多线程共享计数器按 64-byte Cache Line 做对齐填充（`alignas(64)`），彻底消灭 False Sharing」 |
| **Fencing Token & Hybrid Logical Clock (HLC)** | 隔离令牌与混合逻辑时钟 | 解决分布式锁 GC 停顿"僵尸写"的银弹，以及兼顾物理时间与因果偏序的分布式时钟 | 「分布式租约必带单调递增 Fencing Token，跨节点事件序改用 Hybrid Logical Clock」 |
| **ABA Problem & Epoch-Based Reclamation** | ABA 问题与基于纪元的内存回收 | 无锁并发编程最隐蔽的幽灵 Bug（值从 A→B→A 骗过 CAS）及现代无锁结构安全释放内存的标准解法 | 「审查无锁栈/队列是否存在 ABA Problem，用 Tagged Pointer 或 Epoch-Based Reclamation 防护」 |
| **Hyrum's Law & Postel's Law** | 海勒姆定律与鲁棒性原则 | 只要用户够多，API 的任何可观测行为（哪怕是 Bug 和返回顺序）都会被依赖；对内严格对外宽容 | 「设计公开 SDK 时牢记 Hyrum's Law：显式声明未保证顺序/不稳定字段，别无意暴露内部实现细节」 |
| **Capability-Based Security (OCap)** | 基于能力的安全模型 | 不靠全局身份表（ACL）查"你是谁"，而是只把带权限的最小不可伪造令牌传给需要它的模块，根治 Confused Deputy 攻击 | 「按 Capability-Based Security 隔离插件和 Agent 工具权限：显式传递受限句柄，禁止环境全局提权」 |
| **Strangler Fig & Expand-Contract Migration** | 绞杀者模式与扩展-收缩迁移 | 大型数据库零停机改表/删列不翻车的唯一工业正道：先双写扩展、再切读、最后收缩删旧列 | 「数据库拆字段严格按 Expand-Contract Migration 分三阶段发版，做到 100% 向前向后兼容」 |

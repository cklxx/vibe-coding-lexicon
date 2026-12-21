# 03a · 通用软件工程、架构与后端 (General SWE, Architecture & Backend)

> 决定一个代码库是「能跑三天的 Demo」还是「能迭代三年的工程」，核心就在这组词汇里。

---

## 一、架构与代码设计 (Architecture & Design)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Separation of Concerns (SoC)** | 关注点分离 | 业务逻辑、IO、展示、配置各司其职，不搅成一锅粥 | 「把业务逻辑从 HTTP Handler 里拆出来，做好 Separation of Concerns」 |
| **Finite State Machine (FSM)** | 有限状态机 | 显式定义所有合法状态与状态转移，消除一堆布尔标志位 | 「把这 6 个互相打架的 `isLoading/isError/isPaid` 布尔值重构成一个 FSM」 |
| **Make Illegal States Unrepresentable** | 让非法状态无法表示 | 用类型系统（如 Tagged Union / Enum）在编译期消灭无效组合 | 「用 discriminated union 重构返回类型，Make Illegal States Unrepresentable」 |
| **Dependency Injection (DI)** | 依赖注入 | 把外部依赖（DB、时钟、网络）作为参数传入，方便替换与测试 | 「把 `Date.now()` 和 HTTP Client 通过 Dependency Injection 传入，让单测完全确定性」 |
| **Hexagonal / Ports & Adapters** | 六边形架构 | 核心领域逻辑不依赖具体数据库或框架，通过接口适配器对接外部 | 「按 Ports & Adapters 解耦存储层，方便在 SQLite 和 Postgres 间切换」 |
| **Event-Driven / Pub-Sub** | 事件驱动 / 发布订阅 | 通过事件解耦上下游，而不是层层同步硬调用 | 「订单完成后改为 Event-Driven 异步触发发邮件和积分计算」 |
| **CQRS** | 命令查询职责分离 | 写路径（强一致、校验）和读路径（高并发、宽表/缓存）分离设计 | 「报表查询太慢，引入 CQRS 把读模型单独物化」 |
| **Backpressure** | 背压 | 当下游处理不过来时，向上游传递减速信号防止内存打爆 | 「流式消费管道加上 Backpressure 和有界队列，别无限制攒在内存里」 |
| **Circuit Breaker** | 熔断器 | 下游持续故障时快速失败，避免雪崩拖垮整个系统 | 「调用第三方支付接口加上 Circuit Breaker + 指数退避重试」 |
| **Bulkhead** | 舱壁隔离 | 为不同业务/租户隔离线程池或连接池，防止一个慢接口拖死全站 | 「给导出任务单独配连接池做 Bulkhead，别影响核心下单接口」 |
| **Graceful Degradation** | 优雅降级 | 核心依赖挂掉时自动切换简化能力，而不是整页白屏报错 | 「推荐服务超时时触发 Graceful Degradation，回退到静态热门列表」 |
| **Strangler Fig Pattern** | 绞杀者模式 | 逐步用新模块替换老系统，而非高风险一次性重写 | 「用 Strangler Fig 模式按路由灰度迁移老接口」 |

---

## 二、并发与分布式系统 (Concurrency & Distributed Systems)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Linearizability** | 线性一致性 | 分布式系统对外表现得像单机原子操作，读永远能看到最新完成的写 | 「余额扣减和库存锁必须满足 Linearizability，不能用最终一致」 |
| **Eventual Consistency** | 最终一致性 | 允许短暂读到旧数据，但无新写入后最终各副本一致 | 「点赞数和粉丝数走 Eventual Consistency，优先保证吞吐」 |
| **Liveness vs Safety** | 活性 vs 安全性 | Safety = 坏事绝不发生；Liveness = 好事最终一定会发生 | 「检查这个重试与锁逻辑，确保同时满足 Safety（不超卖）和 Liveness（不永久卡死）」 |
| **Deadlock / Livelock / Starvation** | 死锁 / 活锁 / 饥饿 | 互相等待不动 / 不断让步却零进展 / 某任务永远抢不到资源 | 「统一加锁顺序消除 Deadlock，给低优先级任务加老化机制防 Starvation」 |
| **Race Condition / TOCTOU** | 竞态条件 / 检查与使用时间差 | 先查余额再扣款中间被并发插入导致错误 | 「把先查后改的 TOCTOU 改成单条原子 SQL `UPDATE ... WHERE stock >= ?`」 |
| **CAS (Compare-and-Swap) / Optimistic Locking** | 乐观锁 | 写入时校验版本号未变，冲突则重试，减少锁竞争 | 「用版本号实现 Optimistic Locking，避免长事务行锁」 |
| **Idempotency Key** | 幂等键 | 客户端生成唯一请求 ID，服务端据此防止网络重试导致重复扣款 | 「所有创建订单和扣费接口强制要求客户端传 Idempotency Key」 |
| **Fencing Token** | 隔离令牌 | 单调递增的租约编号，防止 GC 停顿后的过期锁持有者覆盖新数据 | 「分布式锁加上 Fencing Token，存储层拒绝旧 token 的写入」 |
| **Split-Brain** | 脑裂 | 网络分区导致集群出现两个自以为是主节点的节点 | 「主从切换用 Quorum（多数派）机制防止 Split-Brain」 |
| **Outbox Pattern / Saga** | 发件箱模式 / Saga | 跨服务保证最终一致的可靠消息投递与补偿事务模式 | 「用 Transactional Outbox Pattern 保证写库和发 MQ 不会丢消息」 |
| **Singleflight** | 请求合并 | 同一 key 的并发缓存未命中合并为一次回源请求，防缓存击穿 | 「热门 key 缓存失效时加 Singleflight，防止瞬时打挂数据库」 |

---

## 三、API、安全与测试工程 (API, Security & Testing)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Cursor Pagination vs Offset Pagination** | 游标分页 vs 偏移分页 | 大表深翻页用游标保持 O(1) 性能且不丢不重数据 | 「列表接口别用 `OFFSET`，改成基于 `(created_at, id)` 的 Cursor Pagination」 |
| **Rate Limiting (Token Bucket / Sliding Window)** | 限流（令牌桶 / 滑动窗口） | 按用户/IP 平滑控制请求速率，允许合理突发 | 「网关层用 Redis + Sliding Window 实现按租户限流，返回标准 `Retry-After`」 |
| **Zero-Trust / Least Privilege** | 零信任 / 最小权限原则 | 默认不信任任何内外部请求，每个实体只给完成任务所需的最小权限 | 「按 Least Privilege 重构服务账号权限，不要给通配符 `*`」 |
| **Defense in Depth** | 纵深防御 | 多层安全防护（鉴权 + 参数校验 + 最小权限 + 审计），单层击穿不致全溃 | 「别只在前端隐藏按钮，后端按 Defense in Depth 做对象级鉴权（IDOR 防护）」 |
| **CSRF / XSS / SSRF / SQLi** | 常见 Web 安全漏洞 | 跨站请求伪造 / 跨站脚本 / 服务端请求伪造 / SQL 注入 | 「对用户输入的 URL 做内网 IP 过滤，堵死 SSRF 漏洞」 |
| **Property-Based Testing** | 基于属性的测试 | 自动生成上千组随机边界输入验证系统不变量（如 Hypothesis / fast-check） | 「把这次修过的 Bug 转成 Property-Based Testing，跑 1000 组随机输入」 |
| **Fuzzing** | 模糊测试 | 持续喂入畸形/随机字节流挖掘解析器崩溃和边界异常 | 「给自定义协议解析器写一个 Fuzz Target，测崩溃和内存越界」 |
| **Contract Testing** | 契约测试 | 锁定前后端或微服务间的接口 Schema 契约，防静默破坏 | 「用 OpenAPI / Zod Schema 做前后联调的 Contract Testing」 |
| **Golden Test / Snapshot Test** | 黄金测试 / 快照测试 | 将输出与已人工验证的基准文件比对，精准捕捉回归变化 | 「给编译器/格式化器输出补一套 Golden Test」 |
| **Deterministic / Hermetic Test** | 确定性 / 密封测试 | 不依赖外部网络、系统时间、随机种子，任何机器跑结果 100% 一致 | 「把所有 flaky test 改造成 Hermetic Test，mock 掉时钟和网络」 |

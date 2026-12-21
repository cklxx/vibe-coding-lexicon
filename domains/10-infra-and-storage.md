# 10 · Infra 与存储 (Infrastructure, Storage, Networking & SRE)

> 应用层决定功能有没有，Infra 和存储决定系统在 100 倍流量、百 TB 数据和机房断电时还能不能活下来。

---

## 一、存储引擎与单机 IO 底层 (Storage Engines & Local I/O)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **LSM-Tree vs B+Tree** | 日志结构合并树 vs B+树 | LSM-Tree 把随机写变顺序追加（写吞吐极高，读需查多层）；B+Tree 原地更新（读极稳、范围查快） | 「高并发时序/日志写入选 LSM-Tree（RocksDB），高频点查与强事务选 B+Tree（InnoDB/PG）」 |
| **Write / Read / Space Amplification** | 写放大 / 读放大 / 空间放大 | 存储引擎的「不可能三角」（RUM 猜想），写入 1KB 实际落盘可能 10KB | 「评估不同 Compaction 策略下的 Write Amplification，避免把 SSD 写穿寿命」 |
| **WAL (Write-Ahead Log)** | 预写日志 | 数据改内存前先顺序追加日志落盘，崩机重启靠重放日志保零丢失 | 「所有持久化修改必须先写 WAL 并 `fsync`，再更新内存结构」 |
| **Compaction (Leveled vs Tiered)** | 压缩合并 | LSM-Tree 后台归并重叠 SSTable、清理过期/删除键的核心机制 | 「限制后台 Compaction 的 IO 带宽上限，防止引发前台读写尾延迟飙升」 |
| **Page Cache vs Direct I/O (`O_DIRECT`)** | 页缓存 vs 直连 IO | 走 OS 内存缓冲省事但可能双缓存；数据库/AI 读权重常绕过 OS 自行精细管理缓存 | 「加载超大模型权重或自研存储引擎用 `O_DIRECT` 避开 OS Page Cache 污染和内存抖动」 |
| **`io_uring` / Async I/O** | 异步无锁 IO 环 | Linux 现代高性能异步 IO 接口，大幅减少系统调用上下文切换 | 「高并发 NVMe 随机小块读取把阻塞 `pread` 换成 `io_uring` 批量提交」 |
| **Fsync & Durability / Crash Consistency** | 刷盘与崩溃一致性 | `write()` 只写进 OS 缓存，真正断电不丢必须 `fsync()` 数据文件 + 父目录 | 「写原子更新文件遵循：写临时文件 → `fsync` → `rename` → `fsync` 父目录」 |
| **NVMe / NVMe-oF / ZNS SSD** | 高速闪存与分区命名空间 | 现代低延迟 PCIe 闪存、网络直连 NVMe 以及按顺序分区写消除 SSD 内部 GC 的 ZNS | 「压测存储极限时注意对齐 4K/64K 块大小、拉满 Queue Depth 吃满 NVMe 并发」 |
| **Checksum & Bit Rot / Scrubbing** | 校验和、位衰减与定期巡检 | 磁盘静默坏块会无声篡改数据；每次读写核对 CRC32/XXHash 并定期后台扫描修复 | 「存储格式每个数据块带 End-to-End Checksum，读取必校验防静默损坏」 |
| **Zero-Copy (`mmap` / `sendfile` / `splice`)** | 零拷贝 | 消除内核态与用户态之间的冗余内存拷贝，把 CPU 省下来 | 「大文件传输和权重加载用 Zero-Copy / `sendfile`，别把数据在用户态来回倒腾」 |

---

## 二、分布式存储与 AI 存储栈 (Distributed Storage & AI Storage)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **POSIX FS vs Object Storage (S3)** | 文件系统 vs 对象存储 | POSIX 支持随机写、目录树与强锁语义（贵、难无限扩）；S3 不可变对象扁平扩展（极便宜、高吞吐） | 「海量数据集与 Checkpoint 存 S3 Object Storage，热工作区放 POSIX/本地 NVMe」 |
| **Erasure Coding (EC) vs Replication** | 纠删码 vs 多副本 | 3 副本存储开销 3x 但修复快；EC（如 8+3）仅 1.375x 开销大幅省钱但重建耗算力网络 | 「热数据 3 副本保低延迟，温冷归档与大 Checkpoint 自动转 Erasure Coding 省 50% 成本」 |
| **Metadata Server (MDS) Bottleneck** | 元数据服务器瓶颈 | 千万级小文件（`stat`/`open`/`ls`）把分布式文件系统元数据节点直接打挂 | 「避免把百万张图片直接散存进分布式 FS，打包成 WebDataset / Tar / Parquet 解决 Small File Problem」 |
| **Hot-Cold Tiering (HBM → DRAM → NVMe → S3)** | 多级冷热分层存储 | 按访问热度在昂贵高速介质与廉价大容量介质间自动升降级迁移 | 「设计推理权重/KV 存储的 Hot-Cold Tiering，热点驻留内存，冷块异步预取」 |
| **GPUDirect Storage (GDS) & RDMA** | GPU 直连存储与远程直接内存访问 | 数据直接从 NVMe/网卡 DMA 进 GPU 显存，完全绕过 CPU 和主机内存搬运 | 「超大规模 Checkpoint 读写和 KV 传输链路优先打通 RDMA / GPUDirect Storage」 |
| **Sharding / Partitioning & Hot Shard** | 分片与热点分片 | 把大表/大桶按 Key 拆到多台机器；设计不好会导致全部流量打爆单台机器 | 「S3 对象前缀或数据库分片键加哈希盐（Hash Prefix），打散按时间递增引发的 Hot Shard」 |
| **Copy-on-Write (CoW) & Snapshot / Clone** | 写时复制与秒级快照克隆 | 零拷贝瞬间克隆 TB 级卷或沙箱环境，只有实际修改的数据块才分配新空间 | 「Agent 沙箱环境用 OverlayFS / ZFS / Btrfs 的 Copy-on-Write 实现毫秒级克隆与回滚」 |
| **Quorum (R + W > N)** | 多数派读写协议 | 写副本数 + 读副本数 > 总副本数，保证读总能碰到最新写过的节点 | 「调整分布式 KV 的 Quorum 配置，在强一致（R+W>N）与高可用之间显式做权衡」 |
| **Prefetching & Read-Ahead** | 预取与预读 | 提前把马上要用的数据块从慢介质异步拉进快介质，隐藏高延迟 | 「顺序读或可预测访问模式打开异步 Prefetch，把存储延迟彻底藏掉」 |

---

## 三、云计算、网络与稳定性工程 (Cloud, Networking & SRE)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Gang Scheduling** | 成组调度 | 分布式训练要 64 张卡必须一次性全齐才启动，避免各占一半互相死锁浪费 | 「K8s 上跑多机训练配 Volcano / Kueue 做 Gang Scheduling」 |
| **cgroups & Namespaces** | 资源隔离与命名空间 | Linux 容器的底层基石：前者限 CPU/内存/IO 配额，后者隔离进程/网络/文件视图 | 「排查容器里读取宿主机 CPU 核数导致线程池开太大的问题，严格按 cgroups 限额计算」 |
| **L4 vs L7 Load Balancing** | 四层与七层负载均衡 | 按 TCP 连接转发（超快）vs 解析 HTTP 路径/Header 智能路由（如按 Prefix 亲和路由） | 「大模型推理网关做 L7 Prefix-Aware Load Balancing，把同前缀请求路由到同一实例提命中率」 |
| **Head-of-Line Blocking (HoL)** | 队头阻塞 | 队列最前面一个慢包/慢请求卡住后面所有原本很快的请求 | 「HTTP/2 多路复用仍受 TCP 丢包 HoL 影响，弱网切换 HTTP/3 (QUIC)；业务队列按快慢车道分池」 |
| **Tail Latency Amplification** | 尾延迟放大 | 一次请求扇出调 100 个后端，哪怕单个 P99 只有 1%，整体撞上慢请求的概率高达 63% | 「高扇出查询用 Hedged Requests（对冲请求）抑制 Tail Latency Amplification」 |
| **SLI / SLO / SLA & Error Budget** | 服务水平指标、目标与错误预算 | 量化可靠性的黄金体系；Error Budget 没花完加速发版，花超了停功能修稳 | 「别喊"保证 100% 可用"，定清楚 P99 延迟和可用率 SLO 及对应的 Error Budget」 |
| **Observability (Metrics / Logs / Traces)** | 可观测性三大支柱 | 聚合趋势（Metrics）、离散事件（Logs）、跨服务完整调用链（Distributed Traces） | 「全链路透传 `trace_id`，给每个核心阶段补齐 OpenTelemetry Span 和 Prometheus Histogram」 |
| **Canary / Blue-Green Deployment** | 金丝雀灰度与蓝绿发布 | 先切 1% 流量观察指标再逐步放量，发现异常秒级回滚 | 「高风险变更强制走 Canary 发布 + 自动指标告警回滚」 |
| **Blast Radius** | 爆炸半径 | 单点故障或一次误操作最多能波及多少用户、区域或租户 | 「按 Cell/Region 切分部署单元，把单次发版故障的 Blast Radius 锁死在 5% 以内」 |
| **Graceful Shutdown & Connection Draining** | 优雅停机与连接排空 | 收到 `SIGTERM` 后先拒新流量、等存量请求跑完并落盘再退出，实现零报错发版 | 「服务启动脚本实现 Graceful Shutdown，配合 K8s `preStop` 做好 Connection Draining」 |
| **Thundering Herd** | 惊群效应 | 缓存同时过期或服务重启瞬间，成千上万客户端同时重连把系统瞬间打挂 | 「重试退避必须加 Random Jitter（随机抖动），缓存过期时间加随机偏移防 Thundering Herd」 |

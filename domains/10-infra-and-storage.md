# 10 · Infra 与存储 (Infrastructure, Storage, Networking & SRE)

> 基础词让你把服务和存储搭稳；高阶词直接解锁 RocksDB/WiscKey、NVMe FDP、RoCEv2 拥塞控制、AWS Shuffle Sharding 单元化隔离与防亚稳态雪崩的 Principal Infra 级武库。
>
> - **🟢 基础组**：存储引擎、分布式存储、K8s 与 SRE 基本功
> - **🔥 高阶提升组**：消除写放大、用户态零拷贝驱动、AI 无损网络、亚稳态雪崩与单元化极限隔离

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **LSM-Tree vs B+Tree** | 日志结构合并树 vs B+树 | 顺序追加超高写吞吐（RocksDB）vs 原地更新极稳点查与强事务（PG/InnoDB） | 「写多时序/日志选 LSM-Tree，高频点查强事务选 B+Tree」 |
| **WAL & Fsync Crash Consistency** | 预写日志与断电一致性 | 修改前先顺序落盘 WAL；原子替换遵循写临时文件→`fsync`→`rename`→`fsync`目录 | 「所有持久化写入严格遵循 WAL + 两级 `fsync` 保证断电不丢不坏」 |
| **Compaction & Page Cache vs `O_DIRECT`** | 后台合并与直连 IO | 限速 Compaction 防尾延迟抖动；大权重/自研引擎用 `O_DIRECT` 避开 OS 双缓存 | 「加载超大模型权重用 `O_DIRECT` 避开 OS Page Cache 抖动，限流后台 Compaction」 |
| **`io_uring` & Zero-Copy (`mmap`/`sendfile`)** | 异步无锁 IO 环与零拷贝 | 大幅减少系统调用切换 + 消灭内核态用户态冗余拷贝 | 「高并发 NVMe 随机读把阻塞 `pread` 换成 `io_uring` 批量提交」 |
| **POSIX FS vs Object Storage (S3)** | 文件系统 vs 对象存储 | 强锁目录树（贵、难无限扩）vs 不可变扁平对象（极便宜、超高吞吐） | 「海量数据集与 Checkpoint 存 S3，热工作区放本地 NVMe/POSIX」 |
| **Erasure Coding vs Replication** | 纠删码 vs 多副本 | 3 副本快恢复（3x 成本）vs EC 如 8+3（1.375x 成本）大幅省钱 | 「热数据 3 副本，温冷归档与大 Checkpoint 自动转 Erasure Coding」 |
| **Small File Problem & MDS Bottleneck** | 小文件灾难与元数据瓶颈 | 千万级小文件 `stat/open` 把分布式 FS 元数据节点直接打挂 | 「把百万小样本打包成 WebDataset Tar / Parquet 彻底消灭 Small File Problem」 |
| **Hot-Cold Tiering / GDS / RDMA / CoW** | 冷热分层、GPU 直连存储与写时复制 | 按热度在 HBM→DRAM→NVMe→S3 分层；RDMA/GDS 绕过 CPU；CoW 秒级克隆沙箱 | 「Agent 沙箱用 OverlayFS/ZFS Copy-on-Write 秒级克隆，大权重打通 GDS/RDMA」 |
| **Gang Scheduling & L7 Prefix-Aware LB** | 成组调度与前缀感知负载均衡 | 64 卡全齐才启动防死锁 + 推理网关按 Prompt 前缀亲和路由拉高 KV 命中率 | 「K8s 训练配 Gang Scheduling，推理入口上 L7 Prefix-Aware Load Balancing」 |
| **SLI / SLO / Error Budget / Canary / Blast Radius** | 稳定性工程核心体系 | 量化可用性与错误预算、1% 灰度自动回滚、锁死单次故障爆炸半径 | 「定清 P99 SLO 与 Error Budget，高风险变更走 1% Canary 自动回滚」 |
| **Graceful Shutdown & Thundering Herd** | 优雅停机与惊群效应 | `SIGTERM` 先拒新流排空存量再退；重试退避与缓存 TTL 加随机 Jitter 防雪崩 | 「实现 `SIGTERM` Connection Draining，所有重试和 TTL 强制加 Random Jitter」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **RUM Conjecture** | 读/更新/内存放大不可能三角 | 存储系统的“热力学定律”：任何索引结构最多同时优化 Read、Update、Memory Overhead 中的两个，必以第三个为代价 | 「做存储引擎选型时按 RUM Conjecture 显式标出你愿意牺牲哪一维换哪两维」 |
| **WiscKey (Key-Value Separation)** | 键值分离存储引擎 | 彻底打破 LSM-Tree 大 Value 写放大的传奇论文：LSM 树里只存极小的 `Key → (Offset, Len)`，大 Value 顺序追加进独立 vLog，**Compaction 写放大直接暴降 10–50 倍** | 「存储对象 Value 普遍大于 1KB 时采用 WiscKey 键值分离（如 RocksDB BlobDB / Titan），消除大值重复 Compaction」 |
| **NVMe ZNS & FDP (Flexible Data Placement)** | 分区命名空间与灵活数据放置 | 普通 SSD 内部把冷热数据混写进同一个擦除块引发恐怖 GC 写放大与百毫秒尾延迟尖刺；FDP/ZNS 让软件按寿命显式分流写入，**把 SSD P999 延迟拉成一条直线** | 「超高性能自研存储接入 NVMe FDP / ZNS，把热日志、冷数据和元数据物理隔离到不同 Placement Handle」 |
| **SPDK / DPDK (User-Space Polled Drivers)** | 用户态轮询极速存储/网络驱动 | 彻底绕过 Linux 内核协议栈、中断和上下文切换：专核轮询直驱 NVMe 队列和网卡，单核轻松轰出数百万 IOPS 与微秒级延迟 | 「突破内核中断和系统调用瓶颈时，评估用 SPDK (NVMe) / DPDK (网络) 用户态零拷贝轮询架构」 |
| **Content-Addressable Storage (CAS) & CDC (Rabin Fingerprinting)** | 内容寻址与可变长块去重 | 用内容哈希做 Key 实现天然不可变与跨版本去重；配合内容定义分块（CDC），文件中间插几个字节后面 99% 块哈希依然命中（Git / Restic / 镜像层底层原理） | 「构建大文件同步或快照存储时用 FastCDC / Rabin Fingerprinting + CAS 实现跨版本极致去重」 |
| **RoCEv2 Congestion Control (PFC / ECN / DCQCN) & Pause Storm** | 无损以太网流控与死锁风暴 | AI 训练/推理 RDMA 网络最凶险的运维噩梦：ECN 阈值没调好会触发 PFC 逐跳反压蔓延成全局 **PFC Pause Storm / Deadlock**，整个千卡集群瞬间零吞吐 | 「排查 RoCEv2 RDMA 莫名卡死时，立刻查 ECN 标记率与 PFC Pause 帧计数，调优 DCQCN 消除 Pause Storm」 |
| **Rail-Optimized Clos & Packet Spraying / Adaptive Routing** | 轨道优化网络与自适应喷包 | 传统 ECMP 按流哈希极易把两条大象流（Elephant Flow）撞到同一条链路堵死；Adaptive Routing 按包级别均匀喷洒到全网多路径，打满 95%+ 链路带宽 | 「千卡 All-to-All 网络遭遇 ECMP 哈希碰撞掉速时，检查 Rail-Optimized 拓扑对齐与交换机 Adaptive Routing」 |
| **Metastable Failures** | 亚稳态级联雪崩 | **分布式系统最恐怖的幽灵故障**：一个短暂毛刺触发了重试风暴/连接池耗尽/缓存击穿；**即使原始流量回落到正常一半，系统也卡死在自我维持的坏状态里永远爬不出来** | 「对重试、缓存失效和连接超时做 Metastable Failure 演练：验证流量回落后系统能否无需人工重启自动恢复」 |
| **Shuffle Sharding & Cell-Based Architecture** | 洗牌分片与单元化架构 | AWS 护国神技：100 台机器里给每个租户随机分配 4 台唯一组合（组合数高达数百万），哪怕一个毒瘤租户打挂自己全部 4 台机，**与其他 99.9% 租户完全隔离零影响** | 「多租户 SaaS 别把所有大客户塞进同一个共享池，用 Shuffle Sharding + Cell 架构数学级锁死爆炸半径」 |
| **LIFO Load Shedding & CoDel (Controlled Delay)** | 后进先出丢载与可控队列延迟 | 过载时千万别按 FIFO（先进先出）处理——那样每个请求都在队尾排到超时，100% 全做无用功！**切换成 LIFO 优先服务最新到达的请求、果断丢弃已超时旧包，系统有效吞吐立刻翻倍** | 「高并发网关过载保护实现 CoDel 队列监控 + LIFO Load Shedding，优先保住最新鲜未超时的请求」 |
| **Hedged Requests & Tied Requests** | 对冲请求与绑定请求 | Jeff Dean *The Tail at Scale* 封神技巧：一个读请求超过 P95 还没回，立刻向第二个副本发对冲副本，谁先回用谁并取消另一个，**仅增 5% 流量就把 P999 尾延迟砍掉 90%** | 「高扇出只读查询接入 Hedged Requests（加 Token Bucket 预算上限防止雪崩），暴力砍掉 P999 尾延迟」 |
| **LMAX Disruptor Pattern** | 无锁环形机械同理心队列 | 结合 Ring Buffer、Cache Line 填充防 False Sharing 和单写者内存屏障，在单机实现每秒数千万级事件低延迟零 GC 吞吐 | 「撮合引擎、高频采集和低延迟消息总线参考 LMAX Disruptor：预分配环形数组 + 批处理消费」 |
| **Fencing, Lease & Split-Brain Prevention (Raft / Multi-Paxos / EPaxos)** | 租约、隔离与无主共识 | 搞清 Leader-based 共识（Raft/Multi-Paxos）的跨洲 RTT 瓶颈，以及多主无冲突共识（EPaxos）如何在跨区域 1 RTT 完成提交 | 「跨地域高可用元数据服务评估 Multi-Paxos/Raft Lease Read 与 EPaxos 延迟权衡」 |
| **Bit Rot, Silent Corruption & End-to-End Scrubbing** | 静默位衰减与端到端定期巡检 | 在 PB 级存储集群里，内存/磁盘/网卡每年必然发生静默数据篡改；只有**应用层写入生成校验和 + 读取必验 + 后台定期全盘 Scrubbing** 才能实现 11 个 9 持久性 | 「存储系统所有冷热块必须带 End-to-End XXHash/CRC32C，并配后台低速 Scrubbing 自动用副本/EC 自愈」 |

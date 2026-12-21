# 10 · Infra, Storage, Networking & SRE

> Application code decides what features exist. Infra and storage decide whether your system survives 100x traffic, 100 TB of data, and a power outage.

---

## 1. Storage Engines & Local I/O

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **LSM-Tree vs B+Tree** | Append-only sequential writes + background compaction (RocksDB) vs in-place updates + predictable reads (Postgres/InnoDB) | "Use LSM-Tree for write-heavy logs/time-series; use B+Tree for point reads and strong OLTP." |
| **Write / Read / Space Amplification** | The storage engine tradeoff triangle (RUM conjecture): writing 1 KB logically can write 10 KB physically | "Measure write amplification across compaction settings so you don't burn through SSD endurance." |
| **WAL (Write-Ahead Log)** | Append mutations sequentially to disk before touching in-memory structures for crash recovery | "Persist every state mutation to an `fsync`'d WAL before acknowledging success." |
| **Compaction (Leveled vs Tiered)** | Background LSM merging that reclaims tombstones and keeps read amplification bounded | "Rate-limit background compaction I/O so it never spikes foreground P99 read latency." |
| **Page Cache vs Direct I/O (`O_DIRECT`)** | OS kernel caching vs bypassing OS cache to manage custom buffer pools cleanly | "Use `O_DIRECT` for giant model-weight streaming or custom storage engines to avoid page-cache thrash." |
| **`io_uring` / Async I/O** | Modern Linux ring-buffer async I/O interface slashing syscall and context-switch overhead | "Replace blocking `pread` loops with batched `io_uring` submissions on high-IOPS NVMe." |
| **Fsync & Durability / Crash Consistency** | `write()` only hits RAM; true power-loss durability requires `fsync()` on file *and* parent directory | "Perform atomic file updates as: write temp → `fsync` temp → `rename` → `fsync` parent dir." |
| **NVMe / NVMe-oF / ZNS SSD** | Low-latency PCIe flash, networked NVMe, and sequential zoned flash eliminating SSD internal GC | "Align blocks to 4K/64K and tune Queue Depth to saturate NVMe bandwidth during benchmarks." |
| **Checksum & Bit Rot / Scrubbing** | End-to-end CRC32/XXHash verification + periodic background scans catching silent disk corruption | "Attach end-to-end checksums to every stored block and verify on every read." |
| **Zero-Copy (`mmap` / `sendfile` / `splice`)** | Move data without bouncing copies back and forth between kernel and user space | "Stream large weights/files with zero-copy `sendfile`/`mmap` to save CPU and memory bandwidth." |

---

## 2. Distributed Storage & AI Storage Stack

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **POSIX FS vs Object Storage (S3)** | Mutable hierarchical filesystem with locks (expensive, hard to scale infinitely) vs immutable flat objects (cheap, massive throughput) | "Store datasets and checkpoints on S3 object storage; reserve POSIX/local NVMe for hot scratch." |
| **Erasure Coding (EC) vs Replication** | 3x replication (fast recovery, 3x cost) vs Reed-Solomon EC (e.g., 8+3 = 1.375x cost, heavier rebuild) | "Keep hot data 3x replicated; tier cold archives and checkpoints to Erasure Coding to halve cost." |
| **Metadata Server (MDS) Bottleneck** | Millions of tiny `stat`/`open`/`ls` calls crushing distributed filesystem metadata servers | "Fix the Small File Problem by packing millions of samples into WebDataset tarballs or Parquet shards." |
| **Hot-Cold Tiering (HBM → DRAM → NVMe → S3)** | Automatically promoting/demoting data across fast expensive tiers and cheap bulk tiers | "Design hot-cold tiering for weights/KV with async prefetching on cold misses." |
| **GPUDirect Storage (GDS) & RDMA** | DMA directly from NVMe or NIC straight into GPU VRAM, bypassing CPU and host RAM copies | "Enable RDMA / GPUDirect Storage for multi-terabyte checkpointing and disaggregated KV transfer." |
| **Sharding / Partitioning & Hot Shard** | Splitting datasets across nodes — and avoiding sequential keys that hammer a single shard | "Add a hash prefix to time-ordered S3/DB keys to spread load and prevent hot shards." |
| **Copy-on-Write (CoW) & Snapshot / Clone** | Instant zero-copy cloning of TB-scale volumes or sandboxes allocating blocks only on write | "Use OverlayFS / ZFS Copy-on-Write clones for millisecond agent sandbox spin-up and rollback." |
| **Quorum (R + W > N)** | Read replicas + write replicas > total replicas so every read overlaps the latest write | "Tune Quorum settings explicitly to trade strong consistency against tail latency." |
| **Prefetching & Read-Ahead** | Pulling upcoming blocks asynchronously before compute needs them, hiding storage latency | "Add async prefetching for sequential or predictable access patterns to zero out I/O stalls." |

---

## 3. Cloud, Networking & Reliability (SRE)

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Gang Scheduling** | All-or-nothing scheduling for 64-GPU training jobs so partial allocations never deadlock each other | "Configure Volcano / Kueue gang scheduling for multi-node Kubernetes training jobs." |
| **cgroups & Namespaces** | Linux container primitives governing CPU/RAM/IO limits and isolated process/network views | "Size worker thread pools from container cgroup quotas, not host core counts." |
| **L4 vs L7 Load Balancing** | Ultra-fast TCP routing vs HTTP/payload-aware routing (e.g., KV-prefix-affinity routing) | "Add L7 prefix-aware load balancing in front of LLM replicas to boost KV cache hit rates." |
| **Head-of-Line Blocking (HoL)** | One slow packet or request stalling fast work queued behind it | "Use HTTP/3 (QUIC) on lossy networks and separate fast/slow work queues to kill HoL blocking." |
| **Tail Latency Amplification** | Fanning out to 100 backends where each has 1% slow rate gives 63% chance the whole request is slow | "Add hedged requests with tight budgets on high-fanout RPCs to cut tail latency amplification." |
| **SLI / SLO / SLA & Error Budget** | Measurable reliability targets paired with an explicit budget balancing velocity vs stability | "Stop promising '100% uptime' — define P99 latency & availability SLOs and an error budget." |
| **Observability (Metrics / Logs / Traces)** | Aggregated time-series, structured discrete events, and end-to-end distributed request spans | "Propagate `trace_id` across services with OpenTelemetry spans and Prometheus histograms." |
| **Canary / Blue-Green Deployment** | Roll changes to 1% traffic with automated metric-gated rollback before full rollout | "Gate risky releases behind a 1% canary with automated error-rate rollback." |
| **Blast Radius** | Maximum percentage of users, regions, or tenants impacted by a single failure | "Partition deployments into isolated cells to cap blast radius under 5%." |
| **Graceful Shutdown & Connection Draining** | On `SIGTERM`, stop accepting new work, drain in-flight requests, flush buffers, then exit cleanly | "Wire `SIGTERM` graceful shutdown and Kubernetes `preStop` draining for zero-downtime deploys." |
| **Thundering Herd** | Thousands of clients retrying or expiring cache simultaneously and crushing recovery | "Add random jitter to backoff timers and cache TTLs to prevent thundering herds." |

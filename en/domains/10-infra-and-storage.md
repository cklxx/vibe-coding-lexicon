# 10 · Infra, Storage, Networking & SRE

> Foundation words keep services and storage online. Mastery words unlock WiscKey, NVMe FDP, SPDK/DPDK, RoCEv2 congestion mastery, AWS Shuffle Sharding, and metastable-failure immunity.
>
> - **🟢 Foundation Tier**: Storage engines, distributed FS vs S3, K8s & SRE fundamentals
> - **🔥 Mastery Tier**: Eliminating write amp, user-space polled I/O, lossless RDMA fabrics, metastable failures & cell isolation

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **LSM-Tree vs B+Tree** | Append-only write monsters (RocksDB) vs in-place predictable reads & OLTP (PG/InnoDB) | "Choose LSM-Tree for write-heavy telemetry/logs; B+Tree for point reads and strong OLTP." |
| **WAL & Fsync Crash Consistency** | Append to WAL first; atomic replace = write temp → `fsync` → `rename` → `fsync` parent dir | "Enforce WAL + two-stage `fsync` on all durable writes to guarantee crash consistency." |
| **Compaction & Page Cache vs `O_DIRECT`** | Throttle background compaction + bypass OS double-caching for giant weight streams | "Stream huge weights with `O_DIRECT` to prevent OS page-cache thrash; rate-limit compaction." |
| **`io_uring` & Zero-Copy (`mmap`/`sendfile`)** | Async ring-buffer syscalls + eliminating redundant kernel/user memory copies | "Batch high-IOPS NVMe random reads through `io_uring` and serve large files zero-copy." |
| **POSIX FS vs Object Storage (S3)** | Hierarchical locked FS (costly scale) vs immutable flat objects (cheap, huge throughput) | "Put datasets and checkpoints on S3; keep POSIX/local NVMe for hot scratch." |
| **Erasure Coding vs Replication** | 3x replication (fast rebuild, 3x cost) vs Reed-Solomon EC (e.g., 8+3 = 1.375x cost) | "Replicate hot data 3x; automatically tier warm/cold archives and checkpoints to Erasure Coding." |
| **Small File Problem & MDS Bottleneck** | Millions of tiny `stat`/`open` calls crushing distributed FS metadata servers | "Pack millions of tiny samples into WebDataset tarballs or Parquet shards to kill MDS bottlenecks." |
| **Hot-Cold Tiering / GDS / RDMA / CoW** | HBM→DRAM→NVMe→S3 tiering, GPU-direct storage, and millisecond Copy-on-Write clones | "Spin up agent sandboxes with OverlayFS/ZFS Copy-on-Write and use GDS/RDMA for big weights." |
| **Gang Scheduling & L7 Prefix-Aware LB** | All-or-nothing GPU job scheduling + routing shared prefixes to warm KV replicas | "Use Volcano/Kueue gang scheduling for training and L7 prefix-aware LB for inference." |
| **SLI / SLO / Error Budget / Canary / Blast Radius** | Quantitative reliability targets, 1% metric-gated rollouts, and capped failure scope | "Define P99 SLOs + Error Budget and gate risky deploys behind a 1% auto-rollback canary." |
| **Graceful Shutdown & Thundering Herd** | Drain in-flight connections on `SIGTERM` + add random jitter to retries and cache TTLs | "Handle `SIGTERM` connection draining and add random jitter to every backoff and TTL." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **RUM Conjecture** | The "thermodynamics" of storage engines: you can optimize at most two of **Read**, **Update**, and **Memory** overhead — the third inevitably pays | "State explicitly which two RUM dimensions this storage engine optimizes and which one it trades away." |
| **WiscKey (Key-Value Separation)** | Legendary LSM breakthrough: store only tiny `Key → (Offset, Len)` pointers in the LSM tree while appending big values to an independent vLog — **cutting write amp 10–50x** | "For values >1KB on LSM engines, enable WiscKey KV separation (RocksDB BlobDB / Titan) to kill value compaction." |
| **NVMe ZNS & FDP (Flexible Data Placement)** | Normal SSDs mix hot & cold writes in the same flash erase block causing brutal internal GC tail spikes; FDP/ZNS isolates streams by lifetime, **flattening SSD P999 latency** | "Tag hot WALs, cold blocks, and metadata onto distinct NVMe FDP Placement Handles to kill SSD GC spikes." |
| **SPDK / DPDK (User-Space Polled Drivers)** | Bypasses the Linux kernel, interrupts, and context switches completely — pinned user-space poll loops drive millions of IOPS at microsecond latency | "When kernel interrupts cap IOPS, evaluate user-space polled SPDK (NVMe) or DPDK (networking)." |
| **Content-Addressable Storage (CAS) & FastCDC** | Hash-addressed immutable blocks paired with Content-Defined Chunking (Rabin fingerprinting): inserting bytes mid-file still deduplicates 99% of downstream chunks | "Use FastCDC + CAS for cross-version binary/checkpoint deduplication." |
| **RoCEv2 Congestion (PFC / ECN / DCQCN) & Pause Storm** | The deadliest AI fabric failure: mistuned ECN triggers hop-by-hop PFC backpressure spiraling into a **cluster-wide PFC Pause Storm / Deadlock** with zero throughput | "When RoCEv2 RDMA stalls mysteriously, inspect ECN marking rates and PFC pause counters to tune DCQCN." |
| **Rail-Optimized Clos & Adaptive Packet Spraying** | Classic ECMP hashes two elephant flows onto the same link and starves them; packet-level adaptive spraying spreads traffic across every path to hit 95%+ utilization | "Fix ECMP hash collisions in All-to-All fabrics with rail-optimized topology + switch adaptive routing." |
| **Metastable Failures** | **The scariest failure mode in distributed systems**: a brief spike triggers retry storms or cache stampedes that keep the system deadlocked **even after traffic drops to half of normal** | "Test retry/cache-miss loops for metastable failures: verify the system self-recovers without manual restarts after load drops." |
| **Shuffle Sharding & Cell-Based Architecture** | AWS's crown jewel: assign each tenant a unique random subset of 4 out of 100 workers — even if a toxic tenant kills all 4 of its nodes, **99.9% of other tenants feel zero impact** | "Isolate multi-tenant workloads with Shuffle Sharding + Cell architecture instead of one giant shared pool." |
| **LIFO Load Shedding & CoDel (Controlled Delay)** | Under overload, FIFO queuing makes *every* request time out in line (0% goodput!). Flipping to **LIFO** serves the freshest requests first and sheds stale ones, instantly doubling useful throughput | "Implement CoDel queue delay sensing + LIFO load shedding on overloaded gateways to protect goodput." |
| **Hedged Requests & Tied Requests** | Jeff Dean's *The Tail at Scale* classic: if a read exceeds P95, fire a hedged copy to a second replica and cancel the loser — **+5% traffic cuts P999 latency by 90%** | "Add budget-capped Hedged Requests on high-fanout read paths to crush P999 tail amplification." |
| **LMAX Disruptor Pattern** | Combines a pre-allocated ring buffer, cache-line padding against false sharing, and single-writer memory barriers for tens of millions of events/sec at sub-microsecond latency | "Model ultra-low-latency matching or ingestion queues after LMAX Disruptor." |
| **Consensus Latency (Raft / Multi-Paxos / EPaxos)** | Know when leader-based Raft hits cross-region RTT walls vs when leaderless EPaxos commits non-conflicting writes in **1 WAN RTT** | "Compare Raft lease reads vs leaderless EPaxos when designing geo-distributed metadata stores." |
| **Bit Rot, Silent Corruption & End-to-End Scrubbing** | At petabyte scale, silent bit flips happen routinely; only end-to-end application checksums + background scrubbing achieve 11-nines durability | "Store end-to-end XXHash/CRC32C per block, verify on every read, and run low-priority background scrubbing." |

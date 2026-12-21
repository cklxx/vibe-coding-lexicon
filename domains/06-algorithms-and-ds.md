# 06 · 经典算法与数据结构 (Algorithms & Data Structures)

> 基础词把暴力 $O(N^2)$ 压成 $O(N \log N)$；高阶词直接解锁 SIMD 向量化探测、无分支编程、自适应基数树和简洁位向量，把单核吞吐拉到硬件极限。
>
> - **🟢 基础组**：算法选型与经典工程数据结构
> - **🔥 高阶提升组**：现代 CPU 亲和结构、概率过滤新一代与无分支极速算法

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Time-Space Tradeoff & Amortized O(1)** | 时空权衡与均摊复杂度 | 用可控内存换数量级提速，同时关注扩容尖刺 | 「允许占 50MB 内存，做 Time-Space Tradeoff 把查询压到 O(1)」 |
| **Dynamic Programming & Memoization** | 动态规划与记忆化 | 缓存重叠子问题并做滚动数组压缩 | 「消除递归重叠计算，改成自底向上 DP + 滚动数组」 |
| **Sliding Window & Two Pointers** | 滑动窗口与双指针 | 单遍线性扫描把 $O(N^2)$ 压成 $O(N)$ | 「连续区间统计不要嵌套循环，用 Sliding Window 一次扫完」 |
| **Binary Search on Answer** | 二分答案 | 可行性满足单调性时直接在答案值域二分 | 「最小化最大负载直接用 Binary Search on Answer + 贪心校验」 |
| **Monotonic Stack / Queue** | 单调栈 / 单调队列 | $O(N)$ 求"下一个更大元素"和滑动窗口最值 | 「K 线滚动最值用 Monotonic Queue 保证严格 O(N)」 |
| **Trie / Radix Tree** | 字典树 / 压缩前缀树 | 路由匹配、前缀搜索与自动补全核心 | 「HTTP 路由表和补全引擎用 Radix Tree」 |
| **Bloom Filter / HyperLogLog / Count-Min Sketch** | 概率数据结构三剑客 | 极小内存挡穿透、估亿级 UV、实时抓热点 Key | 「防穿透加 Bloom Filter，UV 用 HyperLogLog，热键追踪用 Count-Min Sketch」 |
| **Union-Find / Segment Tree / Fenwick Tree** | 并查集 / 线段树 / 树状数组 | 动态连通性与 $O(\log N)$ 动态区间更新查询 | 「关联聚类用 Union-Find，动态前缀和查询用 Fenwick Tree」 |
| **Skip List / Ring Buffer / Piece Table** | 跳表 / 环形缓冲 / 片段表 | 并发排行榜、零分配流队列与百万行编辑器底座 | 「日志队列用 Ring Buffer，大文本编辑器用 Piece Table 替代字符串拼接」 |
| **Roaring Bitmap & HNSW** | 咆哮位图与向量图索引 | 工业级集合交并差 100x 提速 + 高维向量毫秒 ANN 检索 | 「标签组合过滤上 Roaring Bitmap，百万向量召回建 HNSW」 |
| **Topological Sort / A* / Aho-Corasick / Myers Diff** | 拓扑排序 / 启发寻路 / AC 自动机 / 最小差分 | 依赖排环、最短路、万词单遍匹配与 Git 级 Diff | 「一万个关键词匹配别跑万次正则，建 Aho-Corasick 自动机 $O(N)$ 扫完」 |
| **Consistent Hashing & Reservoir Sampling** | 一致性哈希与蓄水池抽样 | 节点扩缩容最小迁移 + 无限流无偏等概率采样 | 「分布式缓存分片用带 Virtual Nodes 的 Consistent Hashing」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **SwissTable / Robin Hood Hashing** | 瑞士哈希表（SIMD 元数据探测） | Google Abseil / Rust `HashMap` 吊打传统链地址哈希的真正秘密：用 16 字节控制位 + SSE2/NEON 指令**一条 CPU 指令同时比对 16 个槽位** | 「热点内存表别用指针满天飞的链式哈希，改用开放寻址 SwissTable（控制字节 SIMD 探测）」 |
| **SIMD Vectorization (AVX-512 / NEON / SWAR)** | 单指令多数据与寄存器内并行 | SWAR（SIMD Within A Register）甚至不需要专用向量指令集，用位运算一次并行扫描 8 个字节（`simdjson` 每秒解析 GB 级 JSON 的秘密） | 「把字节扫描、字符转义和位图过滤改写成 SWAR / NEON / AVX2 向量化实现」 |
| **Branchless Programming** | 无分支编程 | 现代 CPU 一次分支预测失败浪费 15–20 个时钟周期！把高频随机判断的 `if` 改成条件移动（`cmov`）/ 位掩码，随机数据排序与二分查找直接快 3 倍 | 「热点二分查找和过滤循环里的不可预测 `if` 改造成 Branchless 写法，消灭分支预测惩罚」 |
| **Cache-Oblivious Algorithms (van Emde Boas Layout)** | 缓存无关算法 | 无需硬编码 L1/L2/L3 缓存行大小，按递归分治布局天然在**每一级存储层次**同时达到渐近最优缓存命中 | 「静态有序大数组搜索尝试 Eytzinger Layout（BFS 布局）或 Cache-Oblivious 布局，大幅提速二分查找」 |
| **ART (Adaptive Radix Tree)** | 自适应基数树 | DuckDB / HyPer 等现代极速内存数据库的核心索引：按子节点稀疏度动态切换 4/16/48/256 四种节点尺寸，比红黑树快 5 倍且省内存 | 「高并发内存键索引别用红黑树，采用 Adaptive Radix Tree (ART) + 路径压缩」 |
| **Xor Filter / Ribbon Filter** | 异或过滤器 / 丝带过滤器 | **全面碾压经典 Bloom Filter 的新一代静态过滤器**：同样假阳性率下体积比 Bloom 小 30%，且每次查询只需固定 3 次内存访问 | 「RocksDB SSTable 或静态只读集合用 Ribbon Filter / Xor Filter 替代传统 Bloom Filter」 |
| **S3-FIFO & W-TinyLFU** | 现代抗扫描缓存淘汰算法 | SOSP 顶会震撼发现：简单的三队列 FIFO（S3-FIFO）在绝大多数真实负载下竟然全面击败复杂 LRU 家族，且零锁竞争并发极高 | 「高并发缓存淘汰抛弃传统带全局锁的 LRU，改用 S3-FIFO 或 W-TinyLFU」 |
| **Succinct Data Structures & Rank/Select Bitvectors** | 简洁数据结构与 Rank/Select 位向量 | 空间占用逼近信息论下界，却依然支持 $O(1)$ 查"前 $i$ 位有几个 1"——现代搜索引擎、基因索引与压缩列存基石 | 「压缩稀疏矩阵索引或静态树结构用 LOUDS + Rank/Select Bitvector，内存压掉 90%」 |
| **Elias-Fano Encoding** | 埃利亚斯-法诺编码 | 压缩单调递增整数序列（倒排索引 DocID、时间戳）的神级编码：省下 70% 空间的同时支持 $O(1)$ 随机访问与跳跃查找 | 「倒排列表和有序 ID 集合用 Elias-Fano 编码压缩并支持原地二分跳跃」 |
| **B-Epsilon Tree ($B^\varepsilon$-Tree)** | 带消息缓冲的 B 树 | 兼顾 B+Tree 极快点查与 LSM-Tree 极高随机写吞吐的混合神树（在内部节点挂写缓冲区批量下推） | 「需要高随机写吞吐又不愿承受 LSM 读放大时，参考 $B^\varepsilon$-Tree 缓冲下推思想」 |
| **DiskANN (Vamana Graph) & RaBitQ** | 磁盘级亿级向量检索与随机旋转量化 | 让 10 亿向量无需全放昂贵内存，用 SSD + 压缩图索引实现毫秒高召回；RaBitQ 给极低比特向量量化提供严格误差界 | 「十亿级向量内存放不下时，采用 DiskANN (Vamana) + RaBitQ 量化压缩内存驻留索引」 |
| **CRDT (RGA / YATA / Fugue)** | 协作文本无冲突数据结构 | Figma、Yjs、Automerge 多人同时疯狂编辑绝不乱序交错（Interleaving）的底层核心算法 | 「实现多人实时富文本协同编辑，直接采用 Fugue / YATA 序列 CRDT 彻底消灭并发乱序交错」 |
| **Persistent Data Structures (HAMT / Path Copying)** | 持久化不可变数据结构 | 每次修改只拷贝路径上的 $\log_{32} N$ 个节点共享其余 99% 内存，瞬间免费获得 $O(1)$ 快照、历史回溯和零锁并发读 | 「用 HAMT（Hash Array Mapped Trie）实现状态快照，支持零拷贝时间旅行与并发读」 |
| **Suffix Automaton (SAM) & Rolling Hash** | 后缀自动机与滚动哈希 | $O(N)$ 空间与时间囊括一个字符串的全部子串信息，秒杀任意复杂子串统计与最长公共子串问题 | 「海量文本重复子串挖掘和去重用 Suffix Automaton 或 Rabin-Karp Rolling Hash」 |
| **Heavy-Light Decomposition (HLD)** | 树链剖分 | 把任意一棵树的路径修改/查询拆解成 $O(\log N)$ 段连续数组区间，直接套线段树通杀树上动态查询 | 「动态组织架构/权限树上的路径聚合查询，用 Heavy-Light Decomposition 降维到连续区间」 |

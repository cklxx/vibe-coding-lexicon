# 06 · 经典算法与数据结构 (Algorithms & Data Structures)

> 让 AI「优化一下性能」它只会改两行语法；说出正确的数据结构或算法范式，它直接帮你把 $O(N^2)$ 降维成 $O(N \log N)$ 甚至 $O(1)$。

---

## 一、复杂度思维与核心策略 (Complexity & Algorithmic Paradigms)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Time-Space Tradeoff** | 时空权衡 | 用可控的内存预计算/缓存换取数量级的时间加速 | 「这里允许占用 50MB 内存，做 Time-Space Tradeoff 预建索引把查询压到 O(1)」 |
| **Amortized Complexity** | 均摊复杂度 | 偶尔触发扩容或重排，但平摊到每次操作仍是 O(1) | 「说明动态数组和双栈队列的 Amortized O(1) 复杂度，并评估最坏单次尖刺」 |
| **Cache Locality (SoA vs AoS)** | 缓存局部性（数组结构体 vs 结构体数组） | 连续内存布局让 CPU L1/L2 缓存命中率暴涨，往往比换算法更快 | 「热点遍历循环把 AoS 改成 SoA（Structure of Arrays），拉满 CPU Cache Locality」 |
| **Dynamic Programming & Memoization** | 动态规划与记忆化 | 把重叠子问题拆解缓存，避免指数级重复计算 | 「这段递归存在大量重叠子问题，改成自底向上 DP 并做滚动数组空间压缩」 |
| **Sliding Window & Two Pointers** | 滑动窗口与双指针 | 在线性扫描中动态维护区间条件，把 $O(N^2)$ 压成 $O(N)$ | 「统计连续子区间最值不要嵌套循环，用 Sliding Window 一次扫完」 |
| **Binary Search on Answer** | 二分答案 | 当可行性满足单调性时，直接在答案值域上二分求最优解 | 「最小化最大负载问题满足单调性，直接用 Binary Search on Answer + 贪心校验」 |
| **Monotonic Stack / Monotonic Queue** | 单调栈 / 单调队列 | $O(N)$ 解决"下一个更大元素"和"滑动窗口最值"的神器 | 「用 Monotonic Queue 计算 K 线滚动窗口最大/最小值，保证 O(N)」 |
| **Branch and Bound / Pruning** | 分支定界与剪枝 | 搜索时提前估算上下界，直接砍掉不可能更优的整棵子树 | 「给组合搜索加上强剪枝和启发式排序，减少 99% 无效状态展开」 |
| **External Sort / K-Way Merge** | 外部排序与 K 路归并 | 排序远超内存大小的超大文件（分块落盘 + 最小堆归并） | 「100GB 日志按时间戳排序别全读进内存，用 External Sort + K-Way Merge」 |

---

## 二、高阶与工程高频数据结构 (Data Structures)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Trie / Radix Tree (Patricia Trie)** | 字典树 / 压缩前缀树 | 前缀匹配、路由表、自动补全与 KV 索引的核心结构 | 「HTTP 路由匹配和自动补全用 Radix Tree，兼顾前缀速度和内存占用」 |
| **Bloom Filter / Cuckoo Filter** | 布隆过滤器 / 布谷鸟过滤器 | 极小内存快速判断"一定不存在"（零假阴性），挡掉无效穿透查询 | 「读磁盘/数据库前加一层 Bloom Filter 过滤不存在的 key」 |
| **HyperLogLog (HLL)** | 基数估计算法 | 仅用十几 KB 内存即可估算上亿级 UV 去重数（误差 < 1%） | 「海量日志统计独立访客 UV 别用 HashSet，换成 HyperLogLog」 |
| **Count-Min Sketch** | 计数最小草图 | 极小空间统计流式数据中的高频热键（Heavy Hitters） | 「实时识别突发热点 Key 用 Count-Min Sketch，内存占用恒定」 |
| **Segment Tree / Fenwick Tree (BIT)** | 线段树 / 树状数组 | $O(\log N)$ 支持动态单点/区间更新与区间聚合查询 | 「频繁更新且需要动态查区间和，用 Fenwick Tree 替代每次重算前缀和」 |
| **Disjoint Set Union (Union-Find)** | 并查集 | 近乎 $O(1)$ 处理动态连通性、聚类合并与判环 | 「账户关联图谱和岛屿连通性用带路径压缩 + 按秩合并的 Union-Find」 |
| **Skip List** | 跳表 | 实现简单、并发友好、性能媲美红黑树的有序结构（Redis ZSet 底座） | 「排行榜和内存有序索引优先用 Skip List，范围查询和并发锁都好写」 |
| **LRU / LFU / S3-FIFO / W-TinyLFU** | 缓存淘汰策略 | 按最近使用、频率或抗扫描污染策略决定驱逐谁 | 「常规 LRU 容易被一次全表扫描污染，换成 S3-FIFO 或 W-TinyLFU」 |
| **Ring Buffer (Circular Buffer)** | 环形缓冲区 | 固定内存、零分配、极适合生产-消费队列与无锁音频/日志流 | 「高频日志和流式采样的内部队列用 Lock-Free Ring Buffer」 |
| **Rope / Piece Table** | 绳索 / 片段表 | 文本编辑器在百万行文档中间 $O(\log N)$ 插入删除字符的底座 | 「大文本编辑器别用普通字符串拼接，用 Piece Table 或 Rope 管理缓冲区」 |
| **Roaring Bitmap** | 咆哮位图 | 极高压缩比且支持超快交并差集合运算的工业级位图（人群圈选/倒排索引） | 「标签组合过滤和倒排索引交集用 Roaring Bitmap 提速 100 倍」 |
| **HNSW / IVF-PQ** | 向量近似最近邻索引 (ANN) | 高维 Embedding 毫秒级相似度检索的主流算法 | 「百万级向量检索别暴力扫余弦，建 HNSW 索引或 IVF-PQ 省内存」 |

---

## 三、图论、字符串与随机化算法 (Graphs, Strings & Randomized)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Topological Sort** | 拓扑排序 | 确定有向无环图（DAG）的合法依赖执行顺序并检测循环依赖 | 「构建任务调度和包依赖解析用 Topological Sort，遇到环立刻报出完整环路径」 |
| **Dijkstra / A* / Bidirectional Search** | 最短路与启发式搜索 | 带权最短路、带可采纳启发式估价的寻路与双向加速 | 「地图寻路用 A* + 曼哈顿/欧氏启发函数，确保启发函数 Admissible」 |
| **Tarjan SCC** | 强连通分量 | 线性时间找出有向图中所有互相可达的循环子图 | 「检测代码模块循环引用用 Tarjan SCC 一次性归组」 |
| **Max Flow / Min Cut** | 最大流 / 最小割 | 解决网络带宽分配、任务二分匹配与图像分割的通用建模工具 | 「把带容量限制的资源匹配建模成 Max Flow 问题」 |
| **Aho-Corasick** | AC 自动机 | 一次线性扫描同时匹配成千上万个关键词（敏感词过滤/日志告警） | 「一万条敏感词匹配别写一万次正则，建 Aho-Corasick 自动机 $O(N)$ 扫完」 |
| **Myers Diff Algorithm** | Myers 差分算法 | Git 底层使用的最小编辑路径文本对比算法 | 「实现文档版本对比时采用 Myers Diff，输出清晰的最小变更 hunk」 |
| **Consistent Hashing (with Virtual Nodes)** | 一致性哈希（带虚拟节点） | 节点扩缩容时只迁移 $1/N$ 数据，防止缓存雪崩 | 「分布式缓存分片用带 Virtual Nodes 的 Consistent Hashing 保证负载均衡」 |
| **Reservoir Sampling** | 蓄水池抽样 | 面对未知长度的数据流，单遍 $O(1)$ 内存等概率随机抽取 K 个样本 | 「对无限流日志做无偏采样，用 Reservoir Sampling」 |
| **Monte Carlo Tree Search (MCTS)** | 蒙特卡洛树搜索 | 通过选择-扩展-模拟-回传平衡探索与利用（UCB1），解决巨大状态空间博弈 | 「棋类与规划 AI 用带 UCB1 探索项的 MCTS 搜索最优动作」 |

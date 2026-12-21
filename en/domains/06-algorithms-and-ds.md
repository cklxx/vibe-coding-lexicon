# 06 · Classical Algorithms & Data Structures

> Asking an LLM to "optimize this" gets cosmetic tweaks. Naming the right data structure or paradigm collapses $O(N^2)$ straight to $O(N \log N)$ or $O(1)$.

---

## 1. Complexity & Algorithmic Paradigms

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Time-Space Tradeoff** | Spending bounded extra memory/precomputation for orders-of-magnitude faster queries | "We have a 50MB RAM budget — pre-index this lookup to drop query time to O(1)." |
| **Amortized Complexity** | Rare expensive resizes averaged across operations stay $O(1)$ | "Verify amortized O(1) cost and check whether worst-case resize spikes violate our latency SLO." |
| **Cache Locality (SoA vs AoS)** | Contiguous memory layouts maximizing CPU L1/L2 cache hits — often beats big-O alone | "Refactor this hot loop from AoS to Structure of Arrays (SoA) for CPU cache locality." |
| **Dynamic Programming & Memoization** | Caching overlapping subproblems instead of recomputing exponentially | "Replace recursive backtracking with bottom-up DP and rolling-array space optimization." |
| **Sliding Window & Two Pointers** | Maintaining range invariants in a single linear pass ($O(N^2) \to O(N)$) | "Replace nested subarray loops with a single-pass sliding window." |
| **Binary Search on Answer** | When feasibility is monotonic, binary-search the answer space directly | "Minimize the maximum load using binary search on the answer + greedy feasibility check." |
| **Monotonic Stack / Monotonic Queue** | $O(N)$ tools for "next greater element" and sliding-window min/max | "Compute rolling window extrema in $O(N)$ using a monotonic deque." |
| **Branch and Bound / Pruning** | Tight upper/lower bounds that prune 99% of dead search subtrees early | "Add admissible bounds and move ordering to prune the combinatorial search tree." |
| **External Sort / K-Way Merge** | Sorting datasets larger than RAM via sorted disk runs + min-heap merge | "Sort this 100GB log file using external sort + K-way merge instead of loading into RAM." |

---

## 2. High-Leverage Data Structures

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Trie / Radix Tree (Patricia Trie)** | Compressed prefix tree powering routers, autocomplete, and KV prefix lookup | "Use a Radix Tree for HTTP routing and prefix autocomplete." |
| **Bloom Filter / Cuckoo Filter** | Tiny probabilistic set guaranteeing zero false negatives to block useless disk/DB hits | "Put a Bloom Filter in front of disk lookups to filter out non-existent keys." |
| **HyperLogLog (HLL)** | Estimates hundreds of millions of unique counts in ~12 KB of RAM (<1% error) | "Replace the giant UV `HashSet` with HyperLogLog." |
| **Count-Min Sketch** | Fixed-memory streaming heavy-hitter frequency estimator | "Track sudden hot keys in real time with a Count-Min Sketch." |
| **Segment Tree / Fenwick Tree (BIT)** | $O(\log N)$ point updates plus dynamic range aggregations | "Switch repeated prefix-sum recomputations to a Fenwick Tree." |
| **Disjoint Set Union (Union-Find)** | Near-$O(1)$ dynamic connectivity, clustering, and cycle detection | "Use Union-Find with path compression and union by rank for account graph clustering." |
| **Skip List** | Simple, concurrency-friendly ordered map/leaderboard structure (Redis ZSet backbone) | "Use a Skip List for concurrent ordered range queries and leaderboards." |
| **LRU / LFU / S3-FIFO / W-TinyLFU** | Cache eviction policies balancing recency, frequency, and scan resistance | "Replace naive LRU with S3-FIFO or W-TinyLFU so bulk scans don't evict hot keys." |
| **Ring Buffer (Circular Buffer)** | Fixed-memory, zero-allocation FIFO ideal for telemetry, audio, and lock-free pipelines | "Use a lock-free Ring Buffer for high-frequency audio/log ingestion." |
| **Rope / Piece Table** | $O(\log N)$ mid-document edits on million-line text files | "Back the text editor with a Piece Table or Rope instead of flat string reallocation." |
| **Roaring Bitmap** | Ultra-compact industrial bitsets with blazing-fast AND/OR/XOR set intersections | "Accelerate inverted-index tag filtering 100x with Roaring Bitmaps." |
| **HNSW / IVF-PQ** | Approximate Nearest Neighbor (ANN) graph & quantization indexes for high-D vectors | "Replace brute-force cosine scans with an HNSW index (or IVF-PQ when RAM-constrained)." |

---

## 3. Graphs, Strings & Randomized Algorithms

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Topological Sort** | Valid dependency execution order on a DAG + exact cycle reporting | "Order build tasks with Topological Sort and print the exact cycle path if invalid." |
| **Dijkstra / A* / Bidirectional Search** | Weighted shortest path and admissible-heuristic pathfinding | "Use A* with an admissible heuristic for map routing." |
| **Tarjan SCC** | Linear-time detection of strongly connected components (circular module dependencies) | "Find all circular package dependencies in one pass using Tarjan's SCC algorithm." |
| **Max Flow / Min Cut** | General optimization backbone for capacitated matching and allocation | "Formulate this capacitated worker-task assignment as a Max Flow problem." |
| **Aho-Corasick** | Match 10,000 keywords simultaneously in a single $O(N)$ pass | "Replace 10,000 regex scans with a single Aho-Corasick automaton." |
| **Myers Diff Algorithm** | Git's minimal edit-script text diffing algorithm | "Use Myers Diff to produce minimal human-readable document hunks." |
| **Consistent Hashing (with Virtual Nodes)** | Adding/removing shards moves only $1/N$ of keys instead of invalidating everything | "Partition the distributed cache with Consistent Hashing + virtual nodes." |
| **Reservoir Sampling** | Uniformly sample $K$ items from an unbounded stream in $O(1)$ memory | "Use Reservoir Sampling to capture an unbiased sample of infinite production logs." |
| **Monte Carlo Tree Search (MCTS)** | UCB1-guided tree search balancing exploration and exploitation in huge state spaces | "Solve this planning/game tree using MCTS with UCB1 exploration." |

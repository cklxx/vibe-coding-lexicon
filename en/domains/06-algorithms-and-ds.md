# 06 · Classical Algorithms & Data Structures

> Foundation words collapse brute-force $O(N^2)$ to $O(N \log N)$. Mastery words unlock SIMD probing, branchless loops, adaptive radix trees, and succinct bitvectors pushing single-core silicon to the metal.
>
> - **🟢 Foundation Tier**: Core algorithmic paradigms and workhorse data structures
> - **🔥 Mastery Tier**: Modern CPU-friendly layouts, next-gen filters, vector disk indexes & CRDTs

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Time-Space Tradeoff & Amortized O(1)** | Spend bounded extra RAM for orders-of-magnitude faster lookups while watching resize spikes | "We have a 50MB RAM budget — pre-index this lookup to O(1) and check worst-case resize spikes." |
| **Dynamic Programming & Memoization** | Cache overlapping subproblems and compress space with rolling arrays | "Eliminate exponential recursion with bottom-up DP and rolling-array space optimization." |
| **Sliding Window & Two Pointers** | Maintain range invariants in a single linear pass ($O(N^2) \to O(N)$) | "Replace nested subarray loops with a single-pass sliding window." |
| **Binary Search on Answer** | When feasibility is monotonic, binary-search the answer value directly | "Minimize max load using binary search on the answer + greedy feasibility check." |
| **Monotonic Stack / Queue** | $O(N)$ tools for next-greater-element and sliding-window extrema | "Compute rolling min/max over K-line windows in strict $O(N)$ with a monotonic deque." |
| **Trie / Radix Tree** | Compressed prefix tree for HTTP routing, autocomplete, and prefix lookup | "Use a Radix Tree for URL routing and prefix autocomplete." |
| **Bloom Filter / HyperLogLog / Count-Min Sketch** | Probabilistic trio: block missing-key DB hits, count 100M UVs in 12KB, catch streaming heavy hitters | "Guard DB misses with a Bloom Filter, count UVs in HLL, track hot keys with Count-Min Sketch." |
| **Union-Find / Segment Tree / Fenwick Tree** | Dynamic connectivity + $O(\log N)$ point updates and dynamic range queries | "Cluster linked accounts with Union-Find; serve dynamic range sums with a Fenwick Tree." |
| **Skip List / Ring Buffer / Piece Table** | Concurrent leaderboards, zero-alloc streaming queues, and million-line text buffers | "Use a Ring Buffer for telemetry queues and a Piece Table for the large text editor." |
| **Roaring Bitmap & HNSW** | 100x faster industrial bitset intersections + millisecond vector ANN retrieval | "Use Roaring Bitmaps for inverted-index filtering and HNSW for million-vector search." |
| **Topological Sort / A* / Aho-Corasick / Myers Diff** | DAG ordering, heuristic routing, 10k-keyword single-pass match, and minimal text diffs | "Replace 10,000 regex scans with one $O(N)$ Aho-Corasick automaton." |
| **Consistent Hashing & Reservoir Sampling** | Minimal key migration on shard resize + unbiased $O(1)$-memory streaming sampling | "Partition the cache with Consistent Hashing + virtual nodes." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **SwissTable / Robin Hood Hashing** | Why Google Abseil and Rust `HashMap` crush classic chained tables: 16-byte metadata tags probed **16 slots at once in a single SSE2/NEON SIMD instruction** | "Replace pointer-heavy chained hash maps on hot paths with open-addressed SwissTable SIMD probing." |
| **SIMD Vectorization (AVX-512 / NEON / SWAR)** | SWAR (SIMD Within A Register) scans 8 bytes in parallel using pure bitwise ops — the secret behind `simdjson` parsing gigabytes/sec | "Rewrite byte scanning, escaping, and bitmap filtering using SWAR / NEON / AVX2 vectorization." |
| **Branchless Programming** | One CPU branch misprediction costs 15–20 cycles! Turning unpredictable hot `if`s into `cmov`/bitmasks speeds up random binary search and filtering 3x | "Make unpredictable hot comparisons branchless (`cmov`/masks) to eliminate branch-misprediction stalls." |
| **Cache-Oblivious / Eytzinger Layout** | BFS-ordered array layout (`Eytzinger`) or recursive van Emde Boas layout maximizes cache hits across **every memory tier automatically** without tuning constants | "Lay out static sorted lookup arrays in Eytzinger order with prefetching to supercharge binary search." |
| **ART (Adaptive Radix Tree)** | Backbone of ultra-fast in-memory DBs (DuckDB / HyPer): dynamically morphs nodes between 4/16/48/256 slots — 5x faster and leaner than red-black trees | "Use an Adaptive Radix Tree (ART) with path compression instead of a red-black tree for ordered in-memory indexes." |
| **Xor Filter / Ribbon Filter** | **Strictly outperforms Bloom Filters** for static sets: 30% smaller at the same false-positive rate with exactly 3 cache lookups per query | "Use Ribbon Filters or Xor Filters on immutable SSTables instead of classic Bloom Filters." |
| **S3-FIFO & W-TinyLFU** | SOSP breakthrough: a dead-simple 3-queue FIFO (`S3-FIFO`) beats complex LRU variants across most real workloads with zero global-lock contention | "Drop lock-heavy LRU in concurrent caches and switch to S3-FIFO or W-TinyLFU." |
| **Succinct Data Structures & Rank/Select Bitvectors** | Approaches the information-theoretic space lower bound while still answering `rank(i)` (count of 1s before `i`) in $O(1)$ time | "Compress static trees or sparse bit indexes with LOUDS + Rank/Select bitvectors to cut RAM 90%." |
| **Elias-Fano Encoding** | Compresses monotonic integer sequences (inverted index DocIDs, timestamps) by ~70% while still supporting $O(1)$ random access and fast skip-ahead | "Encode sorted DocID posting lists with Elias-Fano for compact storage + fast jump search." |
| **B-Epsilon Tree ($B^\varepsilon$-Tree)** | Hybrid miracle combining B+Tree point-read speed with LSM-level random-write throughput via internal-node message buffers | "When workloads need both high random write rate and low read amp, borrow $B^\varepsilon$-Tree buffered flushing." |
| **DiskANN (Vamana Graph) & RaBitQ** | Billions of vectors on SSD with millisecond high recall; RaBitQ provides tight theoretical error bounds for ultra-low-bit vector quantization | "When billion-scale embeddings exceed RAM, deploy DiskANN (Vamana) + RaBitQ quantization." |
| **CRDT (RGA / YATA / Fugue)** | The exact sequence CRDTs inside Figma, Yjs, and Automerge that prevent concurrent text edits from ever interleaving gibberish | "Back real-time collaborative rich text with Fugue or YATA sequence CRDTs to eliminate interleaving." |
| **Persistent Data Structures (HAMT / Path Copying)** | Edits copy only $\log_{32} N$ nodes sharing 99% of memory — giving $O(1)$ immutable snapshots, undo time-travel, and lock-free reads for free | "Store immutable state trees in a HAMT for zero-copy snapshots and lock-free concurrent readers." |
| **Suffix Automaton (SAM) & Rolling Hash** | Linear $O(N)$ time & space encoding *every* substring of a text — destroys complex substring counting and longest-common-substring tasks | "Use a Suffix Automaton or Rabin-Karp rolling hash for linear-time substring mining." |
| **Heavy-Light Decomposition (HLD)** | Decomposes any tree path into $O(\log N)$ contiguous array slices so standard segment trees handle dynamic path aggregates effortlessly | "Use Heavy-Light Decomposition for dynamic path queries across hierarchical permission/org trees." |

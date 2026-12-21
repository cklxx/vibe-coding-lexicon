# Vibe Coding Lexicon — 学好 Vibe Coding，多背词（基础组 + 高阶封神组）

**[English](README.md) | [简体中文](README.zh-CN.md)**

> **"Learn more words. You can only ask for what you can imagine."** — Inspired by [@poteto](https://x.com/poteto) & [@xQc](https://x.com/xQc)

在 AI 时代，写代码的瓶颈早已不是「你会不会实现」，而是 **「你知不知道它叫什么」**。

你跟 AI 说「跳跃手感怪怪的」，它改十轮还是玩具；
你跟 AI 说「加上 `Coyote Time`、`Input Buffering` 和 `Hitstop`」，它 30 秒就能交付商业级手感。
你再往前一步说「把 UI 改成 `Diegetic UI`，物理循环上 `Fixed Timestep`，碰撞上 `CCD`，光照切 `Reverse-Z` + `Radiance Cascades`」——**AI 瞬间从初级实习生切换成 Principal Engineer。**

**一个精准的专业词，等于把人类几十年踩坑沉淀下来的设计模式，压缩成 2 个 Token 注入模型的注意力权重。**
你的词汇量，就是你在 Vibe Coding 时代的带宽上限。

---

## 本仓库特色：双层分级 + 🥔 `@poteto` & 🎙️ `@xQc` 实战原话全收录

每个领域都严格拆分为两层，彻底告别"只有入门词不够解渴"：

- **🟢 基础组（Foundation）**：覆盖 80% 日常高性价比表达，帮外行大白话瞬间升级为标准专业术语。
- **🔥 高阶提升组（Mastery · 一词封神）**：真正让人拍案叫绝的 **Staff / Principal / PhD 级核心词汇**——如 `Vacuous Truth`、`Deterministic Simulation Testing`、`Parse Don't Validate`、`Typestate Pattern`、`Optical Alignment`、`Velocity Projection`、`Radiance Cascades`、`ReSTIR`、`Reverse-Z`、`SwissTable`、`$\mu$P`、`Muon`、`Warp Specialization`、`WiscKey`、`Metastable Failures`、`Shuffle Sharding`、`Shift Left`、`Verifier Asymmetry` 等。
- **⭐ 特别打标**：完整收录 🥔 `@poteto`（Lauren Tan / 土豆姐）和 🎙️ `@xQc` 在 X 讨论与 Twitch 直播中点燃全网的全部原话词条（`Shift Left`、`Diegetic UI`、`Vacuous Truth`、`Information Scent`、`Liveness`、`Deadlock-Free`、`Linearizability`、`Delusional Prompting`、`/no-prose`、`/in-your-own-words`、`Deslop`、`Babble Translator`、`Rage Prompting`、`Swarm`、`Find the Fun`）。

---

## 领域全景图 (11 大领域 · 14 份精细分支文档)

| # | 领域 | 🔥 高阶封神代表词预览 | 中文版 | English |
|---|---|---|---|---|
| 01 | **数学与形式化** | `Vacuous Truth` 🥔, `Conformal Prediction`, `Bisimulation`, `Little's Law`, `Hysteresis`, `Kahan Summation`, `Z3 SMT` | [ZH](domains/01-math-and-formal.md) | [EN](en/domains/01-math-and-formal.md) |
| 02 | **办公、产品与表达** | `Information Scent` 🥔, `Progressive Disclosure` 🥔, `Optical Alignment`, `Squircle`, `Doherty Threshold`, `Tesler's Law`, `Premortem`, `Chesterton's Fence` | [ZH](domains/02-office-product-and-writing.md) | [EN](en/domains/02-office-product-and-writing.md) |
| 03a | **通用软件与后端** | `Liveness vs Safety` 🥔, `Linearizability` 🥔, `Deterministic Simulation Testing`, `Parse Don't Validate`, `Typestate`, `False Sharing`, `Metamorphic Testing` | [ZH](domains/03-software-engineering/general-and-backend.md) | [EN](en/domains/03-software-engineering/general-and-backend.md) |
| 03b | **Web 前端** | `Perceived Latency` 🥔, `Optimistic UI` 🥔, `FLIP`, `View Transitions`, `scheduler.yield()`, `Speculation Rules`, `BFCache`, `Local-First Sync Engine` | [ZH](domains/03-software-engineering/web-frontend.md) | [EN](en/domains/03-software-engineering/web-frontend.md) |
| 03c | **桌面端前端** | `Vibrancy/Mica`, `Zero-Copy IOSurface`, `Sub-Frame Latency`, `Keymap Trie`, `Transactional Undo`, `AXUIElement`, `SQLite FTS5` | [ZH](domains/03-software-engineering/desktop-frontend.md) | [EN](en/domains/03-software-engineering/desktop-frontend.md) |
| 03d | **移动端前端** | `Velocity Projection`, `Interruptible Fluid Gestures`, `Concentric Squircle`, `ProMotion LTPO`, `ImageIO Downsampling`, `Thermal Throttling` | [ZH](domains/03-software-engineering/mobile-frontend.md) | [EN](en/domains/03-software-engineering/mobile-frontend.md) |
| 04 | **游戏开发** | `Diegetic UI` 🥔, `Coyote Time` 🥔, `Hitstop` 🥔, `Active Frames` 🥔, `ECS Archetype`, `CCD`, `Motion Matching`, `Rollback Netcode`, `Weenie`, `AI Director` | [ZH](domains/04-game-dev.md) | [EN](en/domains/04-game-dev.md) |
| 05 | **图形学与渲染** | `Radiance Cascades`, `ReSTIR`, `Bindless GPU-Driven`, `Visibility Buffer`, `Reverse-Z`, `Blue Noise Dithering`, `Render Graph`, `Wavefront Path Tracing` | [ZH](domains/05-computer-graphics.md) | [EN](en/domains/05-computer-graphics.md) |
| 06 | **算法与数据结构** | `SwissTable`, `SWAR / SIMD`, `Branchless`, `ART`, `Xor/Ribbon Filter`, `S3-FIFO`, `Elias-Fano`, `DiskANN + RaBitQ`, `Fugue CRDT` | [ZH](domains/06-algorithms-and-ds.md) | [EN](en/domains/06-algorithms-and-ds.md) |
| 07 | **大模型算法** | `muP`, `Muon Optimizer`, `MTP`, `NSA`, `Gated DeltaNet`, `Aux-Loss-Free MoE`, `DAPO/Dr.GRPO`, `On-Policy Distillation`, `SAE`, `Grokking` | [ZH](domains/07-llm-algorithms.md) | [EN](en/domains/07-llm-algorithms.md) |
| 08 | **推理与推理加速** | `Warp Specialization`, `Persistent Megakernel`, `TMA/WGMMA`, `SMEM Swizzling`, `QuaRot/Hadamard`, `VQ LUT-GEMV`, `Mooncake PD`, `Two-Batch Overlap`, `XGrammar` | [ZH](domains/08-inference-and-acceleration.md) | [EN](en/domains/08-inference-and-acceleration.md) |
| 09 | **大模型训练** | `DualPipe / Zero-Bubble`, `DeepEP`, `USP (Ulysses+Ring)`, `Stochastic Rounding`, `DiLoCo/MuLoCo`, `NVLS`, `In-Memory P2P Recovery`, `SDC Canary` | [ZH](domains/09-llm-training.md) | [EN](en/domains/09-llm-training.md) |
| 10 | **Infra 与存储** | `RUM Conjecture`, `WiscKey`, `NVMe FDP/ZNS`, `SPDK/DPDK`, `RoCEv2 DCQCN/PFC`, `Metastable Failures`, `Shuffle Sharding`, `LIFO Load Shedding`, `Hedged Requests` | [ZH](domains/10-infra-and-storage.md) | [EN](en/domains/10-infra-and-storage.md) |
| 11 | **Vibe Coding 元词汇** | `Shift Left` 🥔, `/in-your-own-words` 🥔, `/no-prose` 🥔, `Delusional Prompting` 🥔, `Deslop` 🥔, `Babble Translator` 🎙️, `Swarm/Arena` 🎙️, `Verifier Asymmetry`, `Ratchet Testing` | [ZH](domains/11-vibe-coding-meta.md) | [EN](en/domains/11-vibe-coding-meta.md) |

---

## 怎么用这份词库发挥 10 倍威力？

1. **人类 30 秒升维速查**：提需求前扫一眼对应领域的 **🔥 高阶提升组**，把大白话替换成 2–3 个精准术语。
2. **喂给 Agent 做「架构级审计」**：直接把对应领域的 Markdown 丢给 Claude Code / Cursor / Codex：
   > *"Read `domains/04-game-dev.md` (especially the Mastery section). Audit our prototype against these concepts, pick the top 5 highest-leverage upgrades, and implement them one vertical slice at a time."*
3. **当你的「Babble Translator」**：不知道某个体感叫什么时，把整份目录甩给 AI，让它反向匹配你脑子里的模糊感觉对应的专业术语。

欢迎提 PR 补充你用过最「一词入魂」的高阶术语！

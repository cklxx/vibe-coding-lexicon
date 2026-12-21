# Vibe Coding Lexicon — 学好 Vibe Coding，多背词

**[English](README.md) | [简体中文](README.zh-CN.md)**

> **"Learn more words. You can only ask for what you can imagine."** — Inspired by [@poteto](https://x.com/poteto) & [@xQc](https://x.com/xQc)

在 AI 时代，写代码的瓶颈早已不是"会不会实现"，而是**"你知不知道它叫什么"**。

你跟 AI 说「跳跃手感怪怪的」，它改十轮还是玩具；
你跟 AI 说「加上 `Coyote Time`、`Input Buffering` 和 `Hitstop`」，它 30 秒就能交付商业级手感。

**一个精准的专业词，等于把人类几十年踩坑沉淀下来的设计模式，压缩成 2 个 Token 注入模型的注意力权重。**
你的词汇量，就是你在 Vibe Coding 时代的带宽上限。

本仓库系统梳理了 **11 大核心领域、385+ 高杠杆术语**——从数学逻辑、办公写作、软件工程（拆分为后端架构、Web 前端、桌面端、移动端），一直到游戏开发、图形学、算法、大模型算法、推理加速、分布式训练、Infra 与存储，最后收束到 **Vibe Coding 本身的元词汇（Meta-Vocabulary）**。

---

## 领域全景图 (Domain Taxonomy)

```text
vibe-coding-lexicon/
├── README.md                              # English Edition
├── README.zh-CN.md                        # 简体中文版（当前文件）
├── domains/                               # 中文词库
│   ├── 01-math-and-formal.md              # 数学、统计、优化与形式化思维
│   ├── 02-office-product-and-writing.md   # 办公、产品、交互设计与高认知表达
│   ├── 03-software-engineering/           # 写代码 / 软件工程（按端与层次细分）
│   │   ├── README.md                      # 软件工程分支总览
│   │   ├── general-and-backend.md         # 通用软件工程、架构、后端与分布式系统
│   │   ├── web-frontend.md                # Web 前端（渲染、性能、状态、样式、A11y）
│   │   ├── desktop-frontend.md            # 桌面端前端（Electron / Tauri / Native）
│   │   └── mobile-frontend.md             # 移动端前端（iOS / Android / 跨端手感与生命周期）
│   ├── 04-game-dev.md                     # 游戏开发（手感、循环、AI、物理、联机、音频）
│   ├── 05-computer-graphics.md            # 图形学与实时渲染（管线、PBR、光追、裁剪、抗锯齿）
│   ├── 06-algorithms-and-ds.md            # 经典算法与数据结构
│   ├── 07-llm-algorithms.md               # 大模型算法（架构、预训练、后训练、RL、评测）
│   ├── 08-inference-and-acceleration.md   # 推理与推理加速（KV Cache、量化、解码、CUDA/Triton）
│   ├── 09-llm-training.md                 # 大模型训练与分布式并行（3D/5D 并行、通信、容错）
│   ├── 10-infra-and-storage.md            # Infra 与存储（存储引擎、分布式 FS、RDMA、K8s、SRE）
│   └── 11-vibe-coding-meta.md             # 终极篇：要学会 Vibe Coding，需要哪些词？
└── en/domains/                            # Complete English Edition
```

---

## 快速导航 (Quick Index)

| # | 领域 | 你会解锁什么能力 | 中文版 | English |
|---|---|---|---|---|
| 01 | **数学与形式化** | 用不变量、概率统计、数值稳定性防 AI 糊弄 | [ZH](domains/01-math-and-formal.md) | [EN](en/domains/01-math-and-formal.md) |
| 02 | **办公、产品与表达** | 消除 AI 味、拉齐业务指标、做出有审美的交互 | [ZH](domains/02-office-product-and-writing.md) | [EN](en/domains/02-office-product-and-writing.md) |
| 03a | **通用软件与后端** | 分布式一致性、并发安全、架构边界、测试体系 | [ZH](domains/03-software-engineering/general-and-backend.md) | [EN](en/domains/03-software-engineering/general-and-backend.md) |
| 03b | **Web 前端** | 渲染性能、状态管理、响应式布局、无障碍与微交互 | [ZH](domains/03-software-engineering/web-frontend.md) | [EN](en/domains/03-software-engineering/web-frontend.md) |
| 03c | **桌面端前端** | IPC、多窗口、命令面板、Local-First、系统原生集成 | [ZH](domains/03-software-engineering/desktop-frontend.md) | [EN](en/domains/03-software-engineering/desktop-frontend.md) |
| 03d | **移动端前端** | 触控手势、安全区、震动反馈、离线优先与生命周期 | [ZH](domains/03-software-engineering/mobile-frontend.md) | [EN](en/domains/03-software-engineering/mobile-frontend.md) |
| 04 | **游戏开发** | 从「AI 玩具」跃迁到「商业级手感与联机体验」 | [ZH](domains/04-game-dev.md) | [EN](en/domains/04-game-dev.md) |
| 05 | **图形学与渲染** | PBR 材质、阴影光追、GPU 裁剪、后处理与抗锯齿 | [ZH](domains/05-computer-graphics.md) | [EN](en/domains/05-computer-graphics.md) |
| 06 | **算法与数据结构** | 精准选型数据结构与算法策略，避免暴力 $O(N^2)$ | [ZH](domains/06-algorithms-and-ds.md) | [EN](en/domains/06-algorithms-and-ds.md) |
| 07 | **大模型算法** | 注意力机制、Scaling Law、RLHF/GRPO/RLVR、评测 | [ZH](domains/07-llm-algorithms.md) | [EN](en/domains/07-llm-algorithms.md) |
| 08 | **推理与推理加速** | Roofline 分析、KV Cache、量化、投机解码、算子融合 | [ZH](domains/08-inference-and-acceleration.md) | [EN](en/domains/08-inference-and-acceleration.md) |
| 09 | **大模型训练** | ZeRO/FSDP、TP/PP/CP/EP 并行、MFU、通信掩盖与容错 | [ZH](domains/09-llm-training.md) | [EN](en/domains/09-llm-training.md) |
| 10 | **Infra 与存储** | LSM/B+Tree、NVMe/RDMA、对象存储、冷热分层与 SRE | [ZH](domains/10-infra-and-storage.md) | [EN](en/domains/10-infra-and-storage.md) |
| 11 | **Vibe Coding 元词汇** | **驾驭 AI 本身的语言**：上下文、护栏、去味、实证验收 | [ZH](domains/11-vibe-coding-meta.md) | [EN](en/domains/11-vibe-coding-meta.md) |

---

## 怎么用这份词库？(How to Use)

1. **人类速查（提高提问分辨率）**：在让 AI 做某件事之前，花 30 秒扫一眼对应领域的词表，把脑子里的模糊感受替换成 2–3 个精准术语。
2. **喂给 Agent 当「反模糊词典」**：在做设计评审前，把对应领域文件丢给 Claude Code / Cursor / Codex，并告诉它：
   > *"Read `domains/04-game-dev.md`. Audit our current prototype against these concepts, list the top 5 missing high-leverage improvements, and propose concrete implementation plans."*
3. **建立你的「去味检查单」**：结合 [11-vibe-coding-meta.md](domains/11-vibe-coding-meta.md)，把自然语言偏好沉淀成确定性的 Lint、类型约束与自动化评测（Deterministic Gates）。

---

## 致谢与灵感 (Inspiration)

- **[@poteto](https://x.com/poteto)**（Lauren Tan）关于 *"Learn more words. You can only ask for what you can imagine"*、*Delusional Prompting*、*In-your-own-words* 与 *Deslop* 的工程哲学。
- **[@xQc](https://x.com/xQc)** 用最真实的零基础直播 Vibe Coding 体验，让整个社区直观看到：**在 AI 时代，表达的分辨率就是生产力的天花板。**

欢迎提 PR 补充各领域你用过最管用的「一词入魂」术语。

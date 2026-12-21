# Vibe Coding Lexicon — Learn More Words

**[English](README.md) | [简体中文](README.zh-CN.md)**

> **"Learn more words. You can only ask for what you can imagine."** — Inspired by [@poteto](https://x.com/poteto) & [@xQc](https://x.com/xQc)

In the age of AI, the bottleneck is no longer *"can you implement it?"* — it is ***"do you know what it's called?"***

Tell an LLM: *"The jump feels weird and combat has no punch."* It will burn 10 rounds guessing and still hand you a toy.  
Tell an LLM: *"Add `Coyote Time`, `Input Buffering`, and `Hitstop`."* It ships studio-grade game feel in 30 seconds.

**A single precise term compresses decades of engineering wisdom into 2 tokens and lights up the exact weights inside the model.**  
Your vocabulary is your bandwidth in the age of Vibe Coding.

This repository is a structured, cross-domain lexicon covering **11 core domains** and **385+ high-leverage terms** — from math & formal methods, office/product/UX, and software engineering (split cleanly into backend, Web, desktop, and mobile) to game dev, computer graphics, algorithms, LLM algorithms, inference acceleration, distributed training, infra/storage, and finally **the meta-vocabulary of Vibe Coding itself**.

---

## Domain Taxonomy

```text
vibe-coding-lexicon/
├── README.md                                 # English (this file)
├── README.zh-CN.md                           # 简体中文总览
├── en/domains/                               # Complete English Lexicon
│   ├── 01-math-and-formal.md                 # Math, Statistics, Optimization & Formal Methods
│   ├── 02-office-product-and-writing.md      # Office, Analytics, Product, UX & Writing
│   ├── 03-software-engineering/              # Software Engineering (branched by platform)
│   │   ├── README.md
│   │   ├── general-and-backend.md            # General SWE, Architecture, Concurrency & Backend
│   │   ├── web-frontend.md                   # Web Frontend (Rendering, State, Perf, A11y)
│   │   ├── desktop-frontend.md               # Desktop Frontend (Electron / Tauri / Native)
│   │   └── mobile-frontend.md                # Mobile Frontend (iOS / Android / Touch & Lifecycle)
│   ├── 04-game-dev.md                        # Game Dev (Game Feel, Loop, Physics, AI, Netcode)
│   ├── 05-computer-graphics.md               # Computer Graphics & Real-Time Rendering
│   ├── 06-algorithms-and-ds.md               # Classical Algorithms & Data Structures
│   ├── 07-llm-algorithms.md                  # LLM Algorithms (Arch, Pre-training, RL, Evals)
│   ├── 08-inference-and-acceleration.md      # Inference & Inference Acceleration (KV, Quant, Kernels)
│   ├── 09-llm-training.md                    # Distributed LLM Training (3D/5D Parallel, MFU, Fault Tolerance)
│   ├── 10-infra-and-storage.md               # Infra, Storage Engines, Distributed FS, RDMA & SRE
│   └── 11-vibe-coding-meta.md                # Finale: What Words Do You Need to Master Vibe Coding?
└── domains/                                  # 完整中文双语词库 (Chinese Edition)
```

---

## Quick Index

| # | Domain | What It Unlocks | English | 中文 |
|---|---|---|---|---|
| 01 | **Math & Formal Methods** | Invariants, tail latency, numerical stability — stop AI from hand-waving | [EN](en/domains/01-math-and-formal.md) | [ZH](domains/01-math-and-formal.md) |
| 02 | **Office, Product & Writing** | Kill AI slop, sharpen business metrics, design intuitive UX | [EN](en/domains/02-office-product-and-writing.md) | [ZH](domains/02-office-product-and-writing.md) |
| 03a | **General SWE & Backend** | Distributed consistency, concurrency safety, architecture & testing | [EN](en/domains/03-software-engineering/general-and-backend.md) | [ZH](domains/03-software-engineering/general-and-backend.md) |
| 03b | **Web Frontend** | Rendering pipeline, Core Web Vitals, state, CSS & accessibility | [EN](en/domains/03-software-engineering/web-frontend.md) | [ZH](domains/03-software-engineering/web-frontend.md) |
| 03c | **Desktop Frontend** | IPC, command palettes, multi-window sync, local-first & OS integration | [EN](en/domains/03-software-engineering/desktop-frontend.md) | [ZH](domains/03-software-engineering/desktop-frontend.md) |
| 03d | **Mobile Frontend** | Safe areas, thumb zones, gestures, haptics, lifecycle & offline-first | [EN](en/domains/03-software-engineering/mobile-frontend.md) | [ZH](domains/03-software-engineering/mobile-frontend.md) |
| 04 | **Game Development** | Jump from "weekend toy" to commercial-grade game feel & netcode | [EN](en/domains/04-game-dev.md) | [ZH](domains/04-game-dev.md) |
| 05 | **Computer Graphics** | PBR, GI, shadows, culling, post-processing & anti-aliasing | [EN](en/domains/05-computer-graphics.md) | [ZH](domains/05-computer-graphics.md) |
| 06 | **Algorithms & DS** | Pick the right data structure instead of brute-force $O(N^2)$ | [EN](en/domains/06-algorithms-and-ds.md) | [ZH](domains/06-algorithms-and-ds.md) |
| 07 | **LLM Algorithms** | Attention variants, Scaling Laws, RLVR/GRPO, distillation & evals | [EN](en/domains/07-llm-algorithms.md) | [ZH](domains/07-llm-algorithms.md) |
| 08 | **Inference & Acceleration** | Roofline bottlenecks, KV cache, quantization, speculative decoding & kernels | [EN](en/domains/08-inference-and-acceleration.md) | [ZH](domains/08-inference-and-acceleration.md) |
| 09 | **LLM Training** | ZeRO/FSDP, TP/PP/CP/EP, MFU, comm overlap & cluster fault tolerance | [EN](en/domains/09-llm-training.md) | [ZH](domains/09-llm-training.md) |
| 10 | **Infra & Storage** | LSM/B+Tree, WAL, `io_uring`, S3 vs POSIX, EC, GDS/RDMA & SRE | [EN](en/domains/10-infra-and-storage.md) | [ZH](domains/10-infra-and-storage.md) |
| 11 | **Vibe Coding Meta-Vocab** | **The language of steering AI itself**: context, harness, deslop & evals | [EN](en/domains/11-vibe-coding-meta.md) | [ZH](domains/11-vibe-coding-meta.md) |

---

## How to Use This Repo

1. **Human Cheat Sheet**: Before prompting an LLM in an unfamiliar domain, skim that domain's table for 30 seconds and replace vague adjectives with 2–3 exact terms.
2. **Feed It to Your Coding Agent**: Hand a domain file directly to Claude Code, Cursor, or Codex and say:
   > *"Read `en/domains/04-game-dev.md`. Audit our current prototype against these concepts, list the top 5 missing high-leverage improvements, and propose a concrete plan."*
3. **Turn Taste Into Deterministic Gates**: Use [11-vibe-coding-meta.md](en/domains/11-vibe-coding-meta.md) to move recurring rules out of prose prompts and into types, linters, tests, and benchmarks.

---

## Inspiration

- **[@poteto](https://x.com/poteto)** (Lauren Tan) — *"Learn more words. You can only ask for what you can imagine"*, *Delusional Prompting*, *in-your-own-words*, and *deslop*.
- **[@xQc](https://x.com/xQc)** — whose unfiltered live vibe-coding streams showed the entire internet why prompt resolution is the true ceiling of AI productivity.

PRs welcome for high-leverage terms that consistently unlock better results.

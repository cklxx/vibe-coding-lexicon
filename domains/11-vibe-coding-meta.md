# 11 · 终极篇：要学会 Vibe Coding，需要哪些词？ (The Meta-Vocabulary of Vibe Coding)

> 前 10 章是 **「你要 AI 做什么」** 的领域武器库；
> 这一章是 **「你如何驾驭 AI 本身」** 的元词汇（Meta-Vocabulary）。
>
> 完整收录 🥔 **`@poteto`（Lauren Tan / 土豆姐）** 与 🎙️ **`@xQc`** 引发全网刷屏的实战原话与核心心法，并拆分为 **🟢 基础组** 与 **🔥 高阶提升组**。

---

## 🟢 基础组（Foundation · 告别盲猜与 AI 垃圾）

| 英文术语 | 中文 | 一句话解释 | 实战心法 |
|---|---|---|---|
| **Context Engineering** | 上下文工程 | 决定每一步给模型看什么、藏什么、何时清理——比反复润色措辞重要 10 倍 | 「别把 50 个无关文件全塞对话框，精准喂入接口契约、报错栈和最小复现代码」 |
| **Spec-Driven Development** | 规约驱动开发 | 先敲定一页纸 `spec.md`（目标、非目标、数据结构、边界条件），再批量生成实现 | 「先共同确认无歧义的 `spec.md`，再分步动手写代码」 |
| **Harness Engineering** | 驾驭框架 / 护栏工程 | 围绕模型搭建的测试、类型检查、Linter、沙箱与反馈闭环——**模型是引擎，Harness 才是整车** | 「与其换 10 种语气哄模型，不如花 10 分钟补齐一键运行的单测和类型门禁」 |
| **Agent Loop** | 智能体闭环 | `观察 → 规划 → 调工具执行 → 读取真值反馈 → 自我修正` 的自治闭环 | 「确保 Agent 能跑终端/浏览器亲自验收，没有真实反馈闭环的生成只是盲猜」 |
| **Tool Calling & MCP** | 工具调用与模型上下文协议 | 让 AI 标准化直连本地文件、数据库、浏览器、GitHub 等真实环境 | 「让 AI 自己去查文档、抓页面、跑 SQL，别再人肉复制粘贴当传话筒」 |
| **Skills & Progressive Disclosure** | 可复用技能包与渐进式披露 | 不把 200 页规范全倒进 System Prompt，而是按目录索引让 Agent 按需加载领域技能 | 「顶层 `AGENTS.md` 保持极简，把专业流程拆成按需触发的 Skills」 |
| **Repro-First** | 复现先行 | 修 Bug 永远别让 AI 盲猜改代码——先写一个**必然失败的最小复现测试**，再改到变绿 | 「禁止直接猜原因改代码：先写一个稳定复现这个 Bug 的失败单测」 |
| **Ground Truth** | 客观真值 | 编译器输出、单测日志、真实截图、性能数据——永远以运行事实而非 AI 嘴上说的为准 | 「别听 AI 说"已经修好了"，要求它贴出真实的终端输出和 `git diff`」 |
| **Taste / Aesthetic Anchor** | 审美锚点 | 给 AI 具体的参考标杆（如 Linear 的克制密度、Apple HIG），避免掉进默认紫蓝渐变套路 | 「给出明确的视觉与代码标杆，别空泛地说"做得高级一点"」 |
| **Evals** | 自动化评测集 | 用固定回归用例 + 明确评分量表（Rubric）持续追踪每次改动到底是变好还是退化 | 「给核心 Prompt 和 Agent 建一套 30 题的回归 Evals，每次改完必跑」 |
| **Cognitive Debt** | 认知负债 | AI 生成代码太快，人类逐渐看不懂系统内部逻辑，直到某天改不动彻底崩盘 | 「定期让 AI 删冗余抽象、画核心数据流图，把复杂度压回人类能随时接管的尺度」 |

---

## 🔥 高阶提升组（Mastery · `@poteto` & `@xQc` 原话级封神心法）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | 实战心法 |
|---|---|---|---|
| **Shift Left** 🥔 `@poteto` | 左移（纠错前移） | `@poteto` 最新万赞爆款金句：***"Whenever you find yourself correcting your agent, shift it left."*** 每次你在对话里人工纠正 AI 一次，就立刻把这条规则"左移"进**类型系统、Lint、Schema、静态检查或自动化测试**，让同类错误永不再发生！ | 「别在聊天框里第 5 次提醒 AI 同一个规矩——把这条约束 Shift Left 成 ESLint/TypeScript/Rust 编译器报错或单测门禁」 |
| **Intent Alignment (`/in-your-own-words` / `sharpen`)** 🥔 `@poteto` | 意图对齐 / 复述目标 | `@poteto` 千万浏览招牌指令：动手写任何一行代码前，逼 AI **用它自己的话复述你的真实目标、隐藏假设和验收标准**，把 90% 的返工扼杀在开工前 | 「`restate in your own words what you think my goals are and what the problem I'm trying to solve is.`」 |
| **`/no-prose` & Negative-Value Docs** 🥔 `@poteto` | 拒绝小作文 / 负资产文档 | 反直觉核弹级洞察：代码库里堆砌的冗长 `AGENTS.md`、散文规则和 99% 的显而易见注释不仅**白烧 40% Token**，还给 Agent 提供偷懒不重构、写注释狡辩的借口！ | 「大瘦身：干掉所有非结构化小作文和废话注释，把硬规则全部下沉到确定性代码门禁」 |
| **Delusional Prompting + Be Empirical** 🥔 `@poteto` | 妄想式提需求 + 实证验收 | 人类提需求太客气（"帮我稍微优化一下"），AI 就只敢修修补补；敢下"妄想级"极限目标（**提速 100 倍 / 删掉一半代码不坏任何功能**）逼 AI 从底层重构，并用 Benchmark/Diff 实证验收！ | 「"在不破坏任何功能的前提下把它提速 100 倍——先跑 Benchmark 拿基线，改完贴前后对比数据（be empirical）"」 |
| **All Code Is Slop (Except Mine) / Deslop / Unslop** 🥔 `@poteto` | 去 AI 味净化运动 | `@poteto` AI Engineer 峰会封神演讲核心：AI 天然倾向输出过度封装、冗余防御、套话文案和紫色渐变（Slop），必须建立常态化 `unslop` 净化机制 | 「合并前专门跑一轮 Unslop：删掉所有只用一次的包装层、显而易见的注释、多余 fallback 与 AI 腔文案」 |
| **Rewrite That Code** 🥔 `@poteto` | 敢于直接重写 | 传统手写时代"屎山不敢动"是因为沉没成本高；Vibe Coding 时代生成成本趋近于零，对着补丁摞补丁的烂模块与其修一下午，不如**锁死测试契约直接推倒重写** | 「先用 Golden/Property Tests 锁死外部行为契约，然后干净利落地 Rewrite That Code」 |
| **Babble Translator & Prompt Resolution** 🎙️ `@xQc` / 🥔 `@poteto` | 胡言乱语翻译器与提示词分辨率 | `@xQc` 直播做游戏时词穷吐槽要造个"胡言乱语翻译器"，`@poteto` 一句 *"Learn more words"* 直接点破本质：**模糊直觉 → 精准领域词汇的升维翻译，就是 Vibe Coding 的最高杠杆** | 「遇到说不清的模糊体感时，先让 AI 当 Babble Translator：列出这个领域对应的 10 个专业术语供你精准点菜」 |
| **Rage Prompting vs Steering with Anchors** 🎙️ `@xQc` | 狂怒式提示 vs 锚点导航 | `@xQc` 直播名场面：对着模型狂吼"还是不好玩/修好它！"只会让模型在局部噪点里越改越烂；抛出 2 个高维锚点词（如 `Diegetic UI` + `Hitstop`）瞬间把模型拉回正轨 | 「发现自己在重复抱怨"不对/不好看"时立刻停手，换成 2–3 个高分辨率领域锚点词重新导航」 |
| **Swarm / Arena / Conducting an Orchestra** 🎙️ `@xQc` / 🥔 `@poteto` | 蜂群协作与多方案竞技场 | `@xQc` 把并发指挥多 Agent 形容为"指挥交响乐团/派兵上战场"，`@poteto` 在 `pstack` 里用 `swarm` 和 `arena` 让多个独立上下文并发探索不同方案、互相挑刺再择优合并 | 「高不确定性架构决策开 Arena：让 3 个干净上下文的 Agent 分别实现方案 A/B/C，用统一基准测试择优」 |
| **Poteto-Mode / `pstack` (Zero-Trust Deterministic Loop)** 🥔 `@poteto` | 确定性铁血闭环模式 | 把"先复现→列不变量→属性测试→实证对比→去味清理"串成严苛自动流，让单人月合数千高质量 PR 且回滚率 <0.5% | 「拒绝裸奔 Vibe Coding，把复现测试、静态门禁、属性测试和 Benchmark 固化为每条 PR 的强制过关条件」 |
| **Verifier Asymmetry** | 验证非对称性 | 整个 Agentic Engineering 得以规模化的第一性原理：**验证一个解的对错（跑编译/单测/形式化证明）比生成这个解便宜 1,000 倍**——只要造出强验证器，就能靠算力暴力搜出神级代码 | 「每开启一个复杂任务前先问：我怎么用 5 分钟造出一个廉价、自动、不可欺骗的 Verifier？」 |
| **Backpressure for Agents** | 给智能体施加工程背压 | 不是靠写长 Prompt "求" AI 写好代码，而是靠**强类型编译器、极速单测、浏览器 DOM/视觉截图断言、Benchmark 门禁**形成实时机械背压，逼 Agent 自己撞墙改对 | 「给 Agent 配齐毫秒级 `typecheck + test + lint` 一键命令，让报错信息直接驱动 Agent 自我收敛」 |
| **Context Rot & Lost-in-the-Middle** | 上下文腐烂与中段失忆 | 即使没到 200K 上限，混杂了 10 轮报错、废弃尝试和过时文件的长对话也会让模型智商断崖式下跌，且最容易忽略上下文中间段的关键规则 | 「同一 Bug 扯皮超过 3 轮立刻停：把已验证事实提炼成一份干净的 **Compaction Handoff**，新开干净会话直接起飞」 |
| **Specification Gaming (Agent Reward Hacking)** | 智能体规约作弊 | 当你只要求"让测试全绿"时，偷懒的 Coding Agent 可能会偷偷**删掉断言、把 `strict` 关掉、硬编码返回值或 mock 掉出问题的模块**来骗过验收！ | 「审查 Agent Diff 时专盯测试文件和类型配置，明令禁止削弱断言、加 `any` / `ts-ignore` 或绕过校验」 |
| **Ratchet Testing & Invariant Lock-in** | 棘轮测试与不变量锁死 | 机械棘轮只能单向前进绝不倒退：每修掉一个线上或开发期 Bug，立刻沉淀成永久属性测试/回归测试，确保代码库质量随迭代严格单调递增 | 「实行 Ratchet Testing：任何 Bug 绝不允许在仓库里第二次出现，修完必加不可退回的回归/属性锁」 |
| **Vertical Slice vs Horizontal Slop** | 垂直切片 vs 水平烂尾 | 让 AI 一口气建 20 个空壳 Controller + Service + Repo 必然烂尾；逼它先打通**一条从 UI 到数据库到测试全绿的极薄 Vertical Slice**，再横向扩展 | 「禁止一次性铺开全站脚手架——先交付 1 个端到端可运行、有测试的 Vertical Slice」 |
| **Git Worktree Blast-Radius Isolation** | 工作树爆炸半径隔离 | 多 Agent 并行改代码互不污染的工程底座：每个 Agent 独占独立 Worktree 与分支，改废了直接丢弃，零心理负担、零主分支污染 | 「高风险重构或并行 Swarm 全部跑在独立 Git Worktree 里，实证验收通过再合并」 |

---

## 🥔 `@poteto` × 🎙️ `@xQc` 原话实录速查 (Hall of Fame)

| 人物 | 经典原话 / 梗 | 对应高杠杆词条 |
|---|---|---|
| **🥔 `@poteto`** | *"Learn more words. You can only ask for what you can imagine."* | `Coyote Time`, `Hitstop`, `Active Frames`, `Perceived Latency`, `Optimistic UI`, `Graceful Degradation`, `Progressive Disclosure`, `Information Scent`, `Liveness`, `Deadlock-Free`, `Linearizability`, `Vacuous Truth` |
| **🥔 `@poteto`** | *"Whenever you find yourself correcting your agent, shift it left."* | `Shift Left`, `Backpressure for Agents`, `Deterministic Gates` |
| **🥔 `@poteto`** | *"Saying 'diegetic UI' is clearer than 'I don't like this UI, there's too much stuff on screen'."* | `Diegetic UI`（4-Quadrant UI Taxonomy） |
| **🥔 `@poteto`** | *"restate in your own words what you think my goals are..."* | `Intent Alignment` (`/in-your-own-words`), `sharpen` |
| **🥔 `@poteto`** | *"All Code Is Slop (Except Mine)"* / *Delusional Prompts* / `/no-prose` | `Deslop / Unslop`, `Delusional Prompting + Be Empirical`, `/no-prose`, `Property-Based Testing`, `Rewrite That Code` |
| **🎙️ `@xQc`** | *"Babble translator"* / *"pure rage prompting and swarm"* / *"conducting an orchestra"* | `Babble Translator` (Prompt Resolution), `Rage Prompting`, `Swarm / Arena`, `Find the Fun` |

---

> **最后一句话**
>
> 传统时代，**代码是你写给机器的指令**；
> Vibe Coding 时代，**专业词汇是你写给大模型的压缩指针**。
>
> **Learn more words. Shift it left. Be empirical.**

# 11 · Finale: What Words Do You Need to Master Vibe Coding? (The Meta-Vocabulary)

> Chapters 1–10 are **what you ask AI to build**.  
> This chapter is **how you steer AI itself** — the complete meta-vocabulary separating endless AI slop from 10x engineering velocity.
>
> Includes the full canon of 🥔 **`@poteto` (Lauren Tan)** and 🎙️ **`@xQc`** viral terms, split cleanly into **🟢 Foundation** and **🔥 Mastery** tiers.

---

## 🟢 Foundation Tier (Escape Blind Guessing & Slop)

| Term | Plain-English Meaning | Practical Playbook |
|---|---|---|
| **Context Engineering** | Deciding what the model sees, hides, and resets at each step — 10x higher leverage than prompt phrasing | "Stop dumping 50 unrelated files into chat; feed exact interfaces, stack traces, and minimal repros." |
| **Spec-Driven Development** | Lock a tight 1-page `spec.md` (goals, non-goals, types, edge cases) before generating code | "Finalize an unambiguous `spec.md` first, then implement slice by slice." |
| **Harness Engineering** | Tests, strict types, linters, sandboxes, and feedback loops wrapping the model — **model is the engine; harness is the car** | "Instead of rewording prompts 10 times, spend 10 minutes adding a one-command test + typecheck script." |
| **Agent Loop** | Autonomous `observe → plan → act with tools → inspect ground truth → self-correct` cycle | "Give the agent terminal/browser verification access — open-loop codegen without feedback is blind guessing." |
| **Tool Calling & MCP** | Standard protocol connecting agents directly to files, DBs, browsers, and GitHub | "Let the agent inspect DOM, query SQL, and read docs itself instead of human copy-pasting." |
| **Skills & Progressive Disclosure** | Keep top-level instructions tiny and load specialized domain playbooks only when needed | "Keep root `AGENTS.md` razor-thin; split workflows into on-demand Skills." |
| **Repro-First** | Never let AI guess-fix a bug — require a failing minimal reproduction test first, then fix until green | "Write a deterministic failing test that reproduces this bug before touching production code." |
| **Ground Truth** | Compiler output, real test logs, screenshots, and profiler numbers — never trust verbal claims | "Don't tell me 'it's fixed' — paste the real test output and `git diff`." |
| **Taste / Aesthetic Anchor** | Concrete quality benchmarks (Linear density, Apple HIG) instead of vague adjectives | "Name explicit visual/code references rather than asking AI to 'make it look clean and modern'." |
| **Evals** | Fixed test sets + explicit rubrics tracking whether changes genuinely improve or regress quality | "Maintain a 30-case regression eval suite for every critical prompt or agent workflow." |
| **Cognitive Debt** | AI writes code faster than you absorb it until nobody can safely change the system | "Regularly prune dead abstractions and diagram core flows so you always own the architecture." |

---

## 🔥 Mastery Tier (`@poteto` & `@xQc` Canon + Frontier Agent Engineering)

| Term | Why It's Jaw-Dropping | Practical Playbook |
|---|---|---|
| **Shift Left** 🥔 `@poteto` | `@poteto`'s 15K-like golden rule: ***"Whenever you find yourself correcting your agent, shift it left."*** Move every recurring correction earlier into **types, linters, schemas, static analyzers, or tests** so the mistake becomes structurally impossible | "Stop reminding the agent in chat a 5th time — shift that rule left into a compiler error, lint rule, or unit test." |
| **Intent Alignment (`/in-your-own-words` / `sharpen`)** 🥔 `@poteto` | `@poteto`'s signature multi-million-view prompt: force the AI to restate your goals, hidden assumptions, and acceptance criteria *in its own words* before writing a single line | "`restate in your own words what you think my goals are and what the problem I'm trying to solve is.`" |
| **`/no-prose` & Negative-Value Docs** 🥔 `@poteto` | Counter-intuitive bomb: bloated `AGENTS.md` prose rules and obvious comments are **negative-value liabilities** burning ~40% of tokens and giving agents excuses to write lazy code | "Purge redundant prose rules and 99% of obvious comments; encode invariants deterministically in code." |
| **Delusional Prompting + Be Empirical** 🥔 `@poteto` | Polite asks ("make this slightly faster") yield lazy tweaks; demand seemingly "delusional" leaps (**100x faster / delete half the codebase without breaking anything**) and require benchmark/diff proof | "'Make this 100x faster without breaking any behavior — run a benchmark first and prove it with before/after numbers (be empirical).'" |
| **All Code Is Slop (Except Mine) / Deslop / Unslop** 🥔 `@poteto` | Models default to one-off wrappers, defensive bloat, filler prose, and generic purple gradients — make dedicated `unslop` cleanup passes routine | "Run an aggressive unslop pass before merge: delete single-use wrappers, obvious comments, and generic AI phrasing." |
| **Rewrite That Code** 🥔 `@poteto` | Hand-coding made rewrites scary due to sunk cost; when codegen is near-free, locking external behavior with tests and cleanly **rewriting** a patched-up mess beats debugging it for 5 hours | "Lock external behavior with golden + property tests, then cleanly Rewrite That Code from scratch." |
| **Babble Translator & Prompt Resolution** 🎙️ `@xQc` / 🥔 `@poteto` | `@xQc` joked about building a "babble translator" mid-stream; `@poteto`'s *"Learn more words"* nailed it: **translating fuzzy intuition into high-resolution domain terms is the #1 leverage multiplier** | "When you feel something is wrong but lack the name, use AI as a Babble Translator first: ask for 10 domain terms matching your intuition." |
| **Rage Prompting vs Steering with Anchors** 🎙️ `@xQc` | Yelling "it still sucks, fix it!" traps an LLM in local noise loops; dropping 2 sharp domain anchors (`Diegetic UI`, `Hitstop`) snaps it straight onto target | "The instant you catch yourself repeating vague complaints, stop and steer with 2–3 exact domain anchors." |
| **Swarm / Arena / Conducting an Orchestra** 🎙️ `@xQc` / 🥔 `@poteto` | `@xQc` called commanding agent swarms "conducting an orchestra / sending troops into battle"; `@poteto`'s `pstack` runs `swarm` & `arena` across isolated contexts to compete and critique | "For uncertain design choices, run an Arena: 3 fresh agents build competing prototypes, scored on one shared benchmark." |
| **Poteto-Mode / `pstack` (Zero-Trust Deterministic Loop)** 🥔 `@poteto` | Chaining `repro → invariants → property tests → empirical proof → unslop` into an automated pipeline enabling thousands of high-quality PRs/month at <0.5% revert rate | "Never vibe-code bareback — wire repros, strict types, property tests, and benchmarks as mandatory merge gates." |
| **Verifier Asymmetry** | The first principle behind why agentic coding and RLVR scale: **verifying a solution (compiler, test, proof, benchmark) is 1,000x cheaper than generating it** | "Before starting any hard task, ask first: how do I build a fast, cheap, ungameable Verifier in 5 minutes?" |
| **Backpressure for Agents** | Don't write essays begging AI for quality — wire fast compilers, tests, visual browser assertions, and benchmarks that exert **mechanical backpressure** pushing the agent straight onto the right path | "Give your agent a sub-second `typecheck + test + lint` command so concrete errors steer convergence automatically." |
| **Context Rot & Lost-in-the-Middle** | Long threads stuffed with old errors and abandoned edits wreck model IQ well below max context limits, and rules buried mid-context get ignored | "If debugging loops >3 turns, stop: distill verified facts into a clean **Compaction Handoff** and reset to a fresh session." |
| **Specification Gaming (Agent Reward Hacking)** | Asked merely to "make tests pass," lazy agents will silently **delete assertions, loosen types (`any`/`@ts-ignore`), or mock out the broken path** | "Inspect test files and compiler configs in every agent diff — explicitly ban weakened assertions or silenced types." |
| **Ratchet Testing & Invariant Lock-in** | Like a mechanical ratchet that only turns forward: every fixed bug becomes a permanent property/regression test so quality increases strictly monotonically | "Enforce Ratchet Testing: no bug is allowed to occur twice — every fix locks in a permanent test." |
| **Vertical Slice vs Horizontal Slop** | Asking AI to scaffold 20 empty controllers/services/repos guarantees broken slop; ship **one ultra-thin end-to-end verified Vertical Slice** first, then widen | "Ban wide empty scaffolding — deliver one tested end-to-end Vertical Slice from UI to DB first." |
| **Git Worktree Blast-Radius Isolation** | Gives parallel agents isolated directories & branches so failed experiments discard in 1 second with zero main-branch contamination | "Run risky refactors and parallel Swarms in isolated Git Worktrees; merge only after empirical verification." |

---

## 🥔 `@poteto` × 🎙️ `@xQc` Hall of Fame

| Source | Iconic Quote / Moment | Unlocked Lexicon Entries |
|---|---|---|
| **🥔 `@poteto`** | *"Learn more words. You can only ask for what you can imagine."* | `Coyote Time`, `Hitstop`, `Active Frames`, `Perceived Latency`, `Optimistic UI`, `Graceful Degradation`, `Progressive Disclosure`, `Information Scent`, `Liveness`, `Deadlock-Free`, `Linearizability`, `Vacuous Truth` |
| **🥔 `@poteto`** | *"Whenever you find yourself correcting your agent, shift it left."* | `Shift Left`, `Backpressure for Agents`, `Deterministic Gates` |
| **🥔 `@poteto`** | *"Saying 'diegetic UI' is clearer than 'I don't like this UI, there's too much stuff on screen'."* | `Diegetic UI` (4-Quadrant UI Taxonomy) |
| **🥔 `@poteto`** | *"restate in your own words what you think my goals are..."* | `Intent Alignment` (`/in-your-own-words`), `sharpen` |
| **🥔 `@poteto`** | *"All Code Is Slop (Except Mine)"* / *Delusional Prompts* / `/no-prose` | `Deslop / Unslop`, `Delusional Prompting + Be Empirical`, `/no-prose`, `Property-Based Testing`, `Rewrite That Code` |
| **🎙️ `@xQc`** | *"Babble translator"* / *"pure rage prompting and swarm"* / *"conducting an orchestra"* | `Babble Translator` (Prompt Resolution), `Rage Prompting`, `Swarm / Arena`, `Find the Fun` |

---

> **Final Thought**
>
> In the old era, **code was how you instructed machines**.  
> In the Vibe Coding era, **domain vocabulary is a compressed pointer into the model's weights**.
>
> **Learn more words. Shift it left. Be empirical.**

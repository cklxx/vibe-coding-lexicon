# 11 · Finale: What Words Do You Need to Master Vibe Coding? (The Meta-Vocabulary)

> Chapters 1–10 are **what you ask AI to build**.  
> This chapter is **how you steer AI itself** — the meta-vocabulary separating endless AI slop from 10x engineering velocity.

---

## 1. Intent Alignment & Context Engineering

| Term | Plain-English Meaning | Practical Playbook |
|---|---|---|
| **Context Engineering** | Deciding what the model sees, what stays hidden, and when to reset — 10x more important than prompt phrasing | "Stop dumping 50 unrelated files into chat; feed exact contracts, stack traces, and minimal repros." |
| **Intent Alignment (`in-your-own-words`)** | Making the AI restate your goals, constraints, and acceptance criteria *before* writing code (`@poteto` signature) | "Before touching code, restate in your own words what problem I'm solving and what 'done' looks like." |
| **Spec-Driven Development** | Agree on a tight 1-page spec (goals, non-goals, types, edge cases) before generating implementation | "Let's finalize `spec.md` with zero ambiguity first, then implement step by step." |
| **Progressive Disclosure** | Keep top-level instructions tiny and let the agent load deep domain skills/docs only when relevant | "Keep root `AGENTS.md` razor-thin; split specialized workflows into on-demand skills." |
| **Signal-to-Noise / No-Prose** | Bloated prose rules and obvious comments are negative-value liabilities burning tokens and encouraging laziness | "Delete redundant prose docs; move every enforceable rule into types, linters, and assertions." |
| **Ground Truth** | Compiler output, test logs, real screenshots, and profiler numbers — never trust an LLM's verbal claim | "Don't tell me 'it's fixed' — paste the real test output and `git diff`." |
| **Taste / Aesthetic Anchor** | Concrete quality references (e.g., Linear density, Apple HIG) instead of vague adjectives | "Name explicit visual/code references instead of asking AI to 'make it look modern and clean'." |
| **Cognitive Debt** | AI generates code faster than you can understand it until one day nobody can safely change the system | "Regularly ask AI to prune dead abstractions and diagram core flows so you always own the architecture." |

---

## 2. Orchestration, Harness & Multi-Agent Workflows

| Term | Plain-English Meaning | Practical Playbook |
|---|---|---|
| **Harness Engineering** | The tests, types, sandboxes, linters, and feedback loops wrapping the model — **the model is the engine; the harness is the car** | "Instead of rewording your prompt 10 times, spend 10 minutes adding a one-command test & typecheck script." |
| **Agent Loop** | Autonomous `observe → plan → act with tools → inspect ground truth → self-correct` cycle | "Give the agent terminal/browser verification access — open-loop codegen without feedback is blind guessing." |
| **Tool Calling & MCP** | Standardized protocol connecting models directly to files, databases, browsers, GitHub, and internal tools | "Let the agent query docs, inspect DOM, and run SQL itself instead of playing human copy-paste." |
| **Skills** | Reusable, on-demand playbooks packaging hard-won workflows and domain lexicons | "Package any recurring correction into a Skill so every future session inherits it automatically." |
| **Subagent / Swarm / Arena** | Isolated parallel contexts for exploration, competing implementations, or adversarial review | "One agent implements; a fresh-context subagent performs hostile code review without confirmation bias." |
| **Context Compaction / Clean Reset** | Long polluted threads suffer context rot — distill confirmed facts and start a fresh session | "If a bug loops more than 3 turns, stop: extract confirmed facts and reset to a clean context." |
| **Git Worktree / Checkpoint** | Isolated branches/directories letting parallel agents edit safely with instant rollback | "Commit clean checkpoints before big refactors so `git reset` is always zero-stress." |
| **Plan → Execute → Verify** | Align plan, ship a thin vertical slice, verify empirically — never blind-edit 40 files at once | "Build one end-to-end vertical slice and pass tests before scaling out the rest." |

---

## 3. Verification, Deslop & High-Leverage Prompting

| Term | Plain-English Meaning | Practical Playbook |
|---|---|---|
| **Deslop / Unslop** | Systematic cleanup of one-off wrapper layers, defensive bloat, obvious comments, and purple-gradient clichés | "Run a dedicated unslop pass before merge: delete single-use abstractions and obvious comments." |
| **Delusional Prompting** | Ask for 10x–100x leaps instead of polite tweaks so AI redesigns from first principles (`@poteto` classic) | "'Make this 100x faster without breaking any behavior' / 'Delete half this codebase while keeping all tests green.'" |
| **Be Empirical / Benchmark-First** | Measure baseline numbers first and require quantitative before/after proof | "Run a benchmark first and return a before/after table — no numbers, not done." |
| **Repro-First** | Never let AI guess-fix a bug: require a failing minimal reproduction test first, then fix until green | "Write a deterministic failing test that reproduces this bug before modifying any production code." |
| **Deterministic Gates** | Compiler types, strict linters, and CI checks that lock quality deterministically | "Never beg AI in prose to avoid unused variables — let strict Typecheck + Lint reject it automatically." |
| **Invariants & Property-Based Testing** | State universal rules and bombard the code with 1,000 randomized edge inputs | "Convert every bug class we fixed into a property-based test over 1,000 random inputs." |
| **Evals** | Fixed test sets + rubrics tracking whether prompt/model changes actually improve or regress quality | "Maintain a 30-case regression eval suite for every critical prompt or agent workflow." |
| **Red-Teaming / Adversarial Review** | Explicitly cast AI as a ruthless security auditor or staff engineer hunting races and edge failures | "Switch hats: act as a hostile security researcher and list the top 5 ways to break this code." |
| **One-Shot vs Iterative Loop** | Toys can be one-shotted; real systems win by shrinking the verified iteration loop to 30 seconds | "Don't chase a magical one-shot prompt — optimize the speed and fidelity of your verification loop." |

---

## The Takeaway

> In the old era, **code was how you instructed machines**.  
> In the Vibe Coding era, **domain vocabulary is a compressed pointer into the model's weights**.
>
> **Learn more words. You can only ask for what you can imagine.**

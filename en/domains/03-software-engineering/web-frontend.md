# 03b · Web Frontend

> Foundation words ship crisp, accessible websites. Mastery words unlock Linear, Vercel, and Figma-grade browser scheduling, zero-ms navigation, and local-first sync.
>
> - **🟢 Foundation Tier**: Rendering pipeline, Web Vitals, state, CSS & A11y essentials
> - **🔥 Mastery Tier**: GPU FLIP animations, main-thread yielding, prerendering, resumability & local-first engines (includes 🥔 `@poteto` canon)

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Core Web Vitals (LCP / INP / CLS)** | Load speed, interaction latency, and visual layout stability | "Eliminate initial CLS jitter by reserving explicit aspect ratios for all async blocks." |
| **Perceived Latency** 🥔 `@poteto` | How instant the UI *feels* to humans, often outweighing raw ms | "Slash perceived latency with optimistic UI, skeletons, and hover prefetching." |
| **Optimistic UI** 🥔 `@poteto` | Reflect user intent instantaneously and roll back cleanly on failure | "Add optimistic UI with automatic rollback on likes and task toggles." |
| **Critical Rendering Path** | Shortest path from HTML/CSS/JS fetch to first painted frame | "Optimize the critical rendering path: inline critical CSS and defer non-essential JS." |
| **Layout Thrashing / Reflow / Repaint** | Interleaving DOM reads/writes forces repeated synchronous layout passes | "Batch DOM geometry reads before mutations to eliminate layout thrashing." |
| **Compositor-Only Animation** | Animate only `transform` and `opacity` to stay locked at 60/120fps | "Replace `top/left/width` transitions with GPU compositor-only `transform`." |
| **Virtualized List / Windowing** | Render only ~30 visible DOM rows even over 100,000 items | "Switch the log stream and chat history to a virtualized list." |
| **SSOT & URL as State** | Derive computed views from one source; keep filters/tabs in URL query params | "Delete duplicate derived state and sync active filters into URL query state." |
| **SWR & `AbortController`** | Serve cached data immediately while refreshing + cancel stale overlapping searches | "Use SWR for list queries and abort superseded searches via `AbortController`." |
| **Container Queries & Stacking Context** | Adapt components to parent container width + escape `z-index` traps via Portals | "Use CSS Container Queries on cards and render modals through a root Portal." |
| **ARIA / Focus Trap / Reduced Motion** | Native semantic elements, trapped modal Tab focus, and motion preferences | "Use `<dialog>`, trap focus in modals, and honor `prefers-reduced-motion`." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **FLIP Animation Technique** | First-Last-Invert-Play turns layout-thrashing reorders and card expansions into silky 60fps pure-GPU `transform` animations | "Animate drag-reorder and grid-to-detail transitions with FLIP instead of transitioning width/height." |
| **View Transitions API** | Native browser shared-element morphing across route and theme changes in a handful of lines | "Wire route transitions and theme reveals to the native View Transitions API with graceful fallback." |
| **Main-Thread Yielding (`scheduler.yield()`)** | Yields long JS work back to the browser mid-loop so user clicks/typing paint immediately — slashes INP from 300ms to 16ms | "Chunk heavy client filtering with `scheduler.yield()` to eliminate INP input freezes." |
| **Speculation Rules API (Prerendering)** | Browser silently prerenders the next page on hover/pointer-down for genuine **0ms instant navigations** | "Add moderate-eagerness Speculation Rules API prerendering to primary navigation links." |
| **BFCache (Back-Forward Cache)** | Freezes the full JS/DOM heap in memory so Back/Forward is instantaneous — a single `unload` listener silently breaks it | "Audit for BFCache blockers: remove `unload` handlers and clean up open sockets on `pagehide`." |
| **CSS Containment & `content-visibility: auto`** | Tells the browser to skip layout & paint completely for offscreen sections — 5–10x faster initial render on long pages | "Add `content-visibility: auto` and `contain-intrinsic-size` to offscreen feed cards and long docs." |
| **Fine-Grained Reactivity (Signals)** | Updates a single exact DOM text node on change without diffing the entire component subtree | "Avoid full-tree re-renders on high-frequency ticker tables using fine-grained signals or atomic subscriptions." |
| **Resumability (vs Hydration)** | Serializes execution boundaries on the server so pages become interactive with **0KB upfront JS execution** instead of re-running the whole app | "Cut TTI by moving static sections to Islands Architecture or resumability instead of full-page hydration." |
| **Local-First Sync Engine (Replicache / Zero / CRDT)** | Keeps the active working set in IndexedDB/memory so every click is 0ms local while deltas sync quietly in the background (Linear's secret) | "Architect collaborative views around a Local-First sync engine with optimistic local mutations." |
| **OffscreenCanvas & WebGPU Compute** | Moves million-point charts, video filters, and physics completely off the main thread onto Worker + GPU | "Render the million-point scatter plot inside a Worker using OffscreenCanvas / WebGPU." |
| **Overscroll Chaining (`overscroll-behavior`)** | Stops scrolling inside a modal or sidebar from leaking out and yanking the parent page or triggering mobile pull-refresh | "Add `overscroll-behavior: contain` to every drawer, popover, and scrollable panel." |
| **Tabular Numerals (`tabular-nums`)** | One CSS property stops live counters, prices, and table columns from jittering horizontally every tick | "Force `font-variant-numeric: tabular-nums` on all timers, financial tables, and KPI counters." |
| **Inert Attribute (`inert`)** | One native HTML attribute disables clicks, Tab focus, and screen-reader access across background content cleanly | "Apply the native `inert` attribute to background content whenever a modal or drawer opens." |
| **Concurrent Tearing** | External stores mutating mid-concurrent-render cause top and bottom of the same frame to show conflicting values | "Subscribe external stores strictly via `useSyncExternalStore` to prevent concurrent tearing." |
| **Scroll-Driven Animations (CSS)** | Zero-JS compositor-thread parallax and reading progress bars that stay 120fps even if JS blocks | "Implement reading progress and sticky header scaling with CSS `animation-timeline: scroll()`." |

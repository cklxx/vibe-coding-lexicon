# 03b · Web Frontend

> Great Web engineering isn't about knowing more React hooks — it's browser rendering pipelines, state discipline, perceived speed, and accessibility.

---

## 1. Rendering Pipeline & Performance

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Core Web Vitals (LCP / INP / CLS)** | Largest Contentful Paint / Interaction to Next Paint / Cumulative Layout Shift | "Fix first-load CLS jitter by reserving explicit aspect ratios for all async blocks and images." |
| **Perceived Latency** | How fast the interface *feels*, which often matters more than raw ms | "Cut perceived latency using optimistic UI, skeleton screens, and hover prefetching." |
| **Critical Rendering Path** | The exact chain from HTML/CSS/JS fetch to first painted pixels | "Optimize the critical rendering path: inline critical CSS and defer non-essential scripts." |
| **Layout Thrashing / Reflow / Repaint** | Interleaving DOM reads and writes forces synchronous browser layout recalculation | "Batch DOM geometry reads before writes to eliminate layout thrashing." |
| **Compositor-Only Animation** | Animate only `transform` and `opacity` to stay locked at 60/120fps on the GPU | "Never animate `top/left/width` — rewrite animations with compositor-only `transform`." |
| **Virtualized List / Windowing** | Render only the ~30 visible DOM rows even when backing data has 100,000 items | "Switch the log viewer and chat history to a virtualized list." |
| **Code Splitting & Lazy Loading** | Load heavy routes/editors on demand instead of bloating the initial bundle | "Route-split the heavy charting library and code editor." |
| **Tree Shaking** | Dead-code elimination during bundling for ES modules | "Audit the bundle for non-tree-shakeable barrel imports." |
| **SSR / SSG / ISR / Streaming SSR** | Server rendering strategies across static, incremental, and streamed content | "Serve marketing pages with SSG and personalized dashboards with Streaming SSR + Suspense." |
| **Hydration / Hydration Mismatch** | Client JS attaching to server HTML; differing output causes flicker or broken state | "Fix the locale/timestamp hydration mismatch between server and client." |
| **Debounce vs Throttle** | Wait N ms after input stops vs execute at most once every N ms | "Debounce typeahead search; throttle scroll listeners with `requestAnimationFrame`." |

---

## 2. State & Data Fetching

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Single Source of Truth (SSOT)** | Store raw state once; compute derived views instead of syncing duplicate copies | "Delete the duplicate `filteredItems` state and derive it directly from SSOT." |
| **Optimistic UI / Optimistic Update** | Reflect the user's action instantly and roll back gracefully if the request fails | "Add optimistic updates with rollback and error toast on likes and task toggles." |
| **Stale-While-Revalidate (SWR)** | Serve cached data immediately while refreshing silently in the background | "Use SWR caching with window-focus revalidation for list queries." |
| **Request Deduplication & Cancellation** | Coalesce identical in-flight calls and abort stale ones via `AbortController` | "Cancel superseded search requests with `AbortController` so slow responses never overwrite newer ones." |
| **URL as State** | Keep filters, sorting, tabs, and pagination in URL params for reload & sharing | "Move search filters and active tab into URL query state." |
| **State Colocation** | Keep state as close to its consumer as possible instead of dumping everything into global store | "Move modal open state and form drafts out of the global store via state colocation." |
| **Normalized State** | Store entities in flat ID maps so updating one record doesn't walk a deep tree | "Normalize nested comments and user profiles by ID." |

---

## 3. CSS, Motion & Accessibility

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Container Queries** | Components adapt to their parent container's width rather than the whole viewport | "Use CSS Container Queries on cards so they adapt cleanly in sidebars or full grids." |
| **Stacking Context** | Isolated `z-index` scopes (the usual reason modals get trapped behind headers) | "Render modals and tooltips via a root Portal to escape parent `overflow` and stacking contexts." |
| **Fluid Typography (`clamp()`)** | Smoothly scale font size across viewport widths without jarring breakpoint jumps | "Use CSS `clamp()` for fluid headline typography." |
| **Spring Physics Animation** | Stiffness/damping physics that preserve velocity when interrupted mid-motion | "Use spring physics for drawer dragging so mid-flight release feels natural." |
| **ARIA / Semantic HTML / A11y** | Native `<button>`, `<dialog>`, contrast, and ARIA attributes for keyboard & screen readers | "Replace clickable `<div>`s with semantic HTML, add `aria-label`s, and verify WCAG contrast." |
| **Focus Trap & Roving Tabindex** | Keep Tab focus inside open dialogs and restore focus on close; arrow-key navigation in lists | "Add a focus trap to the modal and return focus to the trigger button on close." |
| **Prefers-Reduced-Motion** | Respect OS accessibility settings for motion-sensitive users | "Honor `@media (prefers-reduced-motion: reduce)` across all animations." |
| **Responsive vs Adaptive** | Fluid layout scaling vs switching interaction patterns per form factor | "Make data tables adaptive: switch to stacked cards on narrow screens instead of awkward horizontal scroll." |

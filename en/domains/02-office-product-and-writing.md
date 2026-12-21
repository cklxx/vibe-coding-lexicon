# 02 · Office, Analytics, Product, UX & Writing

> Vibe Coding isn't just for code. Naming exact product, analytics, UX, and communication concepts kills "AI slop" immediately.

---

## 1. Writing & Executive Communication

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **BLUF (Bottom Line Up Front)** | Put the core conclusion and decision needed in the first 3 sentences | "Rewrite this memo in BLUF format: conclusion and decision required in paragraph one." |
| **MECE** | Mutually Exclusive, Collectively Exhaustive — zero overlap, zero gaps | "Group these 15 root causes into 3–4 MECE buckets." |
| **Pyramid Principle** | Lead with the governing thesis, then support with logically grouped pillars | "Restructure this proposal outline using the Pyramid Principle." |
| **Signal-to-Noise Ratio (SNR)** | Useful insight divided by throat-clearing and filler | "Cut all throat-clearing and maximize the signal-to-noise ratio." |
| **Deslop / Unslop** | Stripping out AI clichés ("In today's fast-paced world", empty parallelisms, passive voice) | "Run an unslop pass: kill em-dash clichés, vague metaphors, and filler transitions." |
| **Steelmanning** | Arguing the strongest possible version of the opposing view before refuting it | "Steelman Option B first, then explain why Option A still wins." |
| **First Principles** | Deriving from physical, economic, or user truths rather than copying competitors | "Ignore industry conventions and derive this pricing model from first principles." |
| **Cognitive Load** | The mental effort required to parse a screen, slide, or document | "Reduce cognitive load on this slide: one chart, one takeaway, zero clutter." |
| **Progressive Disclosure** | Show the vital 20% upfront and reveal advanced options only on demand | "Keep the onboarding screen minimal and hide power settings behind progressive disclosure." |
| **Actionable Takeaways** | Concrete Who / What / By-When next steps instead of vague wishes | "Turn these meeting notes into actionable takeaways: owner, deliverable, deadline." |
| **Decision Log / RFC / ADR** | Structured record of what was decided, what was rejected, and what tradeoffs were accepted | "Capture this architecture discussion as a clean Architecture Decision Record (ADR)." |

---

## 2. Office Automation, Finance & Business Analytics

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Tidy Data / Normalization** | One observation per row, one variable per column — no merged cells or nested headers | "Clean this messy Excel sheet into tidy data before writing any aggregation script." |
| **Pivot Table / Cross-Tab** | Multi-dimensional grouping and slicing summary | "Generate a region × month pivot table with MoM and YoY deltas." |
| **Reconciliation** | Matching two ledgers or sources line-by-line to surface every discrepancy | "Write a reconciliation script comparing orders vs bank payouts and export mismatches." |
| **Audit Trail** | Immutable log of who changed what, when, and from what previous value | "Preserve a full audit trail on every automated spreadsheet update — never silently overwrite." |
| **Cohort Analysis** | Tracking user behavior over time grouped by signup week or acquisition channel | "Build a weekly cohort analysis with a D1/D7/D30 retention heatmap." |
| **Funnel & Drop-off** | Step-by-step conversion flow pinpointing where users abandon | "Plot the signup-to-paid funnel and highlight the single biggest drop-off step." |
| **Unit Economics (LTV / CAC)** | Lifetime value of one customer vs the cost to acquire them | "Build a parameterized unit economics model with payback period in Excel." |
| **Sensitivity Analysis** | Varying key assumptions (price, churn, conversion) to see output swing | "Add a 2D sensitivity table showing margin across price and conversion scenarios." |
| **Waterfall Chart** | Visualizing positive and negative drivers bridging a start value to an end value | "Use a waterfall chart to bridge last month's gross margin to this month's." |
| **Attribution** | Crediting conversions across multiple marketing touchpoints | "Compare first-touch vs last-touch attribution ROI before reallocating ad spend." |
| **Deduplication & Fuzzy Matching** | Merging near-duplicate company/customer records with typos or aliases | "Deduplicate customer names with fuzzy matching, log similarity scores, and flag borderline rows." |

---

## 3. Product Design & UX

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Information Scent** | Users can accurately predict what lies behind a label or button before clicking | "Sharpen navigation copy for stronger information scent — kill vague labels like 'Explore' or 'More'." |
| **Affordance** | Visual cues that intuitively signal whether something can be clicked, dragged, or edited | "Make draggable cards have clearer affordance (grip handle + hover elevation)." |
| **Visual Hierarchy** | Using scale, weight, contrast, and whitespace to guide eye scanning in priority order | "Fix the visual hierarchy on this dashboard so primary KPIs stand out from secondary metadata." |
| **Mental Model** | How users intuitively expect the product to work (not how your DB tables are wired) | "Align the workflow with the user's mental model instead of exposing raw database entities." |
| **Fitts's Law** | Larger and closer targets are faster and less error-prone to hit | "Apply Fitts's Law: move the primary CTA closer to the action zone and enlarge its hit target." |
| **Hick's Law** | More choices increase decision time and abandonment | "Apply Hick's Law: cut 12 first-screen buttons down to 1 primary CTA and 2 secondary actions." |
| **Empty State / Zero State** | Helpful guidance when a list or workspace has no data yet, instead of a blank void | "Design an actionable empty state with a sample template button for new workspaces." |
| **Skeleton Screen** | Layout-matched shimmer placeholders that feel much faster than spinners | "Replace the full-page spinner with a layout-matched skeleton screen." |
| **Micro-interaction** | Subtle tactile feedback on toggle, copy, save, or delete | "Add restrained micro-interactions for copy-to-clipboard, save confirmation, and toggles." |
| **Friction (Good vs Bad)** | Remove friction from daily flows; add deliberate friction before destructive actions | "Zero friction on signup; add good friction (type repo name to confirm) on permanent deletion." |
| **Jobs-to-be-Done (JTBD)** | Users "hire" a product to accomplish a concrete progress in a specific situation | "Audit the roadmap through JTBD and cut features that don't serve the core job." |
| **Design System / Design Tokens** | Semantic variables for color, spacing, radius, and typography shared across all UI | "Define semantic design tokens first — never hardcode hex colors inside components." |

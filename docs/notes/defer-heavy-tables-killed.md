---
description: "KILLED 2026-08-05 — do not re-propose @defer/hydrate-on-interaction for the dense list tables (/supports, /skills, /items/:view, /modifiers/:view). Measured: 44–54 KB brotli, and the only correct shape swallows the search box."
type: project
updated: 2026-08-05
---

# @defer heavy tables KILLED

An audit proposed wrapping the dense sortable tables in `@defer (hydrate on interaction)` because only
6 `@defer` blocks exist across 100 components and these pages "hydrate eagerly in full". **Measured
before implementing, and the answer was don't.**

| page | raw | brotli | elements | rows |
|---|---|---|---|---|
| `/supports` | 826 KB | **51 KB** | 5,755 | 388 |
| `/skills` | 636 KB | **54 KB** | 3,221 | 285 |
| `/items/body-armour` | 720 KB | **44 KB** | 2,976 | 159 |
| `/modifiers/bow` | 409 KB | **23 KB** | 2,723 | 0 (divs, not a table) |

Two reasons it was dropped:

1. **The raw sizes oversold it** — 826 KB raw is 51 KB brotli. This is the same lesson
   [endgame-page-consistency](endgame-page-consistency.md) already recorded ("measure brotli before calling a prerendered page
   heavy"); the audit's framing repeated the original mistake. 3–6k elements is a moderate hydration
   cost, and these pages are unremarkable next to each other.
2. ⚠️ **The correct shape swallows the search box.** Each table is filtered by a search input and chips
   that sit OUTSIDE it. A dehydrated `@defer` block does not update while inert, so wrapping just the
   table leaves typing in the search apparently doing nothing until the user touches the table. Wrapping
   the whole region instead trades a small measured cost for visible latency on the first keystroke.

**Revisit only with a real profile showing hydration is hurting these pages** — not on a size argument.

Related: [ui-shared-primitives](ui-shared-primitives.md), [endgame-page-consistency](endgame-page-consistency.md), [pending-work](pending-work.md).

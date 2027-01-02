---
description: "User's CSS layout preference for UI containers — prefer grid over flex"
type: feedback
updated: 2026-12-11
---

# UI container grid preference

For all UI containers, prefer CSS **grid** first, then **flex**, then anything else.

**Why:** User stated this as a standing preference (2026-06-23) while building the exiledata-ui `/items` page.

**How to apply:** When laying out containers in exiledata-ui (Angular + Tailwind v4), reach for `grid`/`display:grid` (Tailwind `grid`, `grid-cols-*`, `grid-rows-*`, `gap-*`) by default. Use `flex` only when grid is awkward for the case; avoid float/inline-block/table layouts. Applies to page shells, sidebars, card grids, and intra-card stat blocks.

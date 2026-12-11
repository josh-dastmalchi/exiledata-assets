---
description: "The 2026-07-13 equipment/crafting/uniques revamp, shipped in 3 phases and since superseded in most details (/uniques is now a prerendered index, /currency→/crafting→/modifiers). Kept for the two Tailwind findings and the data-model note."
type: project
updated: 2026-09-05
---

# Equipment page revamp

Shipped 2026-07-13 in three phases (`d2deb9f`, `ff2ad78`, `18782ee`). **Most of the specifics have since
been rebuilt** — the uniques browser is now a prerendered index with per-slot sections
([uniques-feature](uniques-feature.md)), the mod pages moved to `/modifiers` ([nav-restructure](nav-restructure.md)), and the shared page
chrome was replaced wholesale in the 2026-08-05 primitives pass ([ui-shared-primitives](ui-shared-primitives.md)). Read the current
code, not this. What is still worth having:

- **Dense sortable base tables** were the shape the user chose for gear — config-driven per-category columns
  (weapon dmg/DPS/APS/crit/range, armour AR/EV/ES/block/move, flask recovery/charges, plus Level and
  Str/Dex/Int). **Filters were removed at the user's request** — search + sortable columns only.
- ⚠️ **Named Tailwind breakpoints work where arbitrary ones did not.** `2xl:grid-cols-3` renders; arbitrary
  `grid-cols-[minmax(…)]` and `min-[…]` breakpoints both silently failed here.
- **Data-model note that still holds:** `UniqueRow extends BaseItem` (+ slot/view/mods) so
  `app-item-tooltip [base]` takes it directly. Its `mods` field is deduped rendered lines **for search only**
  — the tooltip renders from `tiers`.

The keyword-tooltip gap this surfaced (the trade crawl strips `[id|label]` markup) drove the crawl redesign:
[unique-crawl-pipeline](unique-crawl-pipeline.md).

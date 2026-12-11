---
description: "✅ SHIPPED 2026-08-13, but NOT as a recipe list — the user rejected that shape (\\\"making a list isn't what we want\\\"); the recipe lives on each notable's own detail page. `Blight*` is a PoE1 CODENAME here, not a PoE1 leftover. ONE item parked by the user: Zarokh's Gift."
type: project
updated: 2026-08-13
---

# Amulet instilling recipes

## ✅ SHIPPED 2026-08-13 (ext `7393d3c`, ui `e694397`, both pushed)

⭐ **The shape mattered more than the data.** This memory spent a week proposing a recipe BROWSER and
the backlog ranked it #1 twice. The user's actual call: *"for the instilling, I think making a list
isn't what we want"* — the recipe belongs **on the notable it produces**, not in a list of its own.
**Before building a data-rich feature, check what SURFACE it belongs on; having the data does not
imply the page.**

What shipped: `resolve-instil.ts` → `data/instil-recipes.json` (keyed by tree GRAPH ID, a separate
file on purpose — skilltree.json is diffed, so a new field there fires a phantom change on all 4901
nodes). `/passives/notables` is now **base-tree only** (208 ascendancy notables dropped; they live on
`/classes/:ascendancy`), every row links to `/passives/notables/:slug` (**984 prerendered pages**,
6232 → 7216 routes), each carrying its ordered 3-emotion recipe, and all 984 are in site search
(4018 → 5002 records).

**The join is EXACT** — 875 recipes resolve, **0 fail**, exactly ONE recipe per notable. 142 results
carry no PassiveSkill (dead combinations that make nothing — a real fact, not a gap). **874 of 984**
base notables instillable; the other 110 say so explicitly rather than rendering a blank section.

⚠️ **A cap became a crawlability bug when rows became links.** `RENDER_CAP` was 400; once every row
linked to a real page, 584 of 984 were reachable only via "Show all", which a crawler renders but
never clicks. Raised to 1000. **Measured 26.0 → 42.0 KB brotli — my linear projection said 63.9 and
was wrong by half** (repeated card markup compresses well). *Measure the artifact, never extrapolate
from a slice of it.*

### ⏸️ PARKED BY THE USER 2026-08-13 — Zarokh's Gift. Do not re-pitch without asking.

I recommended widening the detail-page predicate to "base-tree notable OR any node with a recipe";
the user said **"we'll pause on that one"**. It is parked, NOT killed, and NOT a data error — the user
confirmed: *"zarokh's gift is real, does have a recipe, and is a socket."*

The facts, so nobody re-derives them:
- node `11184`, `kind: jewel-socket`, stats `["Sinister Jewel Socket"]`, no icon
- recipe **Melancholy + Ferocity + Contempt = tiers 11+12+13**, the ONLY all-top-tier recipe in the game
- of 13 jewel-socket nodes, **12 are the generic `[Jewel] Socket`; this is the only named one**, and
  the only socket with a recipe
- consequence today: it is the single recipe with **no detail page and no search entry**

---

**The instil recipes are extractable and we have never touched them.** Found 2026-08-06 while reading a
community instilling guide the user supplied; verified in `exiledata-extraction/data/table-catalog.json`.
(Historical scoping notes follow; the tables named below are now all in `config.json` and extracted.)

| table | rows | what it is |
|---|---|---|
| `BlightCraftingItems` | 13 | the Liquid Emotions. `NameShort` = "Ire", "Guilt", "Greed" …, plus `Tier` 1..n and `BaseItemType` |
| `BlightCraftingRecipes` | **1017** | `BlightCraftingItems: [a,b,c]` (the 3-emotion combination) -> one `BlightCraftingResult` |
| `BlightCraftingResults` | 1017 | `PassiveSkill` (the notable granted) + an optional `Mod` |

⚠️ **`Blight*` IS THE INTERNAL CODENAME FOR THIS MECHANIC, NOT PoE1 RESIDUE.** The instinct trained by
[atziris-temple-feature](atziris-temple-feature.md) ("a missing `2` means PoE1 leftover") points the WRONG WAY here: the row data
is live PoE2 (the 13 items are Liquid Ire / Guilt / Greed by name). PoE1's Blight league used oils for
anointing; PoE2 reused the schema and swapped oils for Liquid Emotions. **Same pattern as `Brequel` =
Breach and `Affliction` = Delirium: check the ROWS before judging a table by its name.** The other
`Blight*` tables (towers, topologies, spore auras) probably ARE leftovers - judge each on its rows.

## Verified 2026-08-09 against `data/table-catalog.json` (row counts EXACT, samples included)

| table | rows | validFor | in `dat-export/config.json`? | sample row |
|---|---|---|---|---|
| `BlightCraftingItems` | 13 | 2 | ✅ **already there** (added for Delirium), cols `BaseItemType, Tier, UseType, NameShort, EnchantedMod` | `{BaseItemType:1093, Tier:1, …}` |
| `BlightCraftingRecipes` | 1017 | 2 | ❌ **must add** | `{Id:"0", BlightCraftingResult:0, BlightCraftingItems:[…]}` |
| `BlightCraftingResults` | 1017 | **3** | ❌ **must add** | `{Id:"Key1", Mod:null, PassiveSkill:1205}` |
| `BlightCraftingUniques` | 7 | 3 | ❌ | `{WordsKey:1216}` — unexamined, may be instil-bearing uniques |
| `BlightCraftingTypes` | — | 3 | ❌ | `fileFound: false` — dead, ignore |
| `PassiveSkills` | 9729 | 2 | ✅ there, but **without `IsAnointmentOnly`** — add that column |

The join is confirmed by the samples: `Recipes.BlightCraftingItems[3]` → the emotion combination,
`Recipes.BlightCraftingResult` → `Results` row → `Results.PassiveSkill` (an index into PassiveSkills).

✅ **`BlightCraftingResults` being `validFor: 3` is NOT a problem** — I raised it as a blocker and was
wrong. **`validFor` is a BITMASK, not a version number:** PoE1 = 1, PoE2 = 2. The exporter selects with
`foundByName.find((s) => s.validFor & validFor)` (`extract-tables-clip.ts:119`) and the doc generator
prints `validFor === 2 ? 'PoE2-only' : 'shared with PoE1'` (`catalog-tables-doc.ts:235`). So **3 = 1|2 =
a schema shared with PoE1**, and `3 & 2` is truthy, so it extracts like any other. Read a validFor
number as bits, never as "schema v3".

⚠️ **Adding these tables to `config.json` feeds the ARMED config-growth regression** — more tables
means `catalog-reresolve` breaks for older snapshots and a `changelog` run marks every transition
`driftExposed`. Remedy before any changelog run: `npm run backfill:chain -- --stale` (~16 min, 0
downloads). See [pending-work](pending-work.md) and [patch-diff-feature](patch-diff-feature.md).

⚠️ **`tables/English/` does not exist locally** — the tables are not extracted right now, so this needs
an export run before any resolver work. Extraction npm prefix is
`/c/dev/exiledata-extraction/dat-export` (NOT the repo root). A new resolver also needs appending to
the `resolve` chain script, which currently ends `… && npm run resolve:delirium`.

Related: `PassiveSkills.IsAnointmentOnly` (bool) marks notables that exist ONLY via instilment.
Some `BlightCraftingResults` rows have a null `PassiveSkill`, which matches the guide's "not all
Notable Passive Skills can be instilled" - expect dead combinations, and don't treat 1017 as 1017
reachable notables until counted.

**Why it is worth building:** we already ship the 4,901-node passive tree ([skilltree-feature](skilltree-feature.md)) and
notable tooltips. This joins straight onto them - "Instil: Ire + Greed + Greed" on every notable, plus a
reverse browser (pick your emotions, see what they make) that nothing on our site offers. It is also the
only *player-decision* content in Delirium; see [endgame-mechanic-survey](endgame-mechanic-survey.md).

**Player-facing model** (from the user's guide, 2026-08-06): emotions drop in Delirium/Simulacrum;
3 of one tier reforge into 1 of the next at the Reforging Bench (from the Molten Vault, Act 3); you instil
at the **Decanter of Madness** at **The Withered Willow** in the Atlas; one instilment per amulet,
overwritable at will; **corrupted amulets cannot be instilled**, though an existing instil survives a Vaal
Orb. In game the recipe is shown by hovering a notable and pressing Alt.

Not to be confused with `LiquidEmotionOutcomes`, which is the JEWEL crafting side and is already shipped -
see [liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md) for its two traps.

Related: [skilltree-feature](skilltree-feature.md), [liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md), [endgame-mechanic-survey](endgame-mechanic-survey.md),
[dont-declare-data-absent](dont-declare-data-absent.md), [game-data-first](game-data-first.md).

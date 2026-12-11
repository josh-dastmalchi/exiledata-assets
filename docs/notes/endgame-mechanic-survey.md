---
description: "⚠️ The 2026-07-30 survey's VERDICTS were all wrong and every mechanic it ranked has since shipped — only its corrected METHOD is worth keeping: survey a mechanic across SIX sources, never by counting tables named after it, and look for the PoE1 codename. Abyss is the one candidate left and the user ruled its core content out."
type: project
updated: 2026-09-05
---

# Endgame mechanic survey

The original survey ranked six endgame mechanics by counting tables matching their name prefix. **Every
mechanic it examined has now shipped** (Temple, Atlas, Breach, Ritual, Delirium, the two Trials,
Expedition), and the ranking it produced was wrong, so only the method correction survives.

## ⚠️ Why the method was broken

**Counting `Ritual*` / `Affliction*` / `Abyss*` TABLES measures the wrong thing.** For these mechanics
almost nothing player-facing lives in a table named after them. Ritual was called "thin" (237 rows across 8
tables) and turned out to carry the richest net-new content of the six — its whole Rite/reward system is 73
rows of **`Mods`**. Delirium was called "near-empty" and its entire player model is in **`KeywordPopups`**.

## ⭐ The corrected rule — survey across SIX sources

1. the mechanic's own tables, 2. **`affixes.json`** (grep mod ids AND check mod DOMAINS), 3.
**`base-items.json`** (grep item ids, not names), 4. **`monsters.json`**, 5. **`KeywordPopups`** — where
three mechanics' explanatory prose actually lived, and 6. **the PoE1 CODENAME.**

That last one has caught three mechanics: **`Brequel` = Breach**, **`Affliction` = Delirium**, **`Blight` =
amulet instilling** ([amulet-instilling-recipes](amulet-instilling-recipes.md) — 1017 rows a prefix scan could never find). Row counts
are trustworthy; what a row count MEANS is not. And `table-catalog.json`'s `samples` are only the first 3
rows, truncated ~330 chars, so they under-report richness — that is how `SanctumRoomTypes.Description` got
wrongly called empty ([sanctum-sekhemas-data](sanctum-sekhemas-data.md)).

⚠️ **Tablet/tower mods are NEVER a mechanic page's content.** They are `tincture` domain with a
`tower_augment_<mechanic>` tag, so they roll on that mechanic's Tablet base and already render on
`/modifiers/<x>-tablet`. Link there; a second copy drifts.

⚠️ **In `Incursion*`, a missing `2` in the table name is the tell for a PoE1 leftover**
(`IncursionUniqueUpgradeComponents` — none of its 11 uniques exist in PoE2). But that structural tell does
NOT generalise: in `Atlas*` the leftovers share TABLES with live content, so only PoE1 proper nouns give
them away ([atlas-feature](atlas-feature.md)).

## The one candidate left: Abyss — thin, and its core was ruled out

Its 197 desecrated-domain mods are ALREADY on `/modifiers`, entity-tagged (Ulaman 77 / Amanamu 62 /
Kurgal 58), and **the user ruled 2026-08-06 that re-listing desecrated mods outside items is not
valuable.** What would remain: `AbyssBenchTicketTypes` as the bench rulebook (bone → item classes + ilvl
gate: Gnawed ≤64, Preserved unrestricted, Ancient mod-level ≥40), 15 tablet mods (see the rule above — not
page content), the three Lineage Supports (Amanamu's Tithe, Kurgal's Leash, Tecrod's Revenge), the
Rogue Exile → Abyssal Lichborn → guaranteed Heart of the Well interaction, and the Vessel of Kulemak /
Abyssal Depths / Lightless Void progression, which the dat carries only in fragments. `AbyssalDepths` and
`AbyssObjects` are the only unexamined tables. **Still a thin page — don't pitch it as a big one.**

Related: [dataset-backed-page-recipe](dataset-backed-page-recipe.md), [mechanic-page-convention](mechanic-page-convention.md), [dont-declare-data-absent](dont-declare-data-absent.md).

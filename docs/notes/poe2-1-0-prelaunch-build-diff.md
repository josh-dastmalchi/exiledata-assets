---
description: "What changed between the two pre-launch 1.0 clients (build 27308842 -> 27312575, both 2026-12-11), where the full diff lives on disk, how to regenerate it, and the findings worth acting on (AssassinCoin mods mirror ascendancy notables; elemental-ailment mods lost their default spawn)"
type: project
updated: 2026-12-11
---

# The two pre-launch 1.0 builds, diffed

Steam shipped 1.0 twice before the servers opened: build 27308842 (manifest 161812339872755836) and then
27312575 (manifest 4287748435545914155). The site data is now the second; the first was saved for analysis.
See [poe2-1-0-extraction](poe2-1-0-extraction.md) for the extraction itself.

## Where it is (on disk, NOT committed)

`C:/dev/exiledata-extraction/dat-export/.cache/prelaunch-1.0/` (gitignored):

- `build-27308842/tables/` + `build-27308842/data/`: the first build's raw tables and resolved outputs.
- `catalog-diff.json`: `catalog-diff.ts`'s semantic diff (player-facing fields only).
- `resolved-diff.json`: every resolved entity that changed, with the changed paths (`deep-diff.mjs`).
- `table-diff.json` + `summary.json`: raw table rows added/removed/changed.
- `deep-diff.mjs`: regenerates the last three against the CURRENT `data/` and `tables/English/`.

If `.cache` is wiped, the first build can be re-downloaded from Steam by its manifest id (the backfill
tooling, `DEPOT_ARCHIVE` / DepotDownloader), then extracted with the same 1.0 overrides.

## Reading it: two traps

- Raw `changed` counts are mostly NOISE. Inserting rows into Stats, ModType, ModFamily or GrantedEffects
  shifts every later foreign-row INDEX, so Mods shows 18,164 "changed" rows. Use `resolved-diff.json`, which
  compares dereferenced, rendered values.
- `BrequelItemResourceValues` and `breach.json` differ because WE named the graftblood `Variant` column and
  switched to the new curve between the two runs, not because the build changed them.

## What the second build actually changed

- **Affixes:** +93, -1 (`AssasssinCoinReaper1`, a typo, re-added as `AssassinCoinReaper1`). Almost all new
  rows are AssassinCoin mods NAMED AFTER OTHER ASCENDANCIES' NOTABLES (A Solid Plan, Whoever Pays Best,
  Pitiless Killer, Chayula's Gift, I Am the Thunder, Smith's Masterwork...): the Assassin's coins appear to
  grant borrowed ascendancy notables. That is the obvious place to route the `assassin_coin` domain if it ever
  gets a page (the Assassin's ascendancy page), rather than an item class. Plus 3 more Conquerors mods.
  The coin mods are cut-down STAT versions, not the notables themselves (A Solid Plan coin = 30-40% increased
  Reservation Efficiency vs the notable's 50% less Reservation). `AssassinCoinEternalLife1` is a 0..0
  placeholder ("0% of Maximum Life Converted"). Ignite/Freeze/Shock chance suffixes now roll on wands and staves
  only; the Conquerors quarterstaff Freeze-consumption mod now also spawns on traps.
- **The Beast** (Act 6 boss) phase-1 variant: damage multiplier 300 -> 360 (+20%), unannounced.
- **Mod balance:** Kelari's Malediction coin (25-35% -> 30-50% Blind Effect), Navira's Well coin
  (16-25% -> 20-30% ES recovery), Expedition tablet frozen bosses (1-2 -> 1). Conquerors mods lost their stray
  `default=1` spawn weights and got real ModTypes (were `DummyStatDisplayNothing`); Ignite/Freeze/Shock
  chance mods (`IgniteChanceIncrease1-3` etc.) lost their `default` spawn tag.
- **Gems:** only 4 resolved changes. Blazing Vortex 2 -> 7 additional projectiles and an 8s cooldown;
  Empowered Sparks I/II reworded; Impaling Blade's trigger skill got its own icon. The thousands of
  GrantedEffect* row changes are index shifts.
- **Ascendancy:** Tactician's Suppressing Fire gained its stat (40% more Immobilisation buildup).
- **Conquerors endgame:** 8 areas renamed their bosses (Ixlitzi -> Amatili, Pruvius -> Avalius...), 14 new
  `*ConquerorsBossEndGame` monsters, several Conquerors bosses re-filed from map to campaign level 38-60.
- **Quests:** Act 6 "A6Beast" gained two Doryani steps. Hideout reward "Horns of Bynden" fixed to
  "Horns of Brynden".

---
description: "Which mods a /modifiers page lists and what links to it: base.modPool and its shared label, waystone tier bands, and the mods unlocked by six runes and four Genesis Tree notables (extraPools, ?pool=). Open: 5 evasion mods on the Tower Shields page"
type: project
updated: 2026-12-24
---

# Modifier page pools

All of it is computed in ui `scripts/copy-catalog.mjs`; the client only renders it.

## The link from a base to its modifier page
- Each base carries `modPool: { slug, sharedLabel? }`. `sharedLabel` is set when that page also lists mods the base cannot
  roll, and turns the link text from "Modifiers that can roll on this item" into "All modifiers for Waystones".
- 132 bases share a page this way: Tower Shields 60, Crossbows 39, Waystones 16, Staves 9, Wands 8.
- Armour goes by the base's own defence tag. 28 bases used to open another defence type's page. The 8 Golden pieces with no
  defence type have no link now.
- ⚠️ Use `tagsOf(b)` (the effective tags), not `b.tags`. With the raw tags 1,875 bases look narrower than their page.

## Waystone tiers
Each waystone mod rolls on one band of tiers: 1-5, 6-10, 11-15 or 16. `waystoneTiers` on the mod holds it; 6 mods roll on every
tier and carry none. The build stops if a mod's tiers are ever not one continuous range.

## Mods something unlocks
Mods whose spawn tag no item has by itself. Shown as extra chips, off by default, with "unlocked by <source>".
- **Six Expedition runes**, "Can roll X modifiers": Berserking 30, Marksman 28, Decay 23, Soul 21, Chronomancy 17, Destruction 7.
  The rune's word IS the mod's tag; the game's table `Expedition2WarpingRuneStatToTag` agrees for all six.
- **Four Genesis Tree notables**, "Birthed Items can roll additional X-related Modifiers", on rings and belts only: Minion 68
  (ring 36, belt 38), Caster 83 (ring 43, belt 40), 16 of which some item already rolls.
- `/modifiers/<slug>?pool=<source>` opens the page with only that pool on. The rune pages link that way.
- The build stops when a rune or notable names a word no mod is tagged with, so a new one cannot go missing silently.

## Open
The Tower Shields page lists 5 "(101–110)% increased Evasion Rating" mods that only Golden Shield and Golden Flame can roll. They
are also the reason all 60 tower shields count as sharing a page. Raised with the user on 2026-12-24.

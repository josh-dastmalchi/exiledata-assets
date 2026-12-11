---
description: "WorldAreaLeagueChances decoded (per-map Extra Content odds) and BUILT 2026-11-13: resolve-areas re-derives the unnamed columns from the MapsMore* bias rows every run; config can request unnamed columns as `#<index>`. Also: the 8 'flavour-less' maps are UNUSED areas (dropped, 301'd), special-map unlock text shipped."
type: project
updated: 2026-12-11
---

# WorldAreaLeagueChances

**Built 2026-11-13** (ext `4b5e13d`, ui `6320f99`, both on origin/main). User's call: odds on MAP pages only
(campaign zones have odds too, deliberately not shown).

**Mechanism worth reusing:** `extract-tables-clip.ts` names an unnamed schema column `#<index>`, so config.json
can request one (`"#5"`). A position is only as stable as the columns before it, so the resolver must RE-DERIVE
the meaning from data each run and throw if the evidence breaks. Scratchpad-style full dump of any table incl.
unnamed columns: reuse catalog-tables' reader (`dump-table.ts` pattern: buildHeaders over all schema columns).

**Decode (0.5.5f), verified by resolve-areas every run:** `WorldAreas.LeagueChances` -> row. Each `MapsMore<X>`
row has exactly ONE column above the base `Maps` row (others may FALL: every bias row drops `#20` 15->10):
strongbox `#19`, essence `#10`, shrine `#5`, azmeri `#2`, Summoning Circles = named `StoneCirclesChance`.
Rogue Exiles = `#1`: the game's "Extra Content" keyword lists SIX kinds (Shrines, Strongboxes, Essences, Rogue
Exiles, Azmeri Spirits, Summoning Circles), and `MapsMoreEverything` raises exactly one column beyond the five.
Still undecoded: partners `#3/#6/#11/#20`, `#17` (15 on maps only), `#4` i32[4] weights. Named Abyss/VaalTemple/
Expedition/Ritual are 0/100 flags. Values shown as "%" (an interpretation: same table uses 100 = always).
Map usage: Maps 75, MoreShrines 10, MoreEverything 8 (+1 NoAbyss = Copper Citadel), MoreEssences 5,
MoreStrongboxes 4, MoreAzmeriSpirits 4, Expedition 11 (logbooks, all-zero odds), None 73.

**The 8 maps with no flavour (Arroyo, Geode, Karst, Mezzanine, Terrace, Freight, The Voyage, Precursor Vault)
are UNUSED**: no EndgameMaps (Atlas node) row in ANY snapshot 0.1-0.5.5f, absent from every per-map table.
User: "never seen them". Now `UNUSED_MAP_AREA_IDS` in util.ts (folded into `isDevAreaId`, so areas AND
monsters drop them; resolve-areas THROWS if one gains an EndgameMaps row). No data rule separates them from
real unreferenced areas (The Realmgate, Copper Citadel quest arena), hence a list. Side effect: Benedictus and
Rattlecage became campaign bosses (their only "map" spawn was an unused map). 301s in ui `public/_redirects`.
`FlavourText` `MapWorldsGeode/Terrace` are PoE1 Atlas leftovers, NOT these maps.

**EndgameMaps `SpecialMapText/FlavourText/HelpText`** = special-map panel (title, line, unlock rule) for The
Jade Isles, Sacred Reservoir, Derelict Mansion, Sealed Vault -> `special` on the area.

Related: [atlas-feature](atlas-feature.md), [dont-declare-data-absent](dont-declare-data-absent.md), [liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md) (encode evidence).

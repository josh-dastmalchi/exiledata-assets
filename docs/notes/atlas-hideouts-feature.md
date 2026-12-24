---
description: "/atlas/hideouts SHIPPED 2026-11-14 (ext e93e5b3, ui 258eddd): the Corrupted Precursor Beacon, from two dat tables the community schema does NOT define. Introduces local-tables.json for schema-less tables and a `notInSchema` report in catalog:tables. Read before touching a table the schema lacks."
type: project
updated: 2026-12-13
---

# Atlas Hideouts

SHIPPED 2026-11-14 (ext `e93e5b3`, ui `258eddd`). Built 2026-11-13 from the re-survey in [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md). Live mechanic since 0.5.5f
(Nov 5, shipped with the supporter packs; the Nov 9/10 hotfixes fix its rewards, so players use it).

**⭐ The blind spot that hid it:** `catalog:tables` walks the SCHEMA's table list, so a table GGG ships
before poe-tool-dev/dat-schema names it is invisible to the catalog, `audit:coverage` and the row-count
oracle. `EndgamePlayerHideoutRewards` (1,202 rows) and `EndgamePlayerHideoutApplyMods` (14) were in the
bundle with no schema entry. Now: `catalog:tables` lists the table directory and reports `notInSchema`
(logged, and in table-catalog.json). Check that line on every patch run.

**Schema-less tables: `dat-export/local-tables.json` + `local-schema.ts`.** Our own layout, merged into
whichever schema extract-tables-clip loads (vendored/era/fallback), so config.json lists the table
normally. Guards: throws if upstream starts defining the table (retire the entry); throws if the file's
row width differs from the recorded `rowWidth`; `schema:check` skips local tables and reports
retirement; `local-schema.test.ts` asserts each layout tiles its width. Derivation method is in the
file's `howToDerive` (8-byte words, string offsets, 16x0xFE = null foreignrow).
**2026-12-13: both tables RETIRED from local-tables.json** (now empty, the mechanism stays): upstream defines them
with our layout byte for byte but leaves `Name`, `MinMaps`, `MaxMaps` unnamed, so those three names now come from
`rename` overrides in `schema-overrides.json` (version-gated like every override). See [dat-schema-drift](dat-schema-drift.md).

**Data facts**
- Modifier types join to `Mods` by NAME only: hideout mods are `EndgamePlayerHideout<Type><Effect>` with
  `Mods.Name` = the type label; hand map `HIDEOUT_TYPE_MOD_NAME` in resolve-atlas.ts, asserted both ways.
- Zero-valued stats on those mods must be dropped (else "0% increased Waystones found in Area").
- Stats with NO text in any csd (searched all of data/statdescriptions): `<mechanic>_additional_core_league_level`,
  `map_contains_powerful_map_boss`, `map_tormented_spirit_migrate_chance_%`, `map_spawn_at_least_sacred_X_spirits`.
  Two Azmeri mods therefore render identically; copy-catalog shows the line once.
- Reward groups are rules on the reward ID; uniques are the fallthrough, checked against `Words`
  (wordlist of the stash uniques, NOT UniqueStashLayout alone: unique Tablets have no stash slot).
  Reward display name can differ from Words: `HuskofDreams` shows "Reverie" (live name), typos
  "Byrnabas", "Splinter of Lorrata"; `alias` carries the Words name. A reward may also use a name GGG has
  since changed ("Aerisvane's Wings", "Rod of Enervation"): copy-catalog's `FORMER_UNIQUE_NAMES` (built from the roster's `formerNames`) routes those, and a reward with
  a page is never "Unverified" (2026-12-24). "Vow of Naoma" has no Words row because Words still says The Dancing Mirage.
- Unnamed bool on 9 reward rows (10,000x Hiveblood, the "of Unmaking" weapons, Fishing Rod): meaning
  unknown, not rendered. Could be "disabled"; unverified.
- `Mods.*Hardmode` columns (new at 0.5.5) are PoE1 Ruthless residue. Don't re-propose.

**Not built from the same survey:** AbyssAtlasPatterns (3 fissure patterns x 6 step mods),
AzmeriWoodsDustType (4 wisp types with prose, for the Azmeri page), UltimatumModifiers.NextTier.

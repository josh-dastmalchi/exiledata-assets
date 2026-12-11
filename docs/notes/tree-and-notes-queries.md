---
description: "How to answer passive-tree / unique / patch-note build questions from local data with one-off node scripts (fields, file locations, traps)"
type: reference
updated: 2026-12-11
---

# Tree/notes queries

Used for [build-theorycraft-1-0](build-theorycraft-1-0.md). Scratchpad scripts don't survive; rewrite them as single `node` scripts (allowlisted, see [bash-permission-friction](bash-permission-friction.md)).

- **Tree:** `C:/dev/exiledata-assets/skilltree/tree-data.json` (GGG export). 0.5.5 = `git -C C:/dev/exiledata-assets show 06a09cb~1:skilltree/tree-data.json` (load via `execSync`, `maxBuffer: 1e9`). Nodes keyed by `skill`; `stats[]` carry `[Keyword|Label]` markup, strip it before regex.
- Node fields that matter: `ascendancyId` (e.g. Huntress1 = Amazon; map via `classes[].ascendancies[{id,name}]`), `isNotable/isKeystone/isMastery/isJewelSocket`, `classStartIndex` (6 shared starts: Ranger/Huntress, Duelist/Mercenary, ...), `grantedSkill` (gem JSON incl. tags + `secDescrText`), `variantEffects` (choice nodes like Bannerlord), **`unlockConstraint.nodes`** (notable LOCKED behind other notables, e.g. The Cup Runneth Over needs the 3 Chalices; the planner search won't find it), `keystonesInRadius`.
- `unlockConstraint` has two kinds: `{ascendancy: 'Druid1'}` (197 Oracle Unseen Path nodes) vs node-gated `{nodes}` (28: 15 main-tree, 12 Master at Arms, 1 Spirit Walker). Filter on `!unlockConstraint.ascendancy` AND `!ascendancyId` for the main-tree list.
- `keystonesInRadius` = GGG's precomputed Entwined Realities (Oracle) list; 1.0 radius 965 vs 1379 (jewel radii -30%).
- Point cost: BFS over `out`/`in` excluding ascendancy nodes from the class start; add unlockConstraint nodes or the cost is understated.
- **Patch notes:** `C:/dev/exiledata-extraction/data/patch-notes.json`, `releases[]` (find `version === '1.0.0'`), items `{text, depth}`; unique changes are depth-1 children under "Reworked/Rebalanced Unique item: X".
- **Uniques:** `unique-mods.json` (`mods` is an OBJECT keyed "Name|Base", `fixed[]` lines) is the 0.5.5 trade crawl; `unique-items.json` (`uniques[]`) gives slot via `classId`. New 1.0 uniques are absent until extraction.
- `affixes.json` has flask prefixes (Seething instant, Recovery-rate tiers) and orphan unique mods (likely PoE1 leftovers). Gem Spirit cost: `base-items.json` `gem.spiritReserved`.

---
description: "PoE2 `.ot` object templates are a SECOND game-data source outside the dat tables — per-entity properties (corpse_usable, Stats immunities) with extends-inheritance, UTF-16LE, lowercase in the bundle path index"
type: reference
updated: 2026-12-11
---

# .ot object templates

**Discovered 2026-07-28 while hunting the spectre gate.** The `.datc64` tables are not the whole game
dataset. `Metadata/**/*.ot` files in the bundle are per-entity **object templates** holding properties
that appear in NO table — this is why five successive table/tag/enum sweeps for spectre-ability failed.

**Format:** UTF-16LE text (decode with `new TextDecoder('utf-16le')`), a `version 3` header, an
`extends "Metadata/Monsters/Monster"` line, then named sections with `key = value` pairs:

    Life    { corpse_usable = false }
    Stats   { base_cannot_be_stunned = 1  cannot_be_knocked_back = 1 }
    Pathfinding { immobile = true }

**Gotchas, all of which cost time:**
- **The bundle path index stores these paths LOWERCASE.** Filtering `f.startsWith('Metadata/Monsters')`
  returns **0 of 2,692** files. Use `/^metadata\/monsters\//i`. (Same failure family as the loose
  `.bk2` videos in [dont-declare-data-absent](dont-declare-data-absent.md) — the index is not a faithful mirror of what you can fetch.)
- **Arg order is `getDirContent(dir, pr, idx.dirsInfo)`** and `getRootDirs(pr, idx.dirsInfo)`. Passing
  `idx` instead of `idx.dirsInfo` throws `First argument to DataView constructor must be an ArrayBuffer`.
  Copy the walk from `survey-art.ts`.
- **`extends` inheritance is mandatory to resolve.** Every template has a parent; a value can be set
  anywhere up the chain (the 7 Delirium exceptions all inherited `corpse_usable` from one shared base).
  Walk child→parent, first explicit value wins, merge Stats child-first.
- **A dat variety may have NO template of its own.** Fall back to `BaseMonsterTypeIndex`, then the
  `InheritsFrom` string[] column (68 of 2,734 varieties end up with no template at all).
- **An opt-out flag reads as absence.** `corpse_usable = false` appears in 153 templates and `= true` in
  **none** — so the default is true and only the negation is stored. Don't mistake "not present" for
  "not applicable".

**What it yielded:** the spectre gate (`corpse_usable`, 595 of 2,734 varieties effectively false) and a
second source for intrinsic immunities that nearly doubled defence coverage (44 → 94 monsters). Extracted
by `dat-export/extract-monster-templates.ts` → `data/monster-templates.json`, run as
`npm run extract:templates`. **It is NOT covered by the table catalog and must be re-run per patch**
alongside `extract:tables`; the resolver warns and degrades to PoB if the file is missing.
Update 2026-12-11: PoB is gone from resolve-monsters. A missing `monster-templates.json` now only warns
(spectre membership, template defences and `ignoresAS` will be wrong) and stamps "TEMPLATES MISSING" in the
summary line (`resolve-monsters.ts` ~L92-101, ~L927).

**FULL TREE SURVEY DONE 2026-07-28 — the monster tree was the jackpot and the rest is mostly exhausted.**
8,040 `.ot` files total, bucketed by tree with sampled section/key frequencies:

    2829 terrain   2692 monsters   620 miscellaneousobjects   501 pet   419 projectiles
     393 npc       256 effects     104 chests                  78 critters   61 questobjects
      57 mapdevices  10 items      10 doodads   6 shrines   3 characters

- **`metadata/items` is a DEAD END for item data — only 10 files, and they aren't item definitions.**
  Their keys are `animated_object` / `base_speed` / `scale` / `actor` / `on_end_flinch_bwd_01` /
  `base_maximum_life`: these are *animated item entities* (animated weapon/armour minions), not bases.
  Do not go looking for per-base properties here.
- **terrain / pet / projectiles / effects / critters** = rendering, animation and AI plumbing
  (`object_size`, `blocking`, `no_serialise`, `animated_object`). No player-facing data. Skip.
- **Still worth a look IF we build the matching feature, not before:**
  - `chests` (104) — a real `Chest` section on ~40% of samples plus `rarity`; pairs with the untapped
    `Chests` dat table (1,031 rows) for strongboxes.
  - `npc` (393) + `questobjects` (61) — `block_quest_flag` / `unblock_quest_flag` /
    `per_player_quest_flag_state_visible_1` / `required_quest_flag` / `display_text`: per-entity quest
    gating, relevant to a quest-progression feature (`QuestFlags` / `QuestStates`).
  - `mapdevices` (57) — `is_interactable_map_device`, portal-count state.
  - `miscellaneousobjects` (620) — mostly plumbing, but a `Stats` section appears on a few.

**Generalises:** any "this per-entity flag isn't in the data" question should still check `.ot` before
concluding — but for MONSTERS we have already mined it, and for ITEMS there is nothing to mine.
See [monster-data-investigation](monster-data-investigation.md), [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [game-data-first](game-data-first.md).

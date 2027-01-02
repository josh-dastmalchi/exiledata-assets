---
description: "User rule 2026-12-11: fix gaps in upstream sources (GGG's tree export, tree-core) in OUR code, record each workaround here, and look for the real fix at every update. Lists the live workarounds."
type: feedback
updated: 2027-01-02
---

# Fix upstream gaps in our code; re-check them at each update

User, 2026-12-11: *"we'll fix things in app, just note what we did, and to look for real fixes when we update."*

This replaces the 2026-07-22 advice in [classes-guide-section](classes-guide-section.md) ("don't reverse-engineer
overrides in the app layer; fix the tree-core normalizer, open a PR upstream").

**Why:** an upstream fix (a GGG export change, a poe2-toolkit release) is out of our hands or slow; an app-side fix
ships now. The cost is that workarounds go stale silently, so they have to be listed and checked.

**How to apply:**
- When an upstream source is wrong or incomplete, fix it in our code. Say so in a code comment AND add it to the list
  below (what it compensates for, and how to tell upstream has caught up).
- At every game update and every tree-core bump, walk the list. If upstream now does it, delete our workaround and
  its line here. A workaround that compensates for a bug can invert the data once upstream fixes the bug
  ([liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md)), so prefer workarounds that turn themselves off.

## Live workarounds (2026-12-11)

- **`exiledata-assets/scripts/vendor-skilltree.mjs`: rebuilds the top-level `edges` table** the 1.0 export dropped
  (arcs moved to per-node `connections`). Only runs when `edges` is missing.
- **`vendor-skilltree.mjs`: synthesizes `replaces` for Abyssal Lich** (`REPLACING = { Witch3b: 'Witch3' }`). The
  1.0.0 export omits it and tree-core then drops the ascendancy from the picker. Logs "already has replaces" once
  the export ships the field; then delete the entry. Verified 2026-12-11: Abyssal Lich in the Witch picker, its art
  on the Lich disc. A NEW replacing ascendancy (one with no start node of its own) needs adding to the table.
- **`exiledata-ui/.../skill-tree/override-nodes.ts` (`withOverrideNodes`)**: merges the `skillOverrides` targets
  that tree-core's `normalizeGggTree` drops (it keeps only `generic_attribute*`), so class/ascendancy overrides
  resolve (ui `edf0822`). A no-op once tree-core keeps them.
- **`exiledata-ui/.../skill-tree/variant-choices.ts`**: pick-one variant options and their unlocks, plus a mirror
  of tree-core's unexported keyword cleanup. Goes away if tree-core exports or handles it.
- **`exiledata-ui/.../skill-tree/tree-scene.service.ts` (`ascendancyFlavour`)**: parses ascendancy flavour banners
  from the raw export because tree-core drops them.

## Walk of 2026-12-11 (GGG export still `73854d1` "1.0.0 preview"; tree-core 3.1.1 released upstream)

- edges rebuild: STILL NEEDED. Export unchanged, and tree-core 3.1.1's normalizer still reads arcs only from `raw.edges`.
- `replaces` synthesis: STILL NEEDED (export unchanged).
- `withOverrideNodes`: STILL NEEDED. tree-core 3.1.1 reads `skillOverrides` for attribute choices and variant picks
  only; the `overridePairs` targets are still dropped.
- `variant-choices.ts`: MIGRATED 2026-12-11 with the tree-core 3.1.1 upgrade (see
  [dependency-upgrade-policy](dependency-upgrade-policy.md)). tree-core now runs the picks (`variantChoices`,
  `chooseVariant`, unlock on a pick, Pathfinder alternate class starts). Ours keeps only what it doesn't do: the
  option cards' extras (`choices`: granted skill, item, unlocked passives), hiding the "Warband: …" placeholders once
  Lessons in War has a pick (`hidePickedPlaceholders`), the warband swap that MOVES points to the same slot
  (`pickRemap`, run before `chooseVariant`), and `settlePicks` (an allocated variant node always gets its first
  pick written down, as tree-core counts it). `applyVariantPicks` is gone.
- `ascendancyFlavour`: STILL NEEDED.
- Not upstream, but temporary: the tree-additions plumbing (empty at 1.0; KEPT dormant by the user's call, see
  [skilltree-feature](skilltree-feature.md)) and the tree's reveal lookups (`itemSkills`, `skillRoutes`; REPLACED
  2026-12-11 by `grants` in skilltree.json + `granted-items.json`, see [reveals-retirement-1-0](reveals-retirement-1-0.md)).

## Walk of 2026-12-13 (GGG export still `73854d1`; tree-core 3.5.1 TAKEN; dat-schema pulled to 1,687 tables)

- edges rebuild, `replaces` synthesis, `withOverrideNodes`, `ascendancyFlavour`: ALL STILL NEEDED. The export is
  unchanged; tree-core 3.5.1's normalizer still reads arcs only from `raw.edges` (3.5.0 only added `arcOrbit`) and
  still keeps only attribute choices + variant picks from `skillOverrides` (its new `shownNode`/`overrideTargetIds`
  work on whatever `overridePairs` targets the data has, so they rely on our merge).
- NEW, dat-schema side (`exiledata-extraction/dat-export`, see [dat-schema-drift](dat-schema-drift.md)):
  - `schema-overrides.json` WorldAreaLeagueChances: swaps upstream's ExpeditionChance/RitualChance back (the data
    says @112 is Ritual). Throws once upstream changes either column.
  - `schema-overrides.json` EndgamePlayerHideoutRewards / ApplyMods: our `Name`, `MinMaps`, `MaxMaps` on columns
    upstream leaves unnamed. Throws once upstream names them; then switch to upstream's names and delete.
  - `resolve.ts` `PoE1_ONLY_GENERATION_TYPES` (33, 37): keeps PoE1 league names off PoE2 mods. Delete an entry if a
    PoE2 schema names the value for what it is.

## Walk of 2026-12-14 (GGG export still `73854d1`; tree-core 3.6.0 TAKEN, poe2-toolkit origin `2b5857f`)

Probed by normalizing the vendored 1.0 `tree-data.json` with 3.6.0 (a throwaway node script):
- edges rebuild: STILL NEEDED. Without the table, 0 of 3990 arcs get a centre.
- `replaces` synthesis: STILL NEEDED (export unchanged; tree-core honours the field when present).
- `withOverrideNodes`: STILL NEEDED. All 236 `overridePairs` targets (classes + ascendancies at 1.0; the 74 above
  was the 0.5 count) are missing from `data.nodes` without our merge. 3.6.0 only added markup/flavour to the
  attribute and variant-pick paths.
- `ascendancyFlavour`: STILL NEEDED. `AscendancyDef` carries no flavour; 3.6.0's new `flavourText` is per variant pick.
- `variant-choices.ts`: unchanged. 3.6.0 now EXPORTS the cleanup as `plainText`, but it strips `<underline>{…}` too,
  which our option cards keep for app-stat-text, so our keyword-only cleanup stays (comment updated).
- Fixed upstream, no workaround of ours involved: 65 jewel sockets were named `[Jewel] Socket` (raw markup); 3.6.0
  reads them as "Jewel Socket" / "Sinister Jewel Socket".
- ⭐ Root cause of edges / `replaces` / `withOverrideNodes`: they are SOURCE mismatches, not library bugs as such.
  tree-core's normalizer tracks the shape upstream's own `tree-extractor` (2.4.1) writes, not GGG's 1.0 web export:
  the extractor emits an `edges` table, `replaces`, AND the override targets as data-only entries in `nodes`
  (`buildTree.ts`, "Override target nodes aren't in the graph"), where GGG's export puts them in `skillOverrides`.
  Feeding it the extractor's `data.json` would retire all three (our vendor steps and the merge are no-ops on it).
  It does NOT emit ascendancy `flavourTextRect` banners, so `ascendancyFlavour` would need another source.
  Swapping sources (sprites, CDN layout, the stale-preview question) is its own decision; not taken.
- Opportunity, not built: 3.6.0's `statsMarkup` (4580 nodes) keeps `[Spell]`-style keyword links, so tree tooltips
  could open KeywordPopups.

## Walk of 2026-12-31 (GGG export `1a72b08` 1.0.1; tree-core 6.0.0 + tree-scene 6.0.0 TAKEN, poe2-toolkit origin `ffb4635f`)

- edges rebuild, `replaces` synthesis, `withOverrideNodes`, `ascendancyFlavour`: ALL STILL NEEDED (checked through
  `origin/main` 6.0.0 as well; `normalizeGggTree` still reads arcs from `raw.edges` and only keeps attribute/variant
  entries from `skillOverrides`).
- `variant-choices.ts`: unchanged; `3.7.0`'s `migrateVariantChoices` is now wired in `share-link.ts` for pre-1.0.1
  Path Seeker links.
- Fixed upstream in 3.8.0: `TreeNode.hideConnection` drops 19 stray connection lines in `buildScene`.

## Walk of 2027-01-02 (tree-core 6.2.1 + tree-scene 6.2.1 TAKEN)

- edges rebuild, `replaces` synthesis, `withOverrideNodes`, `ascendancyFlavour`: ALL STILL NEEDED (6.0.0 -> 6.2.1
  tarball diff only adds Atlas tree support and an `arcOrbit` fallback in `connections.js`).

Related: [poe2-toolkit-reference](poe2-toolkit-reference.md), [tree-core-upstream](tree-core-upstream.md),
[poe2-1-0-launch-prep](poe2-1-0-launch-prep.md).

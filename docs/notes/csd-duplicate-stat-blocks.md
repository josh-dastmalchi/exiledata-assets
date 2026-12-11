---
description: "A .csd stat-description file can define the SAME stat id twice; the later block is the live wording and our index used to take the first (stale) one. Fixed + SHIPPED 2026-08-26 (ext 5ccaa48, ui b831bc9) by dedupeWithinFile in csd-dedupe.ts. Includes the @-style table-label exception and the symptom that exposes this class of bug."
type: project
updated: 2026-08-26
---

# CSD duplicate stat blocks

**One `*_stat_descriptions.csd` file can define the same stat id SET twice, and the LATER block is the
live wording.** These files are maintained by appending, so a re-worded stat leaves its stale block
sitting above the new one. Our consumers index **first-wins** (`stat-render.ts` `buildStatIndex`:
`if (!byId.has(id))`), so we rendered text the client no longer shows.

Fixed 2026-08-26: `dat-export/csd-dedupe.ts` (`dedupeWithinFile`, 8 unit tests in `csd-dedupe.test.ts`),
applied per file in `resolve-stat-descriptions.ts` **before** the files are concatenated, so cross-file
precedence (first *file* wins, which keeps gem wording out of gear text) is untouched.

⭐ **THE SYMPTOM TO WATCH FOR: one mod rendering two different wordings for otherwise-identical sibling
lines means OUR text pipeline, not the game.** That is what exposed it, and it needed no external
source: `HandWrapsUniqueShareChargesWithAllies1` (Lochtonial Caress under Stonefist) carries the
Frenzy/Endurance/Power "charge on Hit" stats, and only the Frenzy line said "to nearby Allies on Hit"
while its two siblings said "to [Allies] in your [Presence] on Hit" — because only the Frenzy stat had
a stale earlier duplicate. See [stonefist-mod-transforms](stonefist-mod-transforms.md).

## Two rules, pulling opposite ways

1. **Later supersedes earlier** for the same id set. Verified on every divergent pair in the file: the
   later block is always equal-or-newer (`[Melee]` added to a melee-only stat, PoE1's "Demonic Minions"
   becoming "Spectres", keyword markup gained), never worse.
2. ⚠️ **EXCEPT a level-progression TABLE label, which must never outrank tooltip text.** The skill/gem
   files carry each stat's table row as its own later block, recognisable by the **`@`** separating
   label from value: `"[Totem] duration@{0}s"` vs the display block's `"[Totem] lasts {0} seconds"`
   (they also differ by a `..._2dp_if_required` handler). Same hazard as the existing empty-fmt
   `table_only` filter, just as a sibling *block* instead of a sibling *line*. Tightly bounded: 41
   blocks, **all** in the skill/gem files, none in general or map/atlas. 18 ids have ONLY an `@` form
   (`hundred_times_attacks_per_second`), which is genuinely how a gem stat table reads, so they are
   **skipped as superseders, never dropped**. Without this exception 9 gem stats regressed to
   `"[Fire] damage per second@{0}"`.

Keyed by the id **SET**, not single id: a stat legitimately appears under different groupings
(`attack_minimum_added_physical_damage` alone vs paired with its `maximum` twin for "Adds X to Y"), which
are alternative renderings, not redefinitions.

## Blast radius (measured, 0.5.4f)

26 duplicate id-sets in `stat_descriptions.csd`, 9 divergent; 50 blocks collapsed overall (15480 → 15430).
Net effect on shipped data: **18 affixes** (16 reworded, 2 gained keyword links), **0 base items**, 0 gem
text. The reworded ones: 11 bleed-duration ("reduced Bleeding Duration on you" → "reduced Duration of
Bleeding on You"), the frenzy-charge Presence fix, 1 melee-damage-vs-heavy-stunned gaining "Melee", 2
"Bleeding Cannot" → "cannot". `map_ritual_encounter_count_is_four` also stopped rendering another mod's
text entirely, though no live affix uses it.

⚠️ **Deferred consequence for the patch-diff.** `catalog-changelog.ts` re-resolves both sides from each
snapshot's **archived** `resolved/stat-translations.json`, and the dedupe lives in the extractor, which
re-resolve does not run — so all current transitions are unaffected. But when the NEXT patch is
snapshotted with the new extractor, the `0.5.4f -> next` transition will show these ~10 stats as text
changes that are OURS, not GGG's. Same class as the charm-`duration` false-diff the changelog header
documents. Fix then by re-archiving 0.5.4f's `resolved/stat-translations.json` or filtering the ids.
See [patch-diff-feature](patch-diff-feature.md).

## What is NOT this bug

15 visible "nearby allies" strings still ship, and they are the dat's own **skill-description prose**
(Banner skills, Mother's Ward, the healing-runes support, the Azmerian Wolf, one keyword popup) plus
PoE1-leftover affix rows that no page renders. Those are single-source strings with no Presence variant
anywhere in the dat, so there is nothing to supersede and rewriting them would mean inventing game text.
Don't "fix" them. See [dont-declare-data-absent](dont-declare-data-absent.md) for the opposite failure mode.

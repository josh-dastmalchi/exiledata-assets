---
description: "The 2026-07-16 sibling-repo audit: what shipped (vendored BC7/DDS decoder, PoB range merge, gem-preferring stat wording), and three CLOSED decisions not to re-litigate. The one pending item (weapon-set/passive-point budget) now comes from the dat (QuestStaticRewards, 2026-11-13); only the tree consuming it is unbuilt."
type: project
updated: 2026-12-11
---

# Pipeline upgrades status

Audited three sibling repos ([poe2-toolkit-reference](poe2-toolkit-reference.md), [exile2exile-reference](exile2exile-reference.md),
[pathofbuilding-poe2-reference](pathofbuilding-poe2-reference.md)) for extraction/rendering wins. Canonical doc:
`exiledata-extraction/PIPELINE-UPGRADES.md`.

**Shipped and live:** the pure-Node **DDS/BC7 decoder** vendored into `dat-export/{bc7,dds}.ts` (ImageMagick
dropped from all art extraction; BC7 proved pixel-exact, and the one mode-2 difference was magick's bug);
**affix range reconciliation** in `stat-render.ts` (PoB's mergeRange — picks the line for min AND max, and on
a template flip renders the max as a single value, killing `(-30–30)% reduced …` garbage); **gem-preferring
stat wording** ("25% increased Minion Attack Speed", not "Minions have…") for gem rendering only, gear
unchanged; and PoB-mirrored **stat handlers**, including a ÷10000 ordering bug that had rendered
"recover 1000%…" for 1%.

### ⏳ The only thing still pending

**Weapon-set / passive-point budget from PoB's `QuestRewards.lua` (= 24)** — resolves the open gap in
[skilltree-feature](skilltree-feature.md).
Update 2026-12-11: the PoB source is SUPERSEDED. The dat has the number: `QuestStaticRewards` `#7` = weapon-set points,
`#1` = passive points, 24 + 24, extracted 2026-11-13 (ext `2151bda`, `data-src/quest-bonuses.json`, /quests/bonuses;
[quest-permanent-bonuses](quest-permanent-bonuses.md)). What is still unbuilt is the tree USING it: no budget field in
`skilltree.json` and no cap in `passives-tree-page.ts` (weapon sets are passed as `{}`). That is tree feature work, not a
pipeline item.

### ❌ Closed — do not re-litigate

- **Patch poller + CI contract gate (Part 3): user SKIPPED.** If ever resumed, the recommended scope is the
  SMALL slice — a one-shot `poll-patch.mjs` (TCP protocol per [exile2exile-reference](exile2exile-reference.md)) plus
  patch-agnostic contract tests (non-zero counts, required fields, icons resolve) — **not** headless-CI
  extraction with cross-repo auto-PRs, which is heavy and low-ROI for infrequent patches.
- **Economy loot-filter "cheap wins" (Stage 4): CLOSED as a no-op** (user: leave as is). Our
  `filter-compiler.ts` already matches or exceeds exile2exile's ideas. Confidence-weighting by `listings`
  looked promising but affected ~3 items live, and **loot-filter asymmetry favours SHOWING** — damping risks
  hiding a real valuable drop. See [filter-generator-feature](filter-generator-feature.md).
- **The PoB thread is FULLY CLOSED.** Drop-source overlay shipped (`unique-sources.json`, 49 uniques →
  `dropSource` on tooltips). The reconcile's 21 range-drift lines split into a real crawl bug — **multi-stat
  mod magnitude misalignment**, where one trade mod backing several stat lines shares one magnitude blob
  with no per-mag hash, so `renderMod` filled `#`s from index 0 and put the wrong value on the wrong line
  (Hyrri's Ire rendered "0%") — fixed by `alignMags`; and 16 PoB-stale value diffs needing no action.
  ⭐ **The crawl is authoritative over PoB, always.** Two decisions followed: **no backfill of the 11
  untraded uniques** (all had ZERO live listings, identical to the retired bucket; PoB's obtainability is
  not trustworthy — a missing `Source:` line does not mean unobtainable — so surfacing them with
  unverifiable text-only mods would make the catalog less trustworthy), and **`dropSource` stays
  display-only**, declined as a chancing-value gate because its coverage is too partial to be the
  authority (it knows Temporalis→Zarokh, misses The Gnashing Sash). See [chanceability-not-derivable](chanceability-not-derivable.md).

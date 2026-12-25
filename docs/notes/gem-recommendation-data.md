---
description: "DONE — the game's curated recommended-supports-per-skill (SkillGemSupports) is extracted and live on every skill hub. Two closed decisions: SkillGemInfo synergies are a stale PoE1 DEAD END (only 4 of 204 rows reference a live skill), and 'Recommended for [class]' is WON'T DO. Do not resurface either."
type: reference
updated: 2026-09-05
---

# Gem recommendation data

The dat carries curated gem-recommendation data (the user, a domain expert, flagged that it existed).
**The headline feature shipped and this thread is CLOSED** — kept for the two "don't rebuild this" rulings
and the tier-grouping lesson.

### ✅ Live

- **`SkillGemSupports`** (410 rows) — an ORDERED list of recommended supports per skill, the game's own
  "supports for this skill". Extracted via `resolve-skills.ts`, synced, and rendered as the tiered
  "Recommended supports" table on `/skills/:skillId` (plus "Other applicable supports", which since 2026-12-24 follows
  the game's own type rule instead of tags: [untapped-data-survey-2026-12-24](untapped-data-survey-2026-12-24.md) item 1).
- **`GrantedEffectsPerLevel.CostMultiplier`** (120 = +20% more cost) → support `gem.costMultiplier`.
- **`SupportGems.Family`** → the `/supports` family FILTER (134 families).

### ❌ Two closed decisions — do NOT resurface

- **`SkillGemInfo` synergies are a DEAD END** (verified 2026-07-20). The table is stale PoE1/early-EA data:
  its ids are legacy (`"Blight&ArcaneSurge"`, misspelled `"EtheralKnives"`) and only **4 of 204** rows
  reference a skill that exists in PoE2. `SkillGemsKey` always resolves to the SUPPORT, never the skill, so
  there is no skill foreign key to fix — `synergies[].skillId` is null on all 204 and that is not a join bug.
  `SkillSynergy` + copy-catalog's synergy emit still exist and attach nothing. Revisit only if GGG
  repopulates the table.
- **"Recommended for [class]" is WON'T DO** (user, 2026-07-21). `ShopItemRecommendation` (31 sets) +
  `Characters.StartSkillGem` (8) are extracted but deliberately unsurfaced. Not a pending task.

### ⭐ The lesson worth keeping — group by NAME, not by the dat's `family`

Collapsing support tier variants on `/supports` failed the first time because it grouped by the dat `family`
key, which **lumps in differently-named lineage supports** (the ArmourBreak family is Armour Break I/II/III
*plus* Breachlord's Rift and Styrn's Ferocity). Correct key is the tier BASE-NAME — the name minus a trailing
roman numeral (`/\s+[IVX]+$/`). Two follow-on traps: some tier-1 gems are UNNUMBERED ("Accelerated Growth"
alongside "Accelerated Growth II"), so label the group with the full base name (a common-prefix trim chops it
to "Accelerated") and show each gem's FULL name when expanded (a numeral alone is blank for tier 1).

Related: [skills-page-revamp](skills-page-revamp.md), [dataset-backed-page-recipe](dataset-backed-page-recipe.md).

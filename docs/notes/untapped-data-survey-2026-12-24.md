---
description: "2026-12-24 re-survey at 1.0.1.3: the 79 unlabelled 1.0 tables and all 695 unpulled named columns. Support lists, map monsters and lineage flavour text are BUILT; the rest is a ranked list of unbuilt content, plus what was rejected. Read before re-surveying."
type: project
updated: 2026-12-24
---

# Untapped data survey 2026-12-24 (1.0.1.3)

Follows [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md) and [link-survey-2026-12-09](link-survey-2026-12-09.md).
The user picked items 1, 2 and 5 below; those are built (2026-12-24), the rest is not. Method: every populated table
dumped to scratch with unnamed columns kept as `#<index>`, using `.cache/schema-patched.json`. The live install was build 27643583
(1.0.1.3 is 27639729; Hotfixes 4 and 5 were notes only).

The 695 columns: 90 empty, 25 constant, 190 art/sound/animation/achievement, 390 read one by one.

## Was wrong or incomplete on the site, now fixed

1. ✅ BUILT. **"Other applicable supports" on skill pages was wrong.** `copy-catalog.mjs` matched gem TAGS (any shared tag, and
   the 93 of 589 supports with no tags went on every skill). The game has the real rule. Measured over 561 skill pages:
   98,719 of 151,050 listed supports failed it (65%), and 29,745 of 88,572 valid ones were missing (34%). Example: Spark
   listed Accelerated Growth ("Supports Plant Skills") and lacked Brutality ("any Skill that deals damage").
   - Rule: `GrantedEffects.AllowedActiveSkillTypes` / `ExcludedActiveSkillTypes` against `ActiveSkills.ActiveSkillTypes`.
     Both are POSTFIX expressions: the `ActiveSkillType` rows `AND` / `OR` / `NOT` are operators, and any true value
     left on the stack is a match. Empty Allowed = no limit. Allowed also sees `MinionActiveSkillTypes` unless
     `IgnoreMinionTypes`. Respect `CannotBeSupported`.
   - ⚠️ Test EVERY effect the gem grants (`GemEffects.AdditionalGrantedEffects`), not just the main one.
   - Control: the game's own `SkillGemSupports` recommendations. Main effect only: 561 of 6,511 fail. All effects: 6
     fail (Herald of Chayula x2, Ancestral Cry, Apocalypse, Ice-Tipped Arrows, Scapegoat). Those stay listed as recommended.
   - `SupportWeaponRestrictions` (rows of `WieldableClasses`) is applied too: a bladed-weapon support skips a mace skill.
   - Where: ext `support-rules.ts` (the rule, tested) -> `skills.json` `supportFits` -> copy-catalog. Keyed by gem base id,
     not skill id, because some skill ids belong to several gems.
2. ✅ BUILT. **Map pages listed only the boss.** `EndgameMaps.MonsterPacks` (149 maps) joins through `MonsterPackEntries` (already
   extracted). 417 monster/map rows added, in `resolve-monsters.ts`. Traps: [bestiary-feature](bestiary-feature.md), last section.

## Real content, unbuilt

3. **Conquerors (32 tables, none extracted).** Clean joins: 77 troops with description, tags, resistances and traits
   (`ConquerorsTroopTypes.#6` -> `ConquerorsTroopProperties`), 137 rows with veterancy (`#23`), 26 matchups
   (`ConquerorsTroopAdvantages` `#0` beats `#1`, both TroopTypes rows, consistent with the traits), 69 buildings with
   cost (`#1`) and prerequisite (`#3`), 22 named missions with enemy line-ups, 107 campaign recruits. Unnamed numbers
   (unit life/damage, power, gold) are GUESSES until checked in game. `ConquerorsCastleEvents` is tagged DNT: skip.
   Portrait art is listed in [pending-work](pending-work.md).
4. **Prospero's Coin (Assassin).** 337 `AssassinCoin*` mods resolve but have no page. `AssassinCoinQuests` names 89
   bosses, one of them DNT-UNUSED. How a boss relates to its coin was not worked out.
5. ✅ BUILT. **Lineage support flavour text.** `SupportGems.FlavourText`: all 89 lineage supports on the site have one, plus
   Ahuana's Aid. Shown on the gem page and in the hover tooltip.
6. **`SkillGemCombinationSupports` (44):** two skills -> supports suited to using them together (Lightning Arrow +
   Electrocuting Arrow -> Lightning Rod). Real 1.0 data, NOT the dead PoE1 `SkillGemInfo` synergies in
   [gem-recommendation-data](gem-recommendation-data.md).
7. **`UniqueSoulEntrapment` (45):** the Soulflames a unique sword can be tempered with, 5 to 7 mods each. ⚠️ `#5`
   indexes `Mods`, not `Stats`. The sword (flavour id `FourUniqueOneHandSword16`) is not in our unique data by any
   name found, so it needs identifying first. The user does not know which sword it is (asked 2026-12-24).
8. Small: map objectives (`EndgameMaps.ObjectiveDescription`, 58 maps), `DefaultMonsterStats.AilmentThreshold` /
   `PoiseThreshold` by level, `PassiveSkillQuestStaticRewards` hints and icons (the bonuses themselves already ship).

## Open: spectres the game flags as not spectres

`MonsterVarieties.NotSpectre` disagrees with our `corpse_usable` gate: 123 monsters we mark as spectres have the flag
on every variety of that name (Karui Warrior, Count's Guard, Ice Spike, Stone Pillar). The flag alone is not the
answer either, since some bosses are not flagged. Needs an in-game check before changing anything.
The user does not know the answer (asked 2026-12-24).

## Checked, nothing to do

`Stat*Hardmode` and other hardmode columns, stash tab layouts, `ItemClasses.Can*` (PoE1 flags), quest flag links,
`WieldableClasses` stat links, `Mods.MaxLevel` (only monster, chest and PoE1 map/heist mods), `MapTiers.Level2`
(same as Level), `Duplicant*`, `GenericItemContainer*`, `Filter*`, `MapPinLogicTypes`, dialogue and credits tables.

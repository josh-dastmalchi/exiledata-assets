---
description: "/quests/bonuses (built 2026-11-13): permanent campaign bonuses from QuestStaticRewards, placed via QuestItems / MapPins.QuestFlags1 / quest links; #1 = passive points, #7 = weapon-set points; pick-one sets from pin QuestFlags3 + NPCTalk #4; user-confirmed retirements."
type: project
updated: 2026-12-11
---

# Quest permanent bonuses

Built 2026-11-13 (ext `resolve-quest-bonuses.ts` -> `data/quest-bonuses.json` + schema; ui `/quests/bonuses`,
`bonus-list.ts`, sections on quest + area pages, sidebar + Reference nav entry). 35 grants, 8 pick-one sets.
Shipped as ext `2151bda` + ui `a9b1d0d` (both on origin/main).

**Decode (0.5.5f):** `QuestStaticRewards` is keyed by QUEST FLAG. `#7` = Weapon Set Passive Skill Points (re-proven
each run against the item's "Grants two ..." text); `#1` = Passive Skill Points (equal on every book; PoB
`questPoints = 2` corroborates; game item text omits it); `#5` = ascendancy points (AscendancyPoints1-4, not shown).
`number_of_broken_faces` = hidden Facebreaker counter (user), ignored.

**Placement routes:** item via `QuestItems.QuestFlagUsed`/`QuestComplete` (metadata folder = act); area via
`MapPins.QuestFlags1` (pin's own area, else its PARENT pin's); quest via QuestKey / `QuestStates.FlagsPresent|Missing`
/ `QuestRewardType.QuestFlag` + `Quest.NormalReward` / `NPCTalk #4` -> QuestRewardOffers. ⚠️ NOT pin -> quest
(parent pin = area root, shared by every quest there). `CharacterStartQuestState` = demo/test presets, NOT liveness.
Pick-one = flags co-listed in one pin's `QuestFlags3` or one NPCTalk `#4`; matches PoB QuestRewards.lua `Options`.

**User-confirmed (2026-11-13):** Burning Heart (+10% fire, Act 2) NOT in the game -> `RETIRED`. Navali's +5% max Mana
IS real ("Eye of Hinekora - Navali's Rest") -> `PIN_OVERRIDES`, proven by that pin's flavour text naming the
bonus. MedicineWomanConsumableUsed (+5% life) is not real; the 5% life is the Molten Shrine (Molten One's Gift).
Totals now match PoB: +24 passive, +24 weapon-set, +100 Spirit, +30 life, fire 10 / cold 10 / lightning 20.
Related: [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md), [pathofbuilding-poe2-reference](pathofbuilding-poe2-reference.md), [campaign-quests-feature](campaign-quests-feature.md).

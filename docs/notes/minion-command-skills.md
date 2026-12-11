---
description: "How a gem's 'Command: {0}' effect is joined to the minion skill it commands (no dat column does it: 4 tables ruled out), and why most minion-skill numbers are not per-gem-level data. Built and shipped 2026-12-11 in resolve.ts (commandTarget)."
type: project
updated: 2026-12-11
---

# Minion command skills

Gem pages show a "Command: Gas Arrow" tab: the Command's cost + cast time, plus the minion skill's
description, cooldown and stats. Djinn ascendancy commands (Navira's Oasis…) show the minion skill's
stats and cooldown in their own tab.

- The player side is a `command_minion` ActiveSkill ("Command: {0} ", empty description). The real skill
  sits on the minion's `MonsterVarieties.GrantedEffects`, flagged `is_commandable_skill` in its stat set's
  ImplicitStats.
- **No dat join exists.** Ruled out 2026-12-11: `MinionCommands` (2 rows), `DisplayMinionMonsterType`
  (EMPTY in PoE2), `SummonedSpecificMonsters` (enemy summons only), and GrantedEffects' undecoded
  columns (SkillID, #21, #22, #29, #30, MinionType). Don't re-search these.
- Derived join, three passes, unique answers only: skill name == gem name (djinn ascendancy commands),
  then MonsterVarieties.Name == gem name with one unclaimed commandable skill, then shared CamelCase
  words in the two GrantedEffects Ids (at least 2). An unresolved Command warns and gets no tab.
- Minion skill per-level rows are mostly ONE row, a few TWO (level 1 + a far endpoint: 10% vs 109%).
  They scale with MINION level, so only stats constant across rows are shown and flat damage is
  dropped. Full 40-row tables (Shattering Roar, Ice Armour, Explosive Demise) are per gem level.
- The tab label fills {0} with the minion skill's name ("Command: Gas Arrow"); the user confirmed this
  matches the in-game text (2026-12-11).
- Shipped 2026-12-11: extraction a15beb8, ui 7e842f8.

Related: [[dont-declare-data-absent]], [[exiledata-extraction-tooling]].

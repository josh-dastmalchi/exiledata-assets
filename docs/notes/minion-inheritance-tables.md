---
description: "SIDELINED 2026-07-28, fully reverted — do not re-propose. Kept for two things: MinionStats does NOT mean player→minion inheritance (its MinionStat/PlayerStat columns read backwards), and the silent-zero trap that produced two believable-but-wrong coverage numbers in one sitting."
type: project
updated: 2026-09-05
---

# Minion inheritance tables

**DECISION 2026-07-28: SIDELINED — "it doesn't seem very useful." Do not re-propose.** Once the inheritance
reading collapsed, all that remained was a mod→minion-type reverse lookup: thin, not a feature. **Fully
reverted** — the 4 tables (`MinionStats`, `MinionType`, `MinionGemLevelScaling`, `PlayerMinionIntrinsicStats`)
were briefly in `dat-export/config.json`; that edit is undone and the orphaned tables deleted. Re-add them if
this is ever picked up.

### ⚠️ The correction: minions inherit NOTHING by default

I first read `MinionStats` as "which of YOUR stats carry to your minions" and wrote that companions inherit
your armour/evasion/ES/life. **Wrong** — the user said PoE2 minions inherit nothing by default, and the data
agrees. A row actually means:

> a minion-DIRECTED stat that lives on the PLAYER (granted by gear/passive/skill) → the plain stat id it
> becomes when applied to the MINION.

**The schema's column names read BACKWARDS:** `MinionStat` is the SOURCE (on the player), `PlayerStat` is the
DESTINATION (on the minion). Two rows settle the direction, because their destinations are named for the
owner: `maximum_life → owning_player_maximum_life`, and an ascendancy-notable-taken flag → `owner_…` (a
notable can only originate on the player). `PlayerStat` is also an ARRAY that fans out
(`companion_all_attributes_+% → strength_+%, dexterity_+%, intelligence_+%`), which only parses one way.

Of 398 source stats, **360 are minion/companion-namespaced**; not one row transfers a generic player defence
or damage stat. `MinionType2` is an **EXCLUSION** list (5 rows, never co-populated with the inclusion list
`MinionType`) — reading it as inclusion inverts every rule.

Two facts still worth having if minions ever come up: **`MinionGemLevelScaling` is exactly
`minionLevel = 2 × gemLevel`** (gem levels 1–40), the authoritative link into the `DefaultMonsterStats` curve
the bestiary already uses; and `MinionType` ids are readable on their own (`ZombieMinion` →
`number_of_zombies_allowed` / `number_of_active_zombies`).

### ⭐⭐ The silent-zero trap — hit TWICE in one investigation

`stat-translations.json` is keyed `blocks[].ids`, not `translations[]` → a clean, plausible **0/398**. And
`Mods` stat columns are `Stat1`…`Stat6`, not `StatsKey1…6` → a clean, plausible **"0 of 325 appear on any
mod"**. Both returned believable numbers instead of errors. **Always print a sanity count of the REFERENCE
SET itself** ("5314 distinct stat ids appear on Mods") before trusting any coverage ratio.

**Method lesson:** my original reading was a plausible mis-parse of ambiguous column names that no error
would ever have caught. Semantic implausibility was the only tell — same rule as [dont-declare-data-absent](dont-declare-data-absent.md).

Related: [monster-data-investigation](monster-data-investigation.md), [bestiary-feature](bestiary-feature.md), [exiledata-extraction-tooling](exiledata-extraction-tooling.md).

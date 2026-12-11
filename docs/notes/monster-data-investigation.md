---
description: "Monster/bestiary data findings — queue CLEARED and PoB FULLY REMOVED from the pipeline 2026-07-28. Spirit reservation is DERIVABLE from ExperienceMultiplier (two closed forms); companions = MonsterCategory Beast|Undead, spectres = .ot corpse_usable. Carries the defence-union trap and the field-diff verification rule."
type: project
updated: 2026-09-05
---

# Monster data investigation

Resolver = `resolve-monsters.ts` → `data/monsters.json` → bestiary. **The queue is cleared and PoB is
fully removed from this pipeline** — this file is findings only, not status. See [bestiary-feature](bestiary-feature.md).

## ⭐ Spirit reservation is DERIVABLE — the last PoB-only datum

Every prior sweep hunted for a *column holding the value* and concluded "genuinely absent". **The winning
move (the user's idea) was to trust PoB's numbers and hunt for the FORMULA instead.** Two exact closed
forms over `MonsterVarieties.ExperienceMultiplier`:

    spectreReservation   = floor(50 * (exp/100) ** 0.75)
    companionReservation = 0.3 * floor(10 * Math.sqrt(exp))

Each matches PoB on **618 of 619** monsters, and **the 1 mismatch is a STALE POB ROW, not an exception**
(Manifested Demon — PoB's numbers are exactly the exp=150 pair and its row still carries life 1.5, while
the dat now says 100). So the derived values are *more current* than PoB. No column holds the value; the
~20% value-hunt hits (including `SpotlightColour2`) are coincidence across 56 numeric columns × 5
transforms, and that sweep did include the schema's 69 UNNAMED columns. Note the shapes differ — spectre
scales `exp^0.75`, companion `exp^0.5` — so a companion costs 0.86× a spectre at exp 22 but 0.44× at 350.

## Membership — both gates are in the game data

- **Companions = `MonsterVarieties.MonsterCategory` ∈ {Beast, Undead}.** The skills name their own gate:
  `summon_beast`/`tame_beast` → `[MonsterCategory|Beast]`, `grave_command` → `[MonsterCategory|Undead]`
  (the Unborn Lich's skill — **undead companions ARE live**; ignore the `[DNT]` on
  `summon_undead_companion`). ⚠️ **Do NOT use the `beast` TAG for this** — 35 varieties carry it without
  being Beast category, and 17 of them aren't companion-eligible at all, so the tag would have made a Bone
  Colossus tameable.
- **Spectres = `.ot` `corpse_usable` + non-boss.** `bind_spectre` states no category restriction, and no
  tag separates PoB's roster (best precision 0.40 — noise). 610 of PoB's 617 are corpse-usable.
- Result: spectres 508 → **626**, companions 292 → **392**.

## PoB fully removed — the last two fields

- **Minion flat resists = the monster's OWN resist set at TIER 1, capped PER FORM.** Raw matches PoB's
  spectre resists 619/619; `min(base, 50)` matches its companion resists 619/619 — **companions cap at 50,
  spectres at 75.** ⚠️ **I shipped this wrong first:** I validated tier-1 equality against *spectre*
  resists only, applied one formula to both, and silently moved 32 companions from 50 → 75.
- **`ignoresAS` = `MonsterTypes.BaseDamageIgnoresAttackSpeed`** — present in PoE2 but **UNNAMED in the
  schema**, so `extract:tables` can never emit it. Read POSITIONALLY (build headers over every schema
  column, take the sole unnamed bool). Guard it by asserting schema row width == file row width, else bail.
- `reservationSource` is now always null, kept only because 20+ archived snapshots carry the key.

## ⭐⭐ The verification rule this session produced

**Field-diff a resolver's JSON against `git show HEAD:data/x.json`** — do not typecheck and eyeball a few
monsters. Reservation and membership showed 0 diffs (correct), which is exactly what let the resist-cap
regression hide in the same run. **Split the diff into "0 → real" (new coverage, fine) and "real →
different real" (a genuine behaviour change that needs explaining).** The second bucket is where the bug was.

## Defences — four traps

- **The immunities are NOT all on `Mods`.** Block is mostly `Mods`, the `cannot_be_*` immunities mostly
  **`Mods2`**, knockback immunity mostly **`Special_Mods`**. Walk all three or you badly under-report.
- **There is a SECOND source: `.ot` template `Stats` blocks** ([ot-object-templates](ot-object-templates.md)). Mods alone gave 44
  monsters; adding templates gave 94 (stun immunity 7 → 52). **Neither source is a superset of the other.**
- ⚠️ **The representative variant is the WRONG source for defences** (unlike tags/armour/resists). Block
  tracks weapon loadout — a Risen Rattler blocks only in its sword-and-shield variants — and a boss
  immunity can sit on a non-representative row. Rep-only reported 16 of 25 block carriers. Emit the
  **union** plus a `defenceVaries` flag and keep exact per-variant sets in `variantList[].defence`. A
  diagnostic logging "rep has none but a variant does" is what caught it; keep that kind of check.
- **UI trap:** the detail page reads every displayed stat off the ACTIVE variant, so a new field must be
  added to `variantList` too or it blanks the moment you switch. And `variants()` filters to what the page
  is about, so **never make a per-variant claim without checking `variants().length > 1`** — I shipped a
  false "this variant has none" before fixing that.

## Rare monster mods

**The authoritative player-visible pool is the `ArchnemesisMods` table** (283 rows: `Mod` → Mods index,
`Name`) — PoE2 kept PoE1's Archnemesis system for named rare mods, and `ArchnemesisMods.Name` is the
in-game tooltip name. **NOT** the 1105 raw `Monster*` domain-3 mods, whose `Mods.Name` is `"TBD"` for ~77.
Gating is `Mods.SpawnWeight_Tags` vs `MonsterVarieties.Tags`, first-matching-tag-wins. Half the mods have
flat Stat1-6 (renderable); for the other half the NAME *is* the effect ("Conjures Flamewalls").
**Who gets a pool:** `rep.type !== 'boss' || spectre || companion` — plain map bosses do NOT roll rare mods
normally, but taming a boss with them is a real goal. Validated 25/25 against user-confirmed in-game rolls.

## Two tables whose names mislead

- **`SpectreOverrides` is a SUBSTITUTION map, NOT an ability roster.** `Monster → Spectre` means "raise this
  corpse, the game spawns THAT variety instead." Only 2 of 206 source ids are in PoB's Spectres.lua vs 107
  of 143 targets — **PoB already keys on the post-override variety**, so this bridges to PoB membership
  rather than replacing it. 192 of 205 rows redirect between technical variants of one monster
  (`…Dead`/`…Emerge`, and GGG literally ships a `RiverTaniwhaNoJank`), which name-grouping already
  collapses. Only **13 rows cross entries** and carry payload. It also covers the companion path: 58 rows
  are a beast BOSS → its `…BossMinion` variety, i.e. **bosses CAN be companions when they're beasts.**
- **`StandaloneOverride` RENAMES most bosses** (Count Geonor → Geonor, the Putrid Wolf; The Executioner →
  Incarnation of Death). 85 of its 252 rows self-reference (that is how it marks a standalone); only 66
  cross-entry links survive. ⚠️ Needs an `entryByVariety` map — entries only keep the representative's id,
  so a name lookup silently misses the standalone variety.

## `MonsterCategory` vs our `creature` — the insight that unblocked it

⭐ **`creature` was doing TWO JOBS**: the browse LABEL *and* the liveness test (`if (!isBoss && creature ===
'other') continue` meant "unclassifiable ⇒ delete the monster"). Conflating them is what made switching
look risky. Split them: **label = `MonsterCategory`, nullable and never backfilled from tags**; **liveness
= the old tag heuristic, renamed `creatureFromTags`, used ONLY for the drop rule.** Membership didn't move
(890 before, 890 after, 38 relabelled).

**A null category is legitimate, not missing data** — some monsters are nothing, and the game shows no
entity-display icon for them either (341 varieties, only 23 distinct names, `corpse_usable` false on 76.8%
of them vs 13.9% of categorised ones). But it is not simply a junk marker: Boulder Ant is an ordinary
fightable monster with purpose-built `…Spectre` varieties. The Type filter has an explicit
**"Uncategorised"** option so those stay reachable. The real argument for switching was never "authority" —
some category values read worse than ours — it is that `MonsterCategories.Icon` is the entity-display art
the player actually sees.

⚠️ **Two regression traps when computing forms for every eligible variety:** (1) a beast boss's group
contains the BOSS row *and* its `…BossMinion`, so `findIndex(hasForm)` returns the boss and its stats
masquerade as the minion's — pick the summon variant by TamedMonster\* trait, then the SpectreOverrides
redirect target, then first-with-form. (2) For a boss group only the tameable variety may carry a companion
form, or the UI's boss variant filter empties and falls back to showing all variants.

## ❌ Dead ends — do not re-investigate

`Endgame_Mods` 0% populated; `MonsterMapDifficulty`/`MonsterMapBossDifficulty` all zeros (**no hidden
endgame multiplier — the level curve is the complete model**); `Magic/RareMonsterLifeScalingPerLevel` and
`MinionDoublingStatTypes` are not in the PoE2 bundle; `BestiaryCapturableMonsters` is EMPTY, so bestiary
group art can only ever be category-level.

Related: [game-data-first](game-data-first.md), [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [dont-declare-data-absent](dont-declare-data-absent.md),
[minion-inheritance-tables](minion-inheritance-tables.md).

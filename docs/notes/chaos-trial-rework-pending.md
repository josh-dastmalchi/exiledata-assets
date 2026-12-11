---
description: "Trial of Chaos (/chaos) vs the 0.5.5 rework, investigated 2026-11-14, NOTHING BUILT. Two probable live mislabels (currency 'stakes' are likely REWARDS; '10 rounds' is likely only the first leg of 30), wagers not grouped, Fates missing. Two questions open with the user."
type: project
updated: 2026-11-14
---

# Chaos trial rework pending

Investigated 2026-11-14 against a user-supplied outside summary of the 0.5.5 rework (a comparison tool, not
copy). Findings reported; the user pivoted to another task before answering. Background: [sanctum-sekhemas-data](sanctum-sekhemas-data.md).

**Questions still open with the user (ask before building):**
1. Are the 21 `UltimatumWagerTypes` currency stacks ("20 Exalted Orbs", "2 Divine Orbs") what a room OFFERS as a
   reward? I think yes: wager text says "pending Currency Item Rewards" / "Stack Size Doubled"; ClientStrings read
   "Current Rewards", "Next Reward", "Take your Rewards and end the Trial or Continue". Staking is PoE1.
   The page says "Wagers: what you can stake on a run" (my July label, pre-rework).
2. Does a level 75+ run offer "continue" past room 10 up to 30, with bosses at 10/20/30?
   `UltimatumTrialLength` still says 4 / 7 / 10 and NO table holds 30 (stat `map_ultimatum_room_limit` exists,
   no mod carries it). My inference only: three wagers carry unnamed col #27 = 25, 29, 29 (Rarity, Ruin, Danger),
   which fits "last room offered" under a 30-room cap.

**Proposed build (not started):**
1. Wagers as their own kind on `/chaos/modifiers`: 11 rows typed `Wager` / `WagerShade` (ModifierTypes 7, 8),
   currently filed as kind `stat` because `isHazard` only tests `/Daemon$/`.
2. Relabel the currency section as the currency reward pool (pending Q1). Note the name clash: "Wager" must
   mean the modifier rows, not `UltimatumWagerTypes`.
3. Reword run length so 4/7/10 is not presented as the cap (pending Q2).
4. Add the three Fates (Cowardly, Deadly, Victorious; `Metadata/Items/Ultimatum/TrialmasterKey1-3`) and
   `UltimatumTrialmasterDoorDescription` "Insert three fates to unlock the door to the Trialmaster". I did not
   check whether the page already covers them.

**UltimatumModifiers columns we don't read (292B row, schema matches)**
- Unnamed #5 bool: true on all 111 normal rows, false on wagers. #24 bool: the inverse. #26 i32: 2 on wagers,
  0 otherwise. #27 i32: 25/29/29 on three wagers. #25 list on 7 wagers ([0,4], [3], [6,1], [6,2], [7], [6], [4]):
  meaning unknown, maybe mutual exclusion or reward types.
- `TypesFiltered` (12 rows): Omnitect/Stalking Shade T1 list `WagerShade`, Wager of Ruin lists `SpawnOneDaemon`
  (mutual exclusion between the shade hazard and the shade wager, probably).
- `ExtraMods` (50 rows) / `MapMods` (3, Enraged Bosses): monster mods with exact values; descriptions mostly
  state them already. `TextAudio`: a Trialmaster line per modifier (122), flavour. `BuffTemplates` 29 rows.
- `NextTier` / `PreviousTiers`: the ladder, redundant with `PreviousTier`.

**Other tables**
- `UltimatumEncounterTypes` unnamed #2 bool is true only on Slay and Boss (kill objectives), #3 the inverse;
  #7/#8 = 600/400 (Survive 800/0), unknown. No weights for "more kill-all rooms".
- `UltimatumRooms`: still 9 arenas, 3 boss (frog, chimaera, owl). `UltimatumTrialMasterAudio` (32) is barks.
- `UltimatumWave2..9MonsterLife/Damage` mods (life +20% to +200%, damage 0 to +21%): may be PoE1 leftovers,
  undetermined. `UltimatumWagerCurrency*` mods (domain 35) and `ultimatum_wager_*` stats look like PoE1 residue.
- No Soul Core reward table found. Nothing in the data for leaving mid-run, elevators, chests.

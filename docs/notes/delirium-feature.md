---
description: "/delirium + /delirium/progression + /delirium/simulacrum + /delirium/emotions. SHIPPED (ui 142488e 2026-08-09, ext d3fc2bc 2026-08-10). Delirium's player model is in KeywordPopups, not in any Affliction table. The config-growth changelog regression it re-armed was resolved 2026-08-12."
type: project
updated: 2026-12-11
---

# Delirium feature

Update 2026-12-11: shipped as ui `142488e` (2026-08-09) and ext `d3fc2bc` (2026-08-10), both on
origin/main. The config-growth hazard below was resolved by the 2026-08-12 chain re-backfill (see
[ritual-feature](ritual-feature.md) and [patch-diff-feature](patch-diff-feature.md)); the amulet instil recipes it defers shipped 2026-08-13
([amulet-instilling-recipes](amulet-instilling-recipes.md)).

Three pages built to the [dataset-backed-page-recipe](dataset-backed-page-recipe.md) with `/ritual` as the template: `/delirium`
(the fog, shards, Deliriousness, the questline, bosses, atlas sub-tree, items), `/delirium/simulacrum`
and `/delirium/emotions`. Data: `resolve-delirium.ts` → `data/delirium.json` (75 KB) → `sync:ui` →
copy-catalog splits into `delirium/index.json` (21 KB) + `simulacrum.json` (23 KB) + `emotions.json`
(8 KB). Build 6227 → **6230** prerendered routes; `npm run check` clean in both repos.

## ⭐ THE FINDING: the mechanic is in KeywordPopups, not in `Affliction*`

`ContainsDelirium`, `Delirious`, `FracturingMirror`, `FracturingMirrorShard`, `DeliriumGigaMirror`,
`DistilledEmotion`, `DistilledEmotionAncient`, `RavenTouched` — eight definitions that state the whole
player model first-party, including the three shard classes and how a Grand Mirror seeds a Simulacrum.
The `Affliction*` tables carry constants and joins; almost no prose. This is the third mechanic whose
content sat outside its own tables (see [endgame-mechanic-survey](endgame-mechanic-survey.md)'s correction) — **for a mechanic
page, grep KeywordPopups BEFORE the tables.**

**`Affliction` is Delirium's codename and the spellings are mixed freely**: tables `Affliction*`, mods
split across `MonsterAffliction*` / `MapSimulacrum*` / `InstilledMapDelirium*`, items
`CurrencyAfflictionShard` displaying as "Simulacrum Splinter", keywords `ContainsDelirium`. Searching
one spelling finds about half the mechanic.

## Facts worth not re-deriving

- **`BlightCraftingItems.EnchantedMod` IS the emotion → Waystone-enchant join**, resolving 1:1 to
  `InstilledMapDelirium1..10`. Don't infer it from the matching index numbers — the table states it.
- ⚠️ **`BlightCraftingItems.Tier` is a 1..13 INDEX, not a power rank.** The power class is in the NAME
  (Diluted / plain / Concentrated / Potent), so `grade` is parsed off the name.
- ⚠️ **All three Potent emotions point at `InstilledMapDelirium10`**, the same rung Concentrated Liquid
  Isolation carries. Ten rungs, thirteen emotions → reads as a clamp. Ships `clamped: true` and the page
  says so rather than claiming a Potent emotion gives 50% Deliriousness. Same handling class as the
  swapped Chaos/Exalted ids in [ritual-feature](ritual-feature.md).
- **`AfflictionEndgameWaveMods` (14) is the Escalating Threats pool**, and it renders beautifully — but
  only from `Mods` via `renderModSegments`, because `affixes.json` doesn't carry monster/map mods. Each
  row pairs a danger with a reward (rarity / quantity / experience).
- **`AfflictionSplitDemons`: all 9 rows are named "Manifested Demon"** — the element comes from the mod
  category (`ColdDemonSplitRuckus` → Cold), never the name. One row is `[DNT]` (dev-only), excluded.
- **`AfflictionFixedMods` (4) is unrenderable** — one `monster_is_in_affliction_fog` marker per rarity,
  no text. `AfflictionMapReward1-9` render "Delirium Reward Type: 0". Both correctly filtered out.
- **`AfflictionConstants` mixes internals in with the real numbers**, like `RitualConstants`: 10 of 18
  are spawn geometry or the fog SHADER's permyriad opacity. Player-facing: SimulacrumWaves **7**,
  DepthToUnlockSimulacrum **100**, FogBankInitialDepth **10**, BaseFogBankMaxDepth **100**,
  DeliriumFogMinTier **6**, Deliriousness per rare **1** / per unique **3** / on map complete **10**.
- ⚠️ **`BaseFogBankMaxDepth` is 100 while guides say fog reaches 200%.** The leading "Base" is doing
  work. The page states the dat's number and says the guides' ceiling is consistent with something
  raising it — it does NOT pick one. Don't "fix" either number.
- **Areas**: The Withered Willow (`MapUberBoss_Delirium`, 79), Simulacrum of Delusion
  (`Delirium_Act1Town`, 80), Loathsome Mire (`Delirium_HungerBoss`, 80), plus Garukhan's Tomb and Sunken
  Pyramid. ⚠️ I nearly filtered the last two as campaign name collisions — **checked first, and both
  names are UNIQUE to Delirium.** The `Act1Town`/`Act2Reveal` ids are the league's internal naming, not
  campaign acts.
- **PoE1 leftovers excluded, each with its tell**: the whole 61-item `Incubators` class (Maddening
  Incubator arrives with Vaal Siphoner and Cartographer's — PoE2 has no incubators); `Swift Affliction
  I/II/III` are SUPPORT GEMS caught by the `/Gem[s]/` exclusion; ClientStrings `DeliriumOrbMaximum` and
  `ErrorCannotUseDeliriumOrbsOnBlightedMaps` describe PoE1 Delirium Orbs and Blighted Maps;
  `TutorialPanelGlossaryContent108` is the same vintage and is deliberately NOT used as a definition.
- **`stripRichText` BEFORE `stripLinks` on ClientStrings** — `DeliriumCollectedPointsTitle` is
  `<size:+5>{…}` over a `<grey>{…}` body, and the atlas-points line first shipped reading
  `<grey>{Complete maps near…}`.
- Useful strings: `TangmazuArenaName` = **Paracosm**, `TangmazuName` = "The Raven",
  `DeliriumCollectedPointsTitle` = maps near the Willow + **6 points per pinnacle kill if you own the
  area**, `ItemFunctionAtlasSkillBookDelirium` = **two** points per Deranging Book (4 books).
- **`BlightCraftingUIInfo`: "3 Liquid Emotions in a specific order"** — the instil recipe is ORDERED,
  not a set. Load-bearing for [amulet-instilling-recipes](amulet-instilling-recipes.md) when that gets built.

**Four pages now**, not three: `/delirium` · `/delirium/progression` · `/delirium/simulacrum` ·
`/delirium/emotions`. The overview was 12 sections against a median of 3 across the other mechanics, so
the questline, bosses, atlas sub-tree and areas moved to Progression — see [mechanic-page-convention](mechanic-page-convention.md),
which this feature is what triggered.

## ⚠️ Three things I shipped WRONG, caught by the user on review

1. **"A Delirium Tablet applies to every map in a tower's range" — WRONG, that is the 0.4 mechanic.**
   Tablets now apply to ONE map and have limited uses. The base's own implicits say it: *"Adds a Mirror
   of Delirium to a Map"* + *"10 uses remaining"*, and `ItemDescriptionPrecursorTablet` is *"Can be used
   in a personal Map Device to add modifiers to a Map."* **Everything around it still says tower and all
   of it is legacy**: id `TowerAugment/DeliriumAugment`, classId `TowerAugmentation`, tags
   `tower_augment*`, mods `TowerDelirium*`, plus live-looking ClientStrings (`AtlasTowerTabletSlotLockedHover`,
   `EndgameMapUIAugmentTowerButtonText`). **Read the implicits, not the ids.** This generalises: the ids
   are the oldest thing in the dat and lag mechanics changes by whole versions.
2. **The four "Deranging Book of Knowledge" items are OUT of the game** (user). The dat gives no hint —
   base items, quest rewards and full ClientStrings all present. **It is a whole-class leftover: 55 atlas
   skill books across every mechanic, 4 each.** The corroboration is `DeliriumCollectedPointsTitle`, the
   popup the game actually shows on earning points: maps near the Willow + 6 per pinnacle kill, no books.
   Dropped from the dataset entirely (not flagged) so nobody re-adds them; the resolver comment is the record.
3. ⚠️ **My item filter copied /ritual's "match the id, minus `/Gem[s]/`" rule and silently lost three real
   items** — `Trickster's Shard` and `Tangmazu's Thurible` (Lineage Support Gems, Raven Trickster drops)
   to the gem exclusion, and `Raven-Touched Shard` (the Augment that makes a helmet instillable) because
   its id is `SoulCores/AugmentAnoint` and contains no Delirium word at all. **Fixed by unioning with
   `exchange.category === 'Delirium'`** — the game's own currency-exchange grouping, 30 rows, fully
   derived. `stashTab === 'Delirium'` (29) is a second such signal. **Prefer a game-side grouping over a
   name regex**, and never port another mechanic's exclusion list without re-checking it.

## Facts added on the second pass

- **`exchange.category` / `stashTab`** are derived mechanic-membership signals on base items. Use them.
- **300 splinters, and the 100% gate, are in the items' own `Directions`** — `"Combine 300 Splinters to
  create a Simulacrum."` and `"Right click this item then left click an Endgame World Area affected by at
  least 100% Delirousness to apply it."` (GGG's misspelling of Delirousness is in both). The Simulacrum
  ITEM still exists in 0.5.4e; one guide claims it was removed, which our snapshot contradicts.
- ⚠️ **It is the "Trail of Suffering", not the "Trial"** (`ObjectDisplayAfflictionatorTitle`) — the
  wave-start object. Guides say Trial because every other endgame chain here is one.
- `MapFailedSimulacrumName` = **"Fading Simulacrum"** — what an abandoned one becomes.
- The three choices have SHORT selection-UI strings too (`SimulacrumEscalationChoice{Bosses,Elites,Mods}Description`)
  — "Spawn an additional Boss" / "Spawns additional Monsters" / "Adds an Area Modifier". Note the id
  mapping is NOT what you'd guess: `Elites` = Pure Emotions, `Bosses` = Apex Predators, `Mods` = Escalating Threats.
- **Unique drops are partly DERIVABLE** from the already-shipped `unique-sources.json`: 4 uniques
  (Assailum, Collapsing Horizon, Melting Maelstrom, Perfidy) are sourced to **Kosis**. Every other unique
  guides attribute to a Simulacrum or the Raven Trickster exists as a unique but has **no recorded
  source**, so the page lists the 4 and says the rest aren't recorded rather than importing a guide list.
- **The Loathsome Mire is well-supported**: area `Delirium_HungerBoss` (level 80 — the id is the tell that
  it is PoE1's Infinite Hunger arena reused), ground debuff `infinite_hunger_side_arena_debuff` = *"You
  are taking Physical and Chaos damage over time"*, and the two Delirium amulet bases whose implicits
  state the trade (**Twisted** = -1 Prefix, **Distorted** = -1 Suffix). Player-reported and attributed,
  not stated: that the Mire's display case drops them pre-instilled with two notables, the 10-stack cap,
  and following the liquid's flow to navigate.

## Where the community guides were wrong (user supplied three, 2026-08-08)

Both guides were mostly right and their mechanics prose tracks the keywords almost verbatim. Six
corrections, all made from the dat:

1. **"Distilled Emotions" → they are LIQUID Emotions.** Ids say `DistilledEmotion`, every display name
   says "Liquid", the keyword term is "Liquid Emotions". "Distilled" is PoE1's word.
2. **Tang'Mazu IS the Raven Trickster**, one boss. `DeliriumTangmazu/TangmazuBoss` is named "The Raven
   Trickster" and `RavenTouched` says "warped by the Raven Trickster, Tangmazu". Spelling is
   **Tangmazu**, no apostrophe.
3. **"Wave 15" doesn't exist** — `SimulacrumWaves` is 7. PoE1's was twenty; that figure got carried over.
4. **"Three Distilled Paranoias add 36% more Rare monsters" crosses two lines.** One Liquid Paranoia is
   12% Delirious + 15% increased Rare Monsters, so three is **36% Delirious** and 45% rare.
5. **4s vs 5s out-of-fog timer**: the guides disagree and **the dat carries neither** — no constant, no
   ClientString. Left attributed rather than picked. (The atlas node "Come on! Face me!" does confirm a
   Delirium Mirror Timer exists and can be paused, which supports the guides' pause claim.)
6. Guide 1 places the Withered Willow both "south-west" and "east" of your start in two sections; the
   direction is dropped.

**Elder Madox is real, and the questline is already resolved**: `EndgameLeagueDelirium` ("Strange
Reflection") carries ~40 ordered steps in the game's own wording, ending "Enter the Paracosm / Defeat
the Raven Trickster". Repeated `(n/5)` counter steps collapse to the first. The row is
`stepsTruncated`, so the page says so. **Quoting the quest beats narrating the order** — the same trap
that shipped the Rite chain backwards in [ritual-feature](ritual-feature.md).

## ⚠️ The config-growth regression is now MORE armed

Six tables added to `dat-export/config.json` (`AfflictionConstants`, `AfflictionFixedMods`,
`AfflictionRandomModCategories`, `AfflictionSplitDemons`, `AfflictionEndgameWaveMods`,
`BlightCraftingItems`), plus a new resolver — and `catalog-reresolve`'s cache is keyed on resolver
sources, so both halves of the trap in [ritual-feature](ritual-feature.md) are re-triggered. The repo was already armed
from Ritual; this widens it. **`npm run backfill:chain -- --stale` before any `changelog` run.**

## Deliberately out of scope

- **The 1017-row amulet instil recipe set** — user's call 2026-08-08: ship Delirium first. It joins onto
  the passive tree and deserves its own reverse browser. [amulet-instilling-recipes](amulet-instilling-recipes.md).
- **Delirium TABLET modifiers** — `tincture` domain + `tower_augment_delirium`, already at
  `/modifiers/delirium-tablet`. Only the unique tablet **Clear Skies** ships (it changes the mechanic,
  not its numbers). Same call /ritual made.

`resolve:delirium` runs LAST in the resolve chain, not next to `resolve:ritual` — it reads `areas.json`
and `quests.json`, which are resolved late. (resolve-ritual has the same dependency and runs early; it
gets away with it only because those files already exist from a prior run.)

Related: [endgame-mechanic-survey](endgame-mechanic-survey.md), [ritual-feature](ritual-feature.md), [endgame-page-consistency](endgame-page-consistency.md),
[liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md), [pending-work](pending-work.md).

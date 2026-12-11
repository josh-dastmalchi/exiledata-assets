---
description: "/temple (Atziri's Temple, the Incursion2* tables) SHIPPED 2026-07-31 (ui cc1c9c4): 32 rooms w/ tier ladders + 32 detail pages, 7 medallions, 17 devices, 19 bosses, 9 glossary terms. FLAT route (not /endgame/temple). Key traps: Incursion* ClientStrings are PoE1 leftovers; ModValues override the mod positionally; ConvertedBy/ConvertedTo zip positionally; IsBossReward = Restricted Room."
type: project
updated: 2026-12-11
---

# Atziri's Temple feature

**SHIPPED 2026-07-31** — ext `90b1dea`, assets `d305f25`, ui `cc1c9c4`. (Built 2026-07-30; pushed the
next day with the endgame migration.) 3 repos touched (extraction, assets, ui). Build was green at **6179 prerendered
routes** (+37: 5 section pages + 32 room details); lint/typecheck/format clean in both repos.

## ⚠️⚠️ NAMING — the whole reason this needed care

The dat prefix is `Incursion2*`, but **PoE2 calls the mechanic "Atziri's Temple"** —
`WorldAreas.IncursionTemple.Name` literally says so, and `ClientStrings2.GamepadShowIncursionTempleTitle`
agrees. The user flagged this up front. Never surface "Incursion" to a reader.

**AND THE COROLLARY, which is the real trap:** the ~60 `Incursion*` rows in `ClientStrings` are almost all
**PoE1 LEFTOVERS** — "Temple of Atzoatl", Alva Valai, "Once you have reached Act 7", Stones of Passage,
Vaal Architects (plural), the 40-challenge league blurb. Shipping any of them would put confidently-wrong
PoE1 lore on the page. Only THREE text sources are safe, each verified PoE2-live by naming PoE2 things
(Energised Crystals, the Vaal Ruins, Xipocado): the `Incursion2*` tables, `KeywordPopups`, and exactly one
ClientStrings row, `IncursionInfoPopup`. **Prove any new text source is PoE2 before using it.**

## ⚠️ `IncursionUniqueUpgradeComponents` is a PoE1 leftover — DELIBERATELY NOT SHIPPED

11 rows, `fileFound: true`, and it looks like a gift (11 Vaal uniques each upgraded by a "Vial of …", a
ready-made ladder). Three tells, all checked: (1) the table name has **no `2` suffix** unlike every live
table here; (2) all 11 uniques (Apep's Slumber, Story of the Vaal, Tempered Flesh/Spirit/Mind, Coward's
Chains…) are **absent from PoE2's 771-unique catalog**; (3) the vials are `CurrencyIncursionVial*`, again
no `2`. **It was caught ONLY because the copy-catalog join reported 0 of 11 uniques linked.** Lesson:
treat a 0% join rate on a leftover-suspect table as evidence, not as a missing-page gap. PoE2's
replacement IS shipped, as a bench — the Morphology Mechanism takes a Vaal Cultivation Orb and "Replaces
up to 2 modifiers on a Corrupted Vaal Unique" (this is the Vaal Cultivation thread in
[unique-pools-and-cultivation](unique-pools-and-cultivation.md)).

## 2026-08-06 — checked against the poe2wiki Temple + Atziri pages (user-supplied, ⚠️ 0.4-ERA)

⚠️ **The user flagged both pages as 0.4 documents, so they may lag 0.5.** Treat them as corroboration and
as a source of RULES the dat never carried, never as an authority over our extract. Every disagreement
found so far resolved in our favour on exactly that basis.


The wiki corroborates the shipped page nearly everywhere, including two things this memory calls
INFERRED: `presentDay` (it states outright that the present Architect's Chamber has no Xipocado and
offers only Kishara's / Ancient Reliquary / Jiquani's Vault) and `IsBossReward` = Restricted Room. Three
things came out of the comparison:

- ✅ **THE MEDALLION APPARENT-CONFLICT IS RESOLVED: the wiki is 0.4, our dat is 0.5.** The wiki lists
  **Xopec's** as live ("increase Maximum Crystal Capacity by 6, up to 60"), states a 60-crystal cap, and
  gives the Architect's Chamber a "high chance for Xopec's and Azcapa's" - all of which we drop on the
  `_DEPRECATED` id suffix. **We are right and the wiki is describing the previous patch**, which also
  explains the otherwise-odd 0.4 detail that two whole medallions were an Architect reward. Corroborating:
  neither name appears anywhere in `temple.json` and our Energised Crystal glossary states no cap. The
  `_DEPRECATED` filter stands. **This is the general rule for these two wiki pages: on any disagreement,
  our dat wins, because the pages are 0.4.**
- **Atziri's drop pools are buildable and we ship none of them.** All 9 uniques the wiki names
  (Atziri's Step / Splendour / Rule / Contempt / Communion / Impatience, Drillneck, Flesh Crucible,
  Zerphi's Infamy) ARE in our `unique-items.json`, so the cross-link is a join away. ⚠️ The wiki's
  PERCENTAGES are a community sample (n=100, v0.4.0) and must not be baked in as dat, per
  [game-data-first](game-data-first.md). The Royal Trove list is a clean roster of the temple's exclusive currency and
  matches our devices page.
- ⚠️ **"Atziri's Medallion" is NOT a Temple Console medallion.** It is her drop, consumed at the Chamber
  checkpoint to open Atziri's Vault and six Royal Troves. Our /temple/medallions page is the 7 console
  medallions; a reader meeting both will conflate them unless the boss page says which is which.

**The wiki's real advantage over us is the RULES layer**, which is exactly what this memory already says
the `Incursion2*` tables lack: Generator power range 3/4/5 by tier, +2 tiers from two Generators,
diminishing returns from the 4th copy of a room type (`0.9^(n-3)`), destabilisation shares (~10% normal,
~30% after Xipocado), Spymaster assassination, the anti-"snake" rule that turns deleted-but-connected
rooms into Paths, and party crystal rolls. All community-derived; none of it is dat. Also note the wiki's
area-level rule (it factors the levels of the areas the crystals came from, +1 when connected to Atziri or
the Architect) is a DIFFERENT claim from our `Incursion2TempleLevelPerCharacterLevel` cap. Both may hold;
we should not present the character-level curve as the whole story without checking.

## Data facts that took work — do not re-derive

- **⚠️ `Incursion2RoomPerLevel.ModValues` OVERRIDES the mod's own Stat1..8Value, POSITIONALLY** over the
  mod's populated stats. Garrison's mod has 2 stats; tier 1 ships `[8, 0]`, tier 2 `[12, 10]`. Reading
  `Stat*Value` instead prints identical numbers on all four tiers. Map position→stat BEFORE filtering
  zeros or the alignment is destroyed. Zero-valued stats are dropped as no-ops.
- **⚠️ `ConvertedBy[i]` PAIRS POSITIONALLY WITH `ConvertedTo[i]`** — not two independent lists. Confirmed
  word-for-word by the `IncursionRoomUpgrades` glossary entry. Zipping them wrong swaps both outcomes.
  Garrison + Synthflesh Lab → Transcendent Barracks; Garrison + Spymaster → Legion Barracks.
- **⚠️ `IsBossReward` = RESTRICTED ROOM** (placed at Xipocado's Console after the Architect dies), 13 of
  them. Confirmed because the Royal Access Chamber — the gate to Atziri — carries the flag and
  `IncursionInfoPopup` calls it a Restricted Room. The resolver **THROWS** if that stops being true.
- **Tiers run 1–4**, though the glossary says the DEFAULT max is 3 — consistent with Quipolatl's Medallion
  adding +1. **Legion Barracks and Transcendent Barracks have NO tier 1** (they only exist as conversions
  of an already-upgraded Garrison), so `level` is a tier number, never an array index.
- **⚠️ SIX rooms summon a miniboss, not two.** The user named Royal Colossus + Unchained Beast; the data
  generalises it — a tier's mod carrying `map_monster_additional_incursion_<Boss>_packs` at a NON-ZERO
  value adds that pack. Generator→Royal Colossus, Spymaster→Unchained Beast, Corruption
  Chamber→Corrupted Abomination, Sacrificial Chamber→High Priest, Thaumaturge→Quadrilla Sergeant, Golem
  Works→Royal Sentinel — all only from **tier 3**. The zero-drop above is what makes this exact (tiers 1–2
  carry the same stat at 0). The game's own rendered text agrees: "Area contains an additional Royal Colossus".
- **⚠️ Bosses are NOT in `WorldAreas.Bosses_MonsterVarietiesKeys`** — all four temple areas have an EMPTY
  roster (all four checked). Derived from the `Metadata/Monsters/LeagueIncursionNew/` prefix with
  **`BossHealthBar` as the boss test**, which is strict on purpose: those folders also hold the rooms'
  ordinary population AND named RARES that are not bosses (Coztic, the Forgehand / Temoc, Drill Overseer
  both have real names and no bar). Room bosses ship as Tier1/2/3 rows where only Tier3 has the bar, so
  the flag picks the real fight out of its own scaling variants for free. Exclude `*Clone` / `*STANDALONE`
  / `*Minion`. **19 bosses, all 19 bestiary-linked.**
- **⚠️ Atziri is ONE boss in TWO PHASES** (user-confirmed; ids say PhaseOne/PhaseTwo): Atziri, the Red
  Queen → Atziri, the Fell Serpent. Only she has phases — group non-final bosses by NAME or Micata (a
  Tier3 AND a TierMAP row, both with a bar) renders as a bogus two-phase fight.
- **The metadata's first path segment names the ROOM.** Most segments already ARE the room id
  case-insensitively; four aliases differ and each is corroborated by the BOSS'S OWN NAME, not assumed:
  `Doctor`→FleshSurgeon ("Pakteni, **Flesh Surgeon**"), `ViperLegionnaires`→ViperSpymaster ("Xalapa,
  **Spy Master**"), `CommanderNew`/`CommanderOld`→Commander. **⚠️ CommanderNew vs CommanderOld is PAST vs
  PRESENT**, not a revision — Xolotl, Royal Commander is alive in 400 BIC, Xolotl, the Forgotten is his
  corpse in the ruin. Flesh Surgeon and Commander therefore each have TWO bosses.
- **`presentDay` is INFERRED, not stated.** Two temples exist as separate WorldAreas rows —
  `IncursionTemple` "Atziri's Temple" (400 BIC) and `IncursionTemplePresent` "Lost Temple" (the ruin) —
  and the Vaal Beacon glossary describes travelling back in time between them, so `IsPresentDay` reads as
  "also stands in the ruin". Independently corroborated by the past/present Xolotl pair. **Don't harden it.**
- **⚠️ `Incursion2Crafting` is NOT "the temple's benches"** — 6 of 23 rows are the CAMPAIGN benches
  (Exalted/Regal/Alchemy Workbench + "Pristine" past-day twins) and the dat marks them:
  `CanTakeCurrency` is false for exactly those. 2 bases are `[DNT] not visible to players` (bench real,
  currency isn't). Room→bench is a deliberate **exact-substring TEXT join** on the bench name (no dat
  column exists); "Masterwork Forge" legitimately matches 4 rows, one Vaal infuser per item category.
- **2 medallions are RETIRED and only the ID says so**: `IncreaseMaxTokens_DEPRECATED` (Xopec's) and
  `IncreaseMaxMedallions_DEPRECATED` (Azcapa's). Names, art, flavour AND live KeywordPopups rows all still
  present — nothing but the id suffix stops them shipping as current. 7 live of 9 named.
- **The `Incursion2*` tables hold ENTITIES, not RULES.** Every rule (what a Beacon is, how Power flows,
  which adjacency upgrades what, what Destabilisation destroys) lives only in `KeywordPopups` — 9 terms
  rendered as prose, and all 18 were ALREADY in keyword-popups.json so the `[id|label]` markup tooltips
  for free. `UpgradedBy` counts are NOT a per-tier rule (not uniform: Commander lists Garrison 3x, Alchemy
  Lab lists Thaumaturge 2x, Garrison lists two rooms once each) — never rendered as one.
- Beacons in 144 areas: 57 campaign across acts 1–4 and 6 (**act 5 has none**) + 87 endgame maps. Temple
  area level tracks character level, capping at 81 from level 90.
- Closes an orphan: **Lost Temple + Vaal Ruins** fail resolve-areas' act-placement check
  (`levelUnverified`, `kind: 'other'`) so no act page lists them — this is their only inbound link. See
  [campaign-quests-feature](campaign-quests-feature.md).

## ⚠️ THE TWO ART FIELDS ARE SWAPPED FROM WHAT THE COLUMN NAMES SUGGEST

Both are called `Icon_DDSFile`, and I had them backwards — the user caught it ("the icons for the rooms
seem wrong. some are missing, and the ones in use look like they are supposed to have a background"):

| dat field | actual art | size | coverage |
|---|---|---|---|
| `Incursion2Rooms.Icon_DDSFile` | `RoomIcons/RoomHover<Room>` — a wide **banner illustration** | 380x140 | 19 rooms |
| `Incursion2RoomPerLevel.Icon_DDSFile` | `RoomIcons/Icon<Room>` — the real **board glyph** | 60x60 | 75 of 77 tiers |

Using the room-level field as "the icon" left the 15 vault/biome rooms blank AND squashed the other 19
into a 40px box. So `icon` comes from the TIERS and `banner` from the room row. **Tier icons are identical
across a room's tiers** (verified: 0 of 15 multi-tier rooms vary), so the glyph is hoisted to the room and
the per-tier `icon` dropped. The banner is now a hero image on the room detail page.

⚠️ **The 60x60 glyphs are near-black** (rgb mean ~20-48) with partial alpha — drawn for lit temple stone,
so they need a background plate (`mech-icon-plate`) or they read as smudges. See
[endgame-page-consistency](endgame-page-consistency.md).

## ⚠️ FLAVOUR NEWLINES ARE TYPOGRAPHIC — the opposite of every other text field here

`Incursion2Medallions.FlavourText` is hard-wrapped to the in-game tooltip width, so its `\n`s are line
breaks for a box we don't have; honouring them broke sentences mid-clause. Joined into ONE run and left to
wrap, rendered in Fontin (`font-mod-regular`, the same face `item-frame` uses). **Room descriptions keep
their `lines[]`** — there the newlines separate independent statements. Do not "fix" both the same way.

## Structure (user-directed)

**FLAT route `/temple`, NOT `/endgame/temple`** — see [flat-feature-routes](flat-feature-routes.md). Split into overview /
rooms / rooms/:slug / medallions / devices / bosses, on the user's call, after the single page hit
**400 KB prerendered**. Tiered slices: `temple/index.json` (9 KB, lean room rows + tier NAME ladder) +
`temple/room/<slug>.json` x32 + `medallions.json` + `devices.json`. Page weights now 62–124 KB.

`TempleShell` + `TempleSidebar` + the `mech-card` / `mech-grid` / `mech-icon-plate` utilities exist so the
five pages can't drift — see [endgame-page-consistency](endgame-page-consistency.md).
Update 2026-12-11: those names are gone. The shell and rail are the site-wide `SectionShell` /
`SectionRail` in `src/app/ui/` (ui `d4a4475`) with `TEMPLE_NAV` in `ui/section-nav.ts`; the utilities
are now `panel` / `card-grid` / `icon-plate` (see [ui-shared-primitives](ui-shared-primitives.md)). ⚠️ The rail is the TEMPLE's sections, not the
endgame mechanic list; there is no tab strip and no in-page section index (both were built, both were
wrong, both removed on user correction).

**Trimmed on user review:** the overview's "Where" panel (areas / beacon counts / level cap) and its
9-term glossary section are GONE — the glossary was redundant now that every term in the prose has a
working hover tooltip. ⚠️ Removing "Where" re-orphaned **Lost Temple** and **Vaal Ruins**: those were their
only inbound links, since no act page lists them. Flagged to the user, not yet re-homed. The device
item-class chips are gone too (the descriptions already say "[Equipment] or [Jewel]").

- **⚠️ `provideRouter` has NO `withComponentInputBinding()`.** A route-param `input()` silently stays at
  its default — that prerendered all 32 room pages as EMPTY shells with no TransferState. Use the
  `ActivatedRoute.paramMap` + `takeUntilDestroyed()` subscription every other detail page here uses.
- **⚠️ A slashless `redirectTo` resolves RELATIVE to the matched route's parent.**
  `{ path: 'endgame/temple', redirectTo: 'temple' }` became `/endgame/temple` → an infinite meta-refresh
  loop. Needs `redirectTo: '/temple'`.

## Files

extraction: `resolve-temple.ts` → `data/temple.json` + `.schema.json`, `extract-temple-art.ts`
(`npm run extract:temple-art` → **75 icons, 0 missing** into `exiledata-assets/2dart/uiimages/ingame/incursion2`),
`resolve:temple` wired into the `resolve` chain + `sync-ui-data.ts`; config.json +7 `Incursion2*` tables.
ui: `features/endgame/temple/temple.{models,service}.ts` (subfolder since 2026-09-05), `temple-shell.ts`, `temple-nav.ts` (both
since replaced by `ui/section-shell.ts` + `TEMPLE_NAV` in `ui/section-nav.ts`), and the five
page pairs; copy-catalog temple block; 6 routes + a prerender rule + rail/nav entries.

Related: [endgame-mechanic-survey](endgame-mechanic-survey.md), [flat-feature-routes](flat-feature-routes.md), [endgame-page-consistency](endgame-page-consistency.md),
[keyword-popups-glossary](keyword-popups-glossary.md), [campaign-quests-feature](campaign-quests-feature.md), [unique-pools-and-cultivation](unique-pools-and-cultivation.md),
[dont-declare-data-absent](dont-declare-data-absent.md), [dataset-backed-page-recipe](dataset-backed-page-recipe.md).

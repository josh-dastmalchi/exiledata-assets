---
description: "The two ascendancy trials, SHIPPED 2026-07-30 (ext 521c644, assets 2e74526, ui ceef244), then split into multi-page /sekhemas + /chaos sections, SHIPPED 2026-07-31 (ui cc1c9c4). 90 boons/afflictions/pledges w/ pre-rendered text, 4 floors, 149 icons. Sanctum chains are COUNTDOWNS (collapse); Ultimatum PreviousTier is a real TIER (keep). Pledges are neither Boon nor Curse. ⚠️ 0.5.5 reworked Chaos: 51 → 122 modifiers, and MapStats/MapStatValues turned out to hold the per-modifier ITEM-RARITY PAYOUT (now on /chaos/modifiers) — so 'the mechanic has no reward data' is only half true."
type: project
updated: 2026-12-11
---

# Trials: Sekhemas + Chaos

**SHIPPED + PUSHED 2026-07-30** — extraction `521c644`, assets `2e74526`, ui `ceef244` (ui push = live
deploy). Build green at **6141 routes** (6139 + 2); lint/typecheck/format clean; both pages prerender with
content, icons and TransferState (`data:/data/sanctum.json`, `data:/data/ultimatum.json`) inlined. The
user asked for two SEPARATE pages.

Surveyed first from `exiledata-extraction/data/table-catalog.json` (1275 tables, with `columns` +
`rowCount` + exact `samples`) — **scoping a feature needs no extraction at all.** Reuse that.
⚠️ But the samples are only the first 3 rows: they made `SanctumRoomTypes.Description` look empty when
16 of 26 rows carry real text. **Sample-based "field is empty" conclusions need the full table.**

## What shipped

- **extraction**: `resolve-sanctum.ts` → `data/sanctum.json` (86 KB), `resolve-ultimatum.ts` →
  `data/ultimatum.json` (44 KB), both + `.schema.json`, wired as `npm run resolve:sanctum` /
  `resolve:ultimatum`, appended to the `resolve` chain, added to `sync-ui-data.ts`.
  `extract-trial-art.ts` (`npm run extract:trial-art`) → **149 icons, 357 KB** into
  `exiledata-assets/2dart/uiimages/ingame/{sanctum,ultimatum}` — 0 missing.
  `config.json` gained **18 tables**: 11 `Sanctum*`, 7 `Ultimatum*`, + **`ClientStrings`** (9619 rows —
  it was NOT previously extracted, and the floor titles/summaries and shrine text need it).
- **ui**: `features/endgame/trials/{trials.models.ts, trials.service.ts}` (the `trials/` subfolder holds sekhemas + chaos since 2026-09-05) + a copy-catalog block.

⚠️ **The UI half was restructured and shipped 2026-07-31** (ui `cc1c9c4`) — see
[endgame-page-consistency](endgame-page-consistency.md). The two
single pages became two multi-page sections on flat routes: `/sekhemas` + `/sekhemas/{effects,rooms,
merchant}` and `/chaos` + `/chaos/modifiers`, on `MechanicShell`/`MechanicSidebar` (renamed `SectionShell`/`SectionRail`
in `src/app/ui/`, ui `d4a4475`, 2026-08-03). `sekhemas-page.*` and
`chaos-page.*` are GONE, as is `endgame-sidebar.ts`. `sanctum.json` and `ultimatum.json` are no longer
shipped whole — copy-catalog emits `sekhemas/{index,effects,rooms,merchant}.json` and
`chaos/{index,modifiers}.json`, and explicitly `rm`s the two retired monoliths (public/data is not wiped
between runs). The extraction side is unchanged: data-src still holds `sanctum.json` / `ultimatum.json`.

## ⚠️ Data facts that took work — do not re-derive

- **`SanctumPersistentEffects.BoonDesc`/`CurseDesc` are FINISHED SENTENCES**, not stat templates
  ("Monsters deal 30% more Damage"). No stat-render pipeline needed — just `parseSegments` for the
  `[SacredWater|Sacred Water]` markup, same as the Expedition rune lines.
- **⚠️ PLEDGES ARE NEITHER `Boon` NOR `Curse`** — both category bools are false, because a Pledge is a
  TRADE that fills BOTH desc fields ("50% less Honour lost in Boss Rooms" / "100% more Honour lost in
  non-Boss Rooms"). Keying "is this good" off `Boon` alone silently drops the downside. Hence a
  three-way `kind: boon|affliction|pledge`, not an `isBoon` flag. 4 pledges.
- **⚠️ Sanctum `NextEffect`/`FirstEffect` are NOT TIERS — they are COUNTDOWN/CHARGE ladders of ONE
  effect.** Death Toll is 8 rows (rooms 8→1), Assassin's Blade 10 charges, Ghastly Scythe 3. Listing
  every link prints one name ten times, so only the HEAD (`FirstEffect == null`) is emitted — its own
  text already states the full value — with the ladder size as `states`. **117 rows → 91 entries.**
  One non-countdown rides the same column: `PenaltyDefiedDeathWithLessHonour` → `BoonDefyDeathWithLessLife`
  is the lingering penalty *after* Orbala's Leathers revives you; collapsing it is still right.
- **⚠️ THE OPPOSITE IS TRUE FOR ULTIMATUM.** `UltimatumModifiers.PreviousTier` IS a real tier ladder —
  "Stormcaller Runes" / "II" / "III" are three distinct offerable modifiers with escalating text
  ("Runes will appear" → "Large runes" → "Many large runes"). **Keep every row**; each carries
  `family` (the tier-1 root id) so the page groups the ladder. 51 rows, 32 families, 17 multi-tier.
- **⚠️ 10 descriptions are MULTI-LINE and the newlines are load-bearing** (5 Sanctum effects, 5 Chaos
  modifiers): Tattered Blindfold is "90% reduced Light Radius" AND "Minimap is hidden"; every Stalking
  Shade tier appends "Fail the Trials on reaching 7 Ruin"; Ghastly Scythe appends "(removed after 3
  rooms)". **HTML collapses `\n` to a space**, so the first build rendered them as run-on sentences (user
  caught it). Fixed in the RESOLVERS by pre-splitting to `lines[]` (`{text, lines: [{segments}]}` —
  `text` keeps the newlines for filtering only, never render it), matching the Expedition rune-effect
  shape. **Do NOT reach for `whitespace-pre-line` instead**: with `pre-line`, the TEMPLATE's own
  indentation newlines around `<app-keyword-line>` become visible breaks, so it would need the markup
  collapsed onto one line and prettier would fight it back.
- **13 Sanctum descriptions are TEMPLATES with `{0}`/`{1}`**, filled POSITIONALLY from `StatValues`
  (which is also `Stats`' order). Ship them unfilled and a literal `{0}` lands on the page. **Kept
  data-faithful:** the game renders some as percentages but the dat string has no `%`
  (`AfflictionLose%LifeAndEnergyShieldOnRoomCompletion`, value 30 → "Take 30 Physical Damage") — we do
  not invent the sign. The **shrine** text keeps its `{0}` because the dat carries no value for it.
- **Floors (4), and the level gates are the progression**: Test of Strength 1 (Rattlecage, the
  Earthbreaker), Will 45 (Terracotta Sentinels), Cunning 60 (Ashar, the Sand Mother), Time 75 (Zarokh,
  the Temporal). `Itemised` → the entry **Test of <x> Barya**; `Area` → `Sanctum_1..4`, which areas.json
  aliases onto the ONE canonical "Trial of the Sekhemas" area page (so all four floors link there).
- **⚠️ `SanctumFloors.Description` is a COLLECTIVE LABEL, not the boss roster.** Test of Will reads
  "Contains the Terracotta Sentinels" while the fight is a NAMED PAIR — **Rafiq of the Frozen Spring +
  Hadi of the Flaming River** (the user named them; confirmed under
  `Metadata/Monsters/MarakethSanctumTrial/Boss/Sentinel{Mace,Unarmed}Boss`). The real roster is the
  floor's WorldAreas row **`Bosses_MonsterVarietiesKeys`** — 5 bosses over 4 floors, all 5 in our
  bestiary and linked. `Description` is kept as `flavour` only. Also present but in NO floor's roster: a
  second pair, **Sigbert of the Sullied Oath + Godwin of the Shattered Creed** (`*Gothic` ids) — noted,
  not claimed. Lesson: a boss "name" column can be a category, and a floor can have more than one boss.
- **Room types split in two, and the dat says which is which**: a type with a `Description` says what the
  room GIVES you ("Awards a Bronze Cache", "Contains Merchant") — 15; one WITHOUT is a fight — 6
  (Explore, TimerArena, PortalArena, Lair, Gauntlet, Boss). The resolver **asserts** the derived
  encounter set against that list so a new fight type fails loudly instead of being filed as an award.
- **⚠️ `SanctumRooms` (204 rows) are LAYOUT VARIANTS, not room instances or positions.** All four floors
  carry the same 21 types; the rows differ only by ARM/terrain file. **`layouts` = rows per floor, and it
  answers "is Explore just the first room?" — NO:** every floor has SEVEN Explore rooms, exactly as many
  as TimerArena / PortalArena / Lair / Gauntlet. Boss and all 15 award rooms have 1.
  4 floors x (5 x 7 + 16 x 1) = 204. **Nothing in these tables encodes room ORDER at all.**
  5 types are unused (Maze, Miniboss, Vault, Puzzle, Final).
- **Chaos run length**: 4 rounds from area level 1, 7 from 60, 10 from 75 (`UltimatumTrialLength`) — the
  only difficulty curve in those tables, and it lines up with the Sekhemas floor gates.
- **7 Sanctum rows dropped**: 6 `[UNUSED]` afflictions with real text but no shipped name (Volatile
  Anomalies, exploding chests, a 5-Boon cap) + the nameless `HiddenFlagIsQuestSanctum`.
  `isPlaceholderName` already covers `[UNUSED]`. All 7 named in the resolver report.
- **One name collision**: "Death Toll" is TWO different Major Afflictions
  (`AfflictionNoSacredWaterFromMonsters` and the 8-room countdown). Slugs are bare where unique,
  suffixed where not — same policy as quests.

## ⚠️ 2026-07-30 FOLLOW-UP FIX (unpushed at the time): 91 → 90 effects

"Wooden Effigy" (`BoonMonsterReducedSanctumDamage`) shipped with its entire boon text being the literal
placeholder `[UNUSED]`, which `parseSegments` turned into a keyword LINK — a dotted "UNUSED" no tooltip
could ever explain. `isPlaceholderName` checks the NAME only; **a row can have a real name and junk text.**
Now dropped in resolve-sanctum (8 dropped, not 7). ⚠️ Do NOT reuse `isPlaceholderName` for the text check —
it also rejects anything containing `{`, so the first attempt silently killed five LIVE `{0}`-template
effects (Death Toll, Earned Honour, Spiked Exit, Adrenaline Vial, Fountain of Youth); caught it on the drop
count. Match only "text that is nothing but a `[UNUSED]`/`[DNT]` marker". See [keyword-popups-glossary](keyword-popups-glossary.md)
for the related keyword-tips coverage fix that surfaced this.

## Deliberately NOT claimed

- **⚠️ `UltimatumEncounters` + `UltimatumItemisedRewards` are ABSENT from the bundle** (PoE1 leftovers,
  `fileFound: false`). So there is **no encounter roster and no ITEMISED reward table** for Trial of
  Chaos. The `UltimatumWagerTypes` (now 21) are what you **STAKE**, not what you win — the page says
  "Wagers / What you can stake on a run" for exactly that reason. Don't relabel them rewards.
  ⚠️ **PARTLY SUPERSEDED 2026-09-05 — there IS reward data, in a column we weren't reading.** See the
  0.5.5 section at the end: `UltimatumModifiers.MapStats/MapStatValues` carry the per-modifier item-
  rarity payout. Still true that no table lists the ITEMS you win; false that the mechanic's reward side
  is entirely absent.
- **⚠️ `SanctumBalancePerLevel` (100 rows) names only 1 of 4 columns** in the community schema, so the
  per-level Honour/Resolve numbers are unreadable. NOT shipped. A `schema:pull` might name them
  ([dat-schema-drift](dat-schema-drift.md)). The two life-scaling curves ARE fully named and are in sanctum.json.
- **14 of 22 `SanctumSelectionDisplayOverride` rows dropped**: the "devil's deal" trades have EMPTY
  `Reward`/`Downside` strings — the meaning exists only in the id
  (`GainSpecMajorBoonGainThreeRandomAfflictions`), and de-camel-casing that into prose would be writing
  GGG's copy for them. What survives is the 7-relic shop + the Honour top-up.
- **The 4 Baryas have NO detail route** (`0 entry items linked`) — they aren't in a wired item class,
  same gap as the 107 unlinked quest rewards. Names render, links don't.
- **`ExpeditionSubArea_BlackKnightBoss`** (Tomb of the Fallen Knight, lvl 80) is a 5th Expedition boss
  arena that `ExpeditionAreas` omits — noted while doing this work, see [expedition-runeforging-data](expedition-runeforging-data.md).

## Related context

- Act 0 of `Quest` holds **eight identically-named "The Trial of the Sekhemas" mechanic-objective rows**
  (one per objective type: timer, portal, explore, kill, rare lair, puzzle, boss, floor boss) plus
  Trialmaster's Challenge, deliberately excluded from quests.json. **That is where a per-room objective
  list would come from** if either page ever wants one. See [campaign-quests-feature](campaign-quests-feature.md).
- Icon art path trap held again: the dat's `Art/2DArt/UIImages/…` lives at
  `art/textures/interface/2d/2dart/uiimages/…` — `extract-trial-art.ts` tries both, longest first.

## ⭐ 2026-09-05 (0.5.5) — the Trial of Chaos rework, and the reward half we had been dropping

**0.5.5 rebuilt `UltimatumModifiers`: 51 → 122 rows, 32 → 43 families, 17 → 30 multi-tier ladders,
tiers T1..T5.** New rows include a "Wager of ..." set (Mystery, Danger, Upgrades, the Future, the
Present, Rarity, Rerolling, Chaos) — note these are MODIFIER rows, distinct from `UltimatumWagerTypes`.

⭐ **`MapStats`/`MapStatValues` are the modifier's PAYOUT, and 0.5.5 populated them** (118 of 122 rows;
they had been all-but-empty before, one row in 0.5.4f). 13 distinct stat ids, the dominant one being
`map_item_drop_rarity_+%_final_from_map` — **the item-rarity bonus for accepting that modifier, which
the description text never states.** It scales with tier: T1 4–15%, T2 9–22%, T3 15–22%, T4 22%,
T5 22–30%. That is the entire risk/reward of the mechanic and we had none of it.

⚠️ **It nearly stayed lost: the columns were DROPPED from `config.json` at the 0.5.5 extraction** because
their new non-emptiness was read as a misaligned offset. They had not moved. Full account, the structural
proof technique, and the general rule ("empty last patch, non-empty now" is a game change) in
[dat-schema-drift](dat-schema-drift.md).

Rendering: `resolve-ultimatum.ts` runs them through `stat-render`'s `renderModSegments` against
`stat-translations.json`. **Only 3 of the 13 ids have a template**; the other 10 are internal
`map_ultimatum_*` flags on the Wager rows, whose own `Description` already says the same thing in prose.
So the resolver keeps id+value always and adds `lines` only where the GAME has wording, and copy-catalog
ships only the rendered ones as `rewardLines` — never a raw stat id at a reader. Zero-valued stats are
dropped (they render as "Rare Monsters have 0 additional Modifiers"), same rule as resolve-temple.
`/chaos/modifiers` shows them as an emerald line, the same upside treatment as a Sekhemas pledge boon.
The resolver now REPORTS the count each run, because these columns have already been silently lost once.

Related: [expedition-runeforging-data](expedition-runeforging-data.md), [campaign-quests-feature](campaign-quests-feature.md), [dat-schema-drift](dat-schema-drift.md),
[dont-declare-data-absent](dont-declare-data-absent.md), [dataset-backed-page-recipe](dataset-backed-page-recipe.md), [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md).

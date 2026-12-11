---
description: "/ritual + /ritual/rites (Rite of the Nameless). SHIPPED AND PUSHED 2026-08-06 (ui c714852, ext beb230b). The Rite system lives in Mods, not a Ritual table. Adding its tables to config.json armed a changelog regression, RESOLVED 2026-08-12 by the chain re-backfill (the config-growth section has the lesson)."
type: project
updated: 2026-12-11
---

# Ritual feature

Two pages, built to the [dataset-backed-page-recipe](dataset-backed-page-recipe.md) with `/breach` as the template: `/ritual`
(altars, revive economy, bosses) and `/ritual/rites` — titled **"Rite of the Nameless"**. Data:
`resolve-ritual.ts` → `data/ritual.json` → `sync:ui` → copy-catalog splits into `ritual/index.json`
(3.8 KB) + `ritual/rites.json`.

## ⚠️ IT IS "RITE OF THE NAMELESS", NOT "RITUAL OF THE NAMELESS"

The keyword id is `RitualRiteOfTheNameless` — its leading "Ritual" makes the wrong name easy to reach
for, and nothing in the data is called "Ritual of the Nameless". **"Nameless" is ALSO the display-name
prefix of the Ritual demon faction** (Nameless Horror / Vermin / Hulk …, `LeagueRitual/DemonFaction/*`)
— related in lore, a different thing in the data. Unrelated false friends: the **Nameless Seer** (the
unique-item vendor) and "The Nameless Play" (a PoE1 Heist contract).

**The whole Rite system IS this one mechanic** — that is why the page is named for it. The
`ForetoldProliferation` keyword settles it: a proliferation applies *"to other Maps in the Rite of the
Nameless"*, so the 61 bounties and 6 effects are a Rite's **map-option modifiers**, not general Ritual
content. ⚠️ The page first shipped saying "across your maps generally", which was looser than the data.

**The chain, in progression order** (each step's wording is the item's own `CurrencyItems.Directions`):
1. **An Audience with the King** - from offering leftover Tribute; "Required to reveal the Crux of
   Nothingness on the Atlas".
2. **Head of the King** - dropped by The King in the Mists in the Crux (level 80); "Bring this proof of
   your victory to Aoife in Caer Tarth". Placing it on the Effigy STARTS a Rite (you then pick the maps).
3. **Call of the Shadows** - one per Rite map; "Attach five of this item to the effigy in Caer Tarth".
   Five COMPLETE the Effigy and open the way to **The Bodach**, the true pinnacle boss.

⚠️ **This shipped BACKWARDS first** (effigy piece → Audience → Head). The ids suggest no order and I
guessed; a community guide the user supplied showed the real one, and the three Directions strings read
in sequence confirm it. **Order the steps from the text, not from the id names.**
Gate string: "Start the Rite of the Nameless to access".
Five atlas notables require having started one — two of them describe the bounty roster itself
("can rarely offer specific valuable Unique Items", "Map options have a 20% chance to have an
additional Modifier").
⚠️ **Petition Splinter's Directions read "This item is no longer usable."** — a dead item; don't feature it.

**⭐ THE FINDING THAT MADE IT WORTH BUILDING: the reward system is not in any `Ritual*` table.** It is
73 rows of `Mods` with ids starting `RitualRite` — 60 "Foretold Bounty: X" rewards plus 6 altar-economy
effects that each exist twice (area-scoped, and a "Foretold Proliferation" twin across your maps).
`RitualRuneTypes` (10 altar types with descriptions) and `RitualConstants` (the revive economy) are
real too, but the mods are the feature. See the correction section in [endgame-mechanic-survey](endgame-mechanic-survey.md).

**Findings worth not re-deriving:**
- **`RitualRiteContainsChaosOrbs{2,4,8}` render "…Exalted Orbs", and `…ExaltedOrbs{2,4,8}` render
  "…Chaos Orbs" — id stem and text are SWAPPED.** The text is what the game shows, so the text renders
  and the row carries `idMismatch: true`. Same class as the Emerald/Sapphire swap in
  [liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md). Do not "fix" it by trusting the id.
- **`RitualRiteContainsVeryRareUnique` has no text at all** — a real 61st bounty GGG never wrote a line
  for. Ships as `textless: true` and renders as "Unnamed very rare unique"; dropping it would make the
  page claim a 60-row roster.
- **4 of the 10 altar types have `SpawnWeight` 0** (Prowling, Fractured, Plagued, Croaking) — described
  and unrollable. Flagged `spawns: false` and rendered with a "never rolls" badge.
- **A unique bounty must route BY NAME, not by `baseItemId`** — the base is what it drops on, so routing
  on it lands "Mageblood" on the Heavy Belt page. copy-catalog uses `uniqueRouteByName`; the resolver
  ships uniques with no `id` so the wrong join is impossible.
- **"Tribute to the Goddess" is NOT Ritual.** It is one grade of the Offering/Tribute/Gift/Dedication
  ladder and carries no Ritual marker in any id — the word is a coincidence with Ritual's currency.
- **Item ids ≠ guessable paths.** An earlier path-enumerated filter silently lost 4 items: the pinnacle
  key is `Currency/Ritual/…`, the books are `QuestItems/SkillBooks/…`, the quest dupes are under
  `QuestItems/Gallows/Endgame/…`. Match on the id containing `Ritual` (minus `/Gem[s]/`), not on paths.
- **⚠️ A HAND-WRITTEN LIST IS HOW THE HOLE GOT IN.** I hardcoded `bosses` as two names and shipped it
  missing **The King in the Mists** — the Rite's own pinnacle boss — because nothing checked it against
  the data. Now DERIVED from `areas.json`'s `MapUberBoss_Ritual` (Caer Tarth) + `RitualLeagueBoss`
  (Crux of Nothingness) `bosses` arrays, with the Queen as one documented exception (she guards an
  ALTAR, so no area names her). **Derive rosters; don't type them.**
- **`areaLinkById` in copy-catalog is keyed by area ID, not slug** — hand it a slug and it silently
  returns nothing, so the area link just goes missing. The resolver ships `areaId` for this reason.
- **Map Fragments / Pinnacle Keys / Vault Keys have no item detail page**, so the three Rite chain items
  render unlinked. That's correct, not a broken join.
- **⚠️ `RitualConstants` MIXES ENGINE INTERNALS IN WITH THE REAL NUMBERS, and says so nowhere.** 3 of
  its 11 rows are not player-facing: `SpawnRateExponentVsMonsterCount` (0.75, tuning),
  `ExpectedNumberOfMonsters` (40, the baseline that formula normalises against — NOT a claim about how
  many monsters a Ritual holds), and `ShaderMaxPercentageOfKills` (90) which is a **GRAPHICS** constant
  — the arena's ground shader reaching full intensity. **I shipped that one labelled "kills at which the
  arena is fully drained", inventing a mechanic out of a rendering value**, and the user caught it. The
  tell: every other `shader` string in the dat is a rendering one (`ErrorLoadingShader`, the
  shader-cache wipe text). Now flagged `playerFacing: false` and hidden; a NEW constant defaults to
  true so it surfaces and gets classified rather than being swallowed. **A balance/constants table is
  not a list of facts about the game — classify each row before labelling it.**
- `MonsterFirstReviveLessPoints` is genuinely **0** (a first revive costs no Tribute; only repeats do).
  Rendered as "Tribute unchanged" — "0% less Tribute" reads as a typo.
- **Ritual TABLET mods are deliberately excluded** (user's call): they're `tincture` domain +
  `tower_augment_ritual`, so they already render at `/modifiers/ritual-tablet`. The overview links there.
- **⭐ The Viridian Wildwood section (added 0.5.5, 2026-09-04).** `ritual.json` gained a `wildwood` block
  and /ritual renders it: Sacred Bloom with the game's own effect + directions, what it does to the
  Atlas (linked to `/atlas/content`), and the `WildwoodWisp` keyword — the only published number in the
  feature (30% increased Tribute within 3 metres). Three sources because none states the mechanic alone.
  **⚠️ This does NOT reopen the item-roster decision below — it is ONE item, and only because it has
  nowhere else to live:** Sacred Bloom's class is `AtlasCurrency`, which has no browsable item view (only
  two bases carry it, and the other, `Simulacrum`, is surfaced by its own mechanic page). So `item.route`
  is expected to be ABSENT, and the obvious-looking "fix" — adding a currency view for a two-base class —
  is the wrong one. The model's doc comment says so at the site.
- **Cut from the overview 2026-08-06 (user's call), removed end-to-end rather than left as dead payload:**
  the 16-item Ritual set, the Ritual atlas sub-tree, per-altar monster families + spawn patterns, and the
  four `SpawnWeight` 0 altars (still in the dataset, filtered by the page). The `SpawnPatterns` /
  `MonsterPacks` columns came back out of `config.json` too. Only the five **Rite-gated** atlas notables
  survive, on the Rite page.

## ⚠️ I WAS WRONG THAT THE CONFIG ADDITION WAS SAFE. It regressed the changelog.

I claimed adding `RitualRuneTypes`/`RitualConstants` to `config.json` couldn't hurt the patch-diff
snapshots, reasoning that `catalog-reresolve` only runs `resolve.ts` / `resolve-monsters.ts` /
`resolve-ascendancies-diff.ts`, so a table read solely by a NEW resolver can't block a re-resolve.

**That reasoning is wrong: the gate is the CONFIG TABLE LIST, not which resolver reads the table.**
Proof, 2026-08-06: after the config change I ran `npm run changelog` and `driftExposed` went **0 → 21**,
every transition falling back to its archived `resolved/`. Restored with
`git checkout -- data/catalog-changes.json` (verified back to 0 of 21).

**The trap has two halves and I hit both:** config growth breaks re-resolve for every older snapshot
(exactly what [patch-diff-feature](patch-diff-feature.md) already documented), AND `catalog-reresolve`'s cache is keyed by a
hash of the RESOLVER SOURCES, so editing any resolver silently invalidates it and the next `changelog`
re-runs the whole chain and discovers the breakage. Editing resolvers is therefore enough to trigger it.

~~**Live hazard: the next `npm run changelog` regresses it again.**~~ **✅ RESOLVED 2026-08-12** by the
chain re-backfill — see [patch-diff-feature](patch-diff-feature.md), which is the current word on this. The "do not run
`changelog`" instruction above is **obsolete; ignore it.** Re-confirmed 2026-09-04: the 0.5.5 run
chained 23 transitions with **driftExposed 0 on every one**, after both a resolver edit (resolve-ritual)
and a `config.json` change.

Worth knowing for next time: the documented hazard is config **GROWTH** (a new table older snapshots
lack). 0.5.5 SHRANK the config instead (dropped two unreadable `UltimatumModifiers` columns), which is
safe in the same way for the opposite reason — every older snapshot still has them.

Verified: build 6213 → **6227 prerendered routes**, lint clean both repos, `npm run check` clean in
extraction, and all **45 outbound links** from the two pages resolve to real prerendered pages.

## Facts from the community guide (user-supplied 2026-08-06), NOT in the dat

Worth keeping because the dat does not carry them (`RitualBalancePerLevel` names 1 of 17 columns):
**reroll costs 1000 Tribute, once per map**, reducible by tablets and atlas points; **Tribute is
per-map and lost on leaving**; **at least 3 Rituals per map**, and doing only one hides the better
Favours; **Defer** part-pays an item so it returns cheaper in a later Rital map; leftover Tribute is
offered to the King to fill the Audience bar. The 6 altar types the guide lists match our 6 rollable
ones EXACTLY, which independently confirms the `spawns` filter. **Queen's requires the Mysterious Rites
atlas node** (our `Queen1` row's `EnableStat` is that gate). In a Rite chain, **monsters from previous
maps in the chain are revived too, including bosses**. NOT baked into the dataset: it is third-party,
and [game-data-first](game-data-first.md) says the dat leads and outside sources are attributed backup.

⚠️ **VERIFYING A RENDERED PAGE: strip the `ng-state` script first.** Grepping the whole SSR response
matched the inlined TransferState and twice reported content as "still rendering" when the markup was
correct — the slice legitimately carries rows the page filters out. Also expect false positives from
the site nav ("Items") and from real game text ("Ritual Circles" matching a search for "Circle").

Related: [endgame-page-consistency](endgame-page-consistency.md), [ui-shared-primitives](ui-shared-primitives.md), [nav-restructure](nav-restructure.md), [pending-work](pending-work.md).

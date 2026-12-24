---
description: "/campaign (289 areas) + /quests fully SHIPPED 2026-07-30 in two batches (base: assets 6422005, ext c6f8807, ui 3f0c9f0; refinements: assets 0222ee3, ext bf2eadb, ui 5de74dd) — per-quest pages, name-based quest slugs, quest rows w/ Act column, Act 5 hidden, Act 6 = Interludes, area art as page background, mechanic areas de-listed. WorldAreas column-subset trap, Act/AreaLevel unmaintained on portal areas, MapPins is the writing, QuestStates.Order runs BACKWARDS, idAliases."
type: project
updated: 2026-12-24
---

# Campaign & quests feature

**SHIPPED + PUSHED 2026-07-30** — assets `6422005` (pushed + deployed to Pages), extraction `c6f8807`,
ui `3f0c9f0` (ui push = live deploy). Built in two rounds in one session: areas first, then quests
folded in.

## What exists

- **extraction**: `resolve-areas.ts` → `areas.json` (289 areas, 7 acts, 165 KB);
  `resolve-quests.ts` → `quests.json` (91 quests, 114 KB); `extract-campaign-art.ts` (21 act
  backdrops); `extract-quest-art.ts` (61 quest icons). All four wired as npm scripts;
  `resolve:areas` + `resolve:quests` appended to the `resolve` chain; both JSONs in `sync-ui-data.ts`.
  `config.json` gained `Acts`/`Quest`/`QuestType`/`QuestStates`/`QuestRewardOffers`/`QuestRewards`/
  `QuestRewardType`/`MapPins` and **widened `WorldAreas` from 9 to 18 columns**.
- **ui**: `src/app/features/campaign/` — `act-page`, `area-detail-page`, `quests-page`,
  `campaign-sidebar`, `quest-card` (shared by the act page and /quests), `campaign.service.ts`,
  `campaign.models.ts`. Routes `campaign/act/:act`, `campaign/area/:slug`, `quests`, with prerender
  params in `app.routes.server.ts`. **Campaign is a TOP-LEVEL nav menu** (entries: Areas, Quests),
  between Passives and Endgame — see [verify-my-own-wiring-first](verify-my-own-wiring-first.md) for why it started in the wrong place.
  Update 2026-12-11: no longer a top-level menu. Since 2026-08-02 "Campaign Areas", "Quests" and
  "Permanent Bonuses" are entries in the Reference group of `NAV_MENUS` (`ui/site-nav.ts`).
- 6054 prerendered routes (was 5756).

## ⚠️ The trap that hid the whole feature

**`WorldAreas` is extracted with a COLUMN SUBSET.** It has 31 named columns; `config.json` listed 9.
Every unlisted column reads `undefined`, so a probe reported `Connections: []`, `LoadingScreens: []`,
`HasWaypoint: false` on **all 444 rows** — indistinguishable from "PoE2 has no campaign graph." It has
one: 105 areas carry connections and Act 1 resolves cleanly (Riverbank → Clearfell → {Mud Burrow,
Grelwood} → …). `resolve-areas.ts` now **asserts** the columns it depends on rather than emitting a
hollow dataset. **Apply this suspicion to any other subset-extracted table** — a new instance of
[dont-declare-data-absent](dont-declare-data-absent.md).

## Data facts worth not re-deriving

- **`MapPins` (559) is where the campaign's writing lives**, and nothing else uses it. Area pins carry
  the zone blurb; their CHILD pins are the named encounters, in **before/after pairs**
  (`G1_2_CarrionCrone` = the rumour, `…Slain` = the aftermath) → `hint`/`aftermath`. 196 encounters
  across 86 areas, 52 linked to the bestiary. Two joins that bite: a child pin's area comes from
  **`ParentMapPin`, NEVER its id prefix** (`G1_11_FarmlandRune` is parented to Ogham Farmlands, not
  Hunting Grounds — the id is wrong), and **`WorldArea` is null on many area pins** while
  `WorldAreasKeys` holds the self-reference (Riverbank, Mud Burrow, Root Hollow).
- **`QuestStates.Order` RUNS BACKWARDS.** Order 0 is "Quest Complete"; the HIGHEST Order is the opening
  objective. Read low-to-high and every quest comes out inside out. Runs of one repeated Message
  collapse (a filling counter). The result is the game's objective **tracker**, not a walkthrough — the
  state machine branches on `FlagsPresent`/`FlagsMissing`.
- **Quest rewards have two levels meaning different things.** Several **offers** = separate grants;
  several rewards **inside one offer** = pick-one. Shrike Island grants a ring AND a gem, where the ring
  is a choice of four. 14 quests offer a choice. `QuestRewardType` (from `Quest.NormalReward`) is the
  separate promised category and the only descriptor for non-item grants (Salvage Bench Unlock, Atlas
  Passive Points, Gold).
- **`idAliases` is load-bearing.** One place is often several dat rows (Halani Gates =
  `G2_3`/`G2_3a`/`G2_3s`; Trial of the Sekhemas = `G2_13` + 16 `Sanctum_*`; Precursor Tower = 7 biome
  variants; **38 in all**). `areas.json` keeps the canonical row (shortest id) and maps the rest onto
  it. Other tiers record whichever raw id the game used, so resolving through the map is what makes
  their links land: monster spawn links went **97.3% → 100%**. Grouped by name+act+map so places that
  merely share a name stay separate (The Well of Souls is an Act 2 area *and* an endgame arena).
- **Quest areas: 63 of 91.** `QuestStates.WorldArea` alone reaches 25; adding
  `QuestStates.MapPinsKeys → MapPins.WorldArea`/`WorldAreasKeys` lifts it to 63. The rest are town-only
  or purely flag-gated.
- **Quest slugs come from the NAME, with an act qualifier only where names collide** (revised
  2026-07-30 — the original "slug from the `Id`, never the name" was wrong for a *reader*). The dat `Id`
  is unique but is internal dev shorthand naming a DIFFERENT thing than the quest: "Reaching Clearfell"
  is `TheMiller`, "Treacherous Ground" is `MudBurrower`, "The Runeseeker" is `Expedition2Act1` — so
  `/quests/the-miller` reads like a broken link. Names DO repeat, hence `assignSlugs()` in
  resolve-quests.ts: 78 bare, 13 qualified `-act-<n>`, and a `-2` for the two same-act pairs (Dark Mists
  in Act 4, Arbiter of Divinity in Act 10). Assigned AFTER the content filter over the sorted list, so a
  dropped row never eats a name and the numbering is stable; the resolver PRINTS the qualified list so a
  patch that adds a duplicate name (and thus moves a URL) shows up.
- **⚠️ `WorldAreas.Act` and `WorldAreas.AreaLevel` are UNMAINTAINED on portal-entered mechanic areas, and
  then contradict each other.** `IncursionTemplePresent` "Lost Temple" is **Act 1 at level 65** (the user
  spotted this); `IncursionHub` "Vaal Ruins" is **Act 3 at level 2**. Neither is pinned on any act world
  map and neither has a connection. WHICH column is wrong differs per row, so don't guess a value —
  `resolve-areas.ts` flags them (`levelUnverified`) and demotes campaign ones to `kind: 'other'`; the UI
  then prints neither the level nor the act. The check derives its band from the **acts' own town levels**
  (a town's AreaLevel is its act's EXIT level: Clearfell Encampment 15, Ardura Caravan 32, Ziggurat
  Encampment 44, Kingsmarch 53, The Refuge 64), so it is not tuned — the same 5 rows fall out at any slack
  from 4 to 12. The other 3 are `BossRush_Area1..3` (act 10, level 35), which keep `kind: map`.
- **`kind: 'other'` IS the mechanic-sub-area bucket** — 12 Expedition sub-areas (Smuggler's Den, Sulphur
  Mines…), 2 Abyss boss arenas, + the 2 Incursion rooms. The user's call (2026-07-30): **do not list them
  on act pages at all.** ⚠️ Consequence: 11 of them are now linked from NOWHERE (the /endgame/expedition
  page's `areas` are a DIFFERENT set — `ExpeditionSubArea_*Boss` + `ExpeditionLogBook_*`, which aren't in
  areas.json). Still prerendered + in search. If that's worth fixing, the Expedition page is the home.
  Update 2026-12-11: fixed the same day. `resolve-expedition.ts` emits them as `encounterAreas` (ext
  `521c644`, ui `ceef244`), now on `/expedition/areas`; since 2026-07-31 they live at `/atlas/maps/<slug>`
  ([atlas-feature](atlas-feature.md)). Lost Temple and Vaal Ruins are still linked from nowhere.
- **Act 0 is not an act.** It is where the dat files MECHANIC objective rows: eight identically-named
  "The Trial of the Sekhemas" rows (one per Sanctum objective type), plus Trialmaster's Challenge and
  Explore the Temple. Excluded.
- **There is NO per-area map art.** The act world maps are **3D terrain scenes**
  (`Metadata/Terrain/WorldMaps/…`), not textures. The loading screens are act/biome level — 21 cover all
  289 areas (`CaravanLandscape` alone serves 19 zones) — so they're a low-opacity region banner, never a
  portrait. `extract-campaign-art.ts` is the **one extractor that downscales** (2844×1600 source,
  ~215 KB each native → width 1200 @ q78 → 0.88 MB for the set).

## Design decisions to keep

- **Slice layout is driven by page weight.** `campaign/index.json` is inlined into all 296 campaign
  pages, so quests are NOT folded into it: `quests/index.json` (75 KB) is read by `/quests` alone,
  `campaign/quests/<act>.json` is the act page's cut (~10 KB), and area details carry a 3-field quest
  stub. Folding the full set in would have put ~46 KB on every campaign page.
- **`routeForBase` in `copy-catalog.mjs` is shared** by the Expedition and quest reward joins. Quest
  rewards hand out runes and uncut gems, which page at `/augments/` and `/items/gem/` — the bare
  `routeByBaseId` silently loses every one of those links.
- **Membership filters are shared via `util.ts` `isDevAreaId`** so the bestiary can't name an area with
  no page. That also fixed a pre-existing bug: `[DNT-UNUSED] Vahi Loa` and `[DNT] River Barrens` carry
  real pack rosters, so 24 spawn rows advertised areas absent from the live game. It also caught
  `MapHideoutShoreline_Claimable`, which has `IsHideout: false`.
- **Rows with a name and nothing else are dropped** (12 quests): `TreeOfSouls2` duplicates a "Secrets in
  the Dark" that DOES have data, so listing it reads as a bug. All 12 are named in the resolver report.
- **Placeholder filtering must cover reward names, not just quest names** — Act 5's "No Rest for the
  Blighted" rewards `[DNT-UNUSED] Blighted Core Bomb`, and with that gone the quest drops as content-free.

## Refinement rounds 2026-07-30 — SHIPPED (assets `0222ee3`, ext `bf2eadb`, ui `5de74dd`)

Both rounds below went out in one batch. Build green at **6139 routes** (6054 − the Act 5 page + 86 quest
pages); lint + format clean.

- **Progression order.** `/quests` and the act sections sort by `startLevel` (lowest area level the quest
  touches), baked in copy-catalog so no page needs the campaign index to sort. Alphabetical had put
  *Reaching Clearfell* — area level 1, the first quest — sixth in Act 1. Shared `byProgression` comparator
  in campaign.models.ts. **⚠️ The key is CLAMPED to the act's own level range**: a quest can be filed under
  one act while its only area belongs to another — *Ancient Beacons* exists as an Act 1, 2 AND 3 row, all
  pointing at Vaal Ruins (an Act 3 area, level 2), which unclamped sorted the Act 2 copy above *Earning
  Passage*. Costs exactly one quest its key. I also TESTED excluding towns and restricting to same-act
  areas — both lost data and fixed nothing; don't re-add them.
- **A page per quest** — `/quests/:slug`, 86 prerendered, from new `quests/quest/<slug>.json` slices.
- **Lists are ROWS, not cards** (`quest-row.ts`; `quest-card.ts` DELETED). Detail moved to the per-quest
  page, so the list tiers drop `objective`/`steps` → `quests/index.json` went **75 KB → 36 KB** and
  `/quests` **46 → 31 KB gzipped**. Hence the `QuestListRow` type (`Omit<Quest, 'objective'|'steps'|
  'stepsTruncated'>`) so a list view can't read a field its slice doesn't carry. `/quests`' text filter
  therefore does NOT search objective text — deliberate, commented.
- **Act 5 hidden** via `HIDDEN_ACTS = new Set([5])` in copy-catalog — at the PRESENTATION boundary, so
  areas.json/quests.json stay complete. It has no areas at all in the dat and no town row. 91 → 86 quests.
  Update 2026-12-11: `HIDDEN_ACTS` is now DERIVED (an act with no areas is hidden; ui `1ecc4e6`), so Act 5
  appears by itself once 1.0 data ships its areas. Unreleased acts' quests now show on /quests with a
  "Not in the game yet" note while reveals are active (`UNRELEASED_ACTS`).
- **Act 6 is "Interludes"** everywhere via one `actLabel(act)` helper in campaign.models.ts (six components
  were each deriving it); copy-catalog keeps a matching `actLabelFor` for search records.
- **`CampaignService` rewritten to the BestiaryService pattern** — every loader reads TransferState and sets
  a signal **synchronously**; no `toSignal`/`initialValue` over a route-param observable. There is a
  warning at the top of the file saying why. (This was done chasing a flash bug it turned out not to cause,
  but it IS the right pattern and the four pages are now consistent with the rest of the site.)
- User-directed text removals, do not reintroduce: the area page's "What the act world map marks…" blurb,
  the /quests "Every campaign quest, with the areas it touches…" subtitle, and the act page's "Story quests
  first…" line. The user is trimming explanatory prose — prefer bare headings.

### Round 2 (same day) — user-directed polish

- **Quest URLs re-slugged from the name** — see the slug bullet above. This is the fix for "the quest urls
  from the list page seem to use a different url than I expect."
- **`/quests` is ONE flat table with Act as a column**, not a section per act (`rows()` sorts
  `act || byProgression`); the "Quest" column header is now "Name". `QUEST_ROW_COLS` is exported from
  quest-row.ts (`plain` / `withAct`) and the list header binds the same string, so header and cells can't
  drift — the two grid templates had already been duplicated once. `QuestRow.showAct` is off by default
  because the act page groups by act already.
- **Act page's "Town" heading → "Towns"**: Interludes (act 6) has THREE (The Refuge, The Khari Bazaar,
  The Glade). Every other act has one.
- **Quest rows WRAP, never ellipsify.** The areas and rewards cells are lists of names, and `truncate` hid
  the very thing you were scanning for while the `title` tooltip is invisible on touch. `wrap-break-word`
  (Tailwind v4's canonical name — `break-words` lints as legacy), name column capped at 15rem so the
  wrapping columns get the leftover width, and **`min-w-*` moved to `sm:min-w-*`** so a phone doesn't scroll
  the whole page sideways. Below `sm` the five cells live in a wrapper that goes **`sm:contents`** — without
  that they wrap into the 2-column mobile grid in pairs (act beside level) and line up with nothing.
- **Endgame (act 10) page order: Map areas BEFORE Quests**, and no level on the map cards (146 of 166 are
  level 65, so it was a column of one repeated number; each area's own page still states it).
  (Obsolete since 2026-07-31: there is no act 10 page; its areas moved to `/atlas/maps`, see [atlas-feature](atlas-feature.md).)
- **"Other bosses" → "Bosses"** on area pages. On 138 of the 139 pages that show it, it is the ONLY boss
  list — "other" was qualifying a distinction (spawn roster vs world-map pin) the reader couldn't see.
- **⚠️ The loading screens have the game's ornate loading-BAR chrome baked into the bottom third**, and
  `object-cover` on a short wide banner box centres vertically — landing on exactly that strip of frame.
  That was the "area images use just a bottom sliver of the art" report. Fixed by making it the page
  BACKGROUND: a `pointer-events-none absolute -z-10` layer, `h-72`, bled past `<main>`'s padding with
  negative insets, `object-[center_25%]` (the subject sits ~20–55% down; 25% never reaches the chrome at
  ~68%), `opacity-25` + a bottom-up neutral-950 gradient. The wrapper needs **`relative isolate`** — the
  shell root carries `bg-neutral-950`, so without a new stacking context a `-z-10` child is painted out by
  that ancestor background. Same reason a `fixed -z-10` full-page wash does NOT work here.

## Open (user said "we still have some more work to do" on quests, 2026-07-30)

- **Refining quests is the live thread.** Known weak spots: 13 story quests have no area; 9 quests hit
  the 40-step cap (`Legacy of the Precursors` by 99); 108 reward items have no detail route (atlas Books
  of Knowledge, fragments, logbooks, tattoos, quest items — none have pages — plus the unlevelled
  `Uncut Skill Gem` base).
- **Act 5 is unreleased in the data**: no town row in `Acts`, and several of its quests were content-free.
- Two user-directed text removals were applied on 2026-07-30 — do NOT reintroduce the area "What the act
  world map marks in this area…" blurb or the /quests "Every campaign quest, with the areas it touches…"
  subtitle. The user is trimming explanatory prose; prefer bare headings.

## 2026-12-24: placeholder areas and quests

- `isDevAreaId` (util.ts) also drops the world map screens (`G1_WorldMap`, `Conquerors_TownMap*`), the two
  hideouts, the login scene and `PlayerAtlasHideoutInert`. `PlayerAtlasHideout` stays: it is a real Atlas node.
- The endgame passive books (`/SkillBooks/AtlasSkillBook*`) no longer exist in 1.0 but quest rewards still name
  them. `resolve-quests.ts` drops the reward, and a quest that was nothing but books goes with it.
- Two `Quest` rows with the same content (Blank Runes and its Conquerors copy) are merged before the slugs are
  given, so neither gets a suffix.

Related: [expedition-runeforging-data](expedition-runeforging-data.md) (its `remnantRewards` now surface on area pages),
[bestiary-feature](bestiary-feature.md), [dataset-backed-page-recipe](dataset-backed-page-recipe.md), [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md).

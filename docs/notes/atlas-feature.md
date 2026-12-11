---
description: "/atlas SHIPPED 2026-07-31 (assets e5936f2, ext 6d6a837, ui 23029b9): overview + 66 map-content types + the 181 endgame areas moved out of /campaign. ⭐ ATLAS v2 = /atlas/masters SHIPPED 2026-08-02 (ui c801f9e, ext 7f5427d, assets 9fe93be): 3 masters x 12 keystones with the game's own panel art (85 textures, 0 missing). The 4-rows-of-3 layout is DERIVED and triple-corroborated. Atlas* tables are saturated with PoE1 leftovers sitting in the SAME tables as live content. The dat files every map under a synthetic act 10."
type: project
updated: 2026-12-11
---

# Atlas feature

Picked as the next endgame mechanic after the four in [endgame-page-consistency](endgame-page-consistency.md) shipped — it was the
last candidate left ([endgame-mechanic-survey](endgame-mechanic-survey.md) scored Breach/Delirium/Abyss as near-empty). User chose
**overview + content only** for v1 out of four proposed scopes.

## Scope, and what was deliberately left out

The Atlas is ~3600 rows across 49 present tables. Shipped: `/atlas` (overview), `/atlas/content` (66
types), `/atlas/maps` (181 areas). **NOT shipped and deliberately so:**
- **`EndgameMapAtlas` (1242 rows)** — the atlas node graph. A visual-tree job, same class of work as
  `/passives/tree`. Don't let it get folded into a "just one more page" ask.
- ~~`AtlasClassPassives`~~ — BUILT 2026-08-02 as `/atlas/masters`; see the v2 section below.
  `AtlasPassiveSkillSubTrees` (6) SHIPPED with [atlas-tree-feature](atlas-tree-feature.md).
- `EndgameMapNodeStats`, `AtlasMods` (143), `EndgameMapTablets` (8), `EndgameMapAtlasTowers` (5).

## ⭐ ATLAS v2 — `/atlas/masters`, SHIPPED + VERIFIED LIVE 2026-08-02

User: *"let's work on the atlas masters… if we can, let's use the original art for it."* **We could — the dat
names every piece of chrome, and all 85 textures came out of the bundle with 0 misses.** Both tables added to
`config.json`; the panel resolves inside `resolve-atlas.ts` (same domain, one provenance) into
`atlas.masters`, sliced to `atlas/masters.json` (19 KB).

**The three masters** are `Doryani` ("Doryani's Science"), `Hilda` ("Hilda's Hunting") and `Jado`
("Jado's Spycraft") — `Description` is the discipline AND the exact name of the master's quest.

### ⭐ FOUR LEVELS OF THREE — derived, and worth keeping

`AtlasClassPassives` has **no row or level column**, yet the panel is 4 rows of 3. Three independent sources
agree, which is why it ships as fact (and `resolve-atlas.ts` ASSERTS 3 × 4 × 3 so a patch can't silently
reshape it):

1. `ClientStrings.AtlasKeystoneInformationPopup` — the panel's own info text: *"Each level unlocks an
   additional row of options and one point to allocate… any combination of options may be selected."* It also
   says selection can be changed freely **before opening an area**. This string is the whole mechanic; the
   Atlas tables hold no rules at all.
2. **The panel art proves the layout.** `atlasscreen/keystonesui/mainbgexpanded` (940×900) has a narrow left
   column for the 280×640 portrait and a right area divided by three lines into **four rows**.
3. **Each master's quest has exactly four stages** — `Quest.EndgameClassQuest{Doryani,Hilda,Jado}`. Hilda's
   completion line says *"you have tracked and defeated four Great Beasts"*; Jado's names four maps (Jade
   Isles, Sealed Vault, Sacred Reservoir, Derelict Mansion); Doryani's is the Immured Fury plus three
   Corrupted Nexuses.

Corroborated by content: **row 4 of all three masters is the only row that mentions Pinnacle Bosses and
Citadels.** Dat order = panel order.

### Data facts

- **36/36 keystones render an effect** — the templates come from `atlas_stat_descriptions`, which
  `resolve-stat-descriptions.ts` already reads. Verbatim, including the game's own grammar slips ("have an
  50% increased chance"). Real content, e.g. *Untold Histories* carries a DRAWBACK ("Pinnacle Bosses take
  35% less Damage") alongside its bonus.
- ⚠️ **`AtlasClassPassiveClasses` row 0 is `None`** — a placeholder with only console button art. `Class`
  indexes this 4-row table and **1-3 are the real masters**; don't assume 0-based-means-first-master.
- ⚠️ **`QuestStates.Order` RUNS BACKWARDS** (order 0 is "Quest Complete") and the map-completion states
  exist once per remaining-map **permutation** — Jado has 47 states for four maps. So the shipped
  `quest.objectives` is a DEDUPED CHECKLIST in forward order, and the page says so rather than implying a
  strict sequence.
- **Only Hilda has a documented point source beyond levelling**: the `GreatBeast` + `HildasFavour`
  KeywordPopups. Doryani and Jado have no equivalent, so don't present it as a symmetric rule.
- ✅ **The 6 `IsMultipleChoice` "Type Selector" rows are a DEAD END — lead closed.** They have no stats, no
  option variants, and are placed in no `.psg` graph: inert scaffolding, NOT master-tab content. The masters
  live entirely in `AtlasClassPassives` and have no `PassiveSkills` row at all. Don't re-investigate.

### Art — 85 textures, 0 missing

Keystone icons `2dart/skillicons/passives/atlasmasters/*` (124², **inactive AND a glowing active variant**
each — the page swaps on hover, which is what the game does on allocation). Chrome under
`2dart/uiimages/ingame/atlasscreen/keystonesui/`: `tab{1,2,3}{Active,Inactive,ActiveHover}` (120²),
`master{1,2,3}normal` (280×640 full-body portraits, ~65 KB webp each), `iconframebg` (140², the square plate
behind each icon — an opaque black centre, so the icon reads exactly as in game).

- ⚠️ **THE CHROME PATHS ALREADY CONTAIN `Art/Textures/Interface/2D/`**, unlike `KeystoneArt` and every other
  table's short `Art/2DArt/...`. `resolve-atlas.ts`'s `art()` canonicalises BOTH to the short form, so
  `candidates()` works unchanged — the trap is only if you PREPEND the long prefix to an already-long path.
- `ButtonBase`/`ButtonActive`/`Tab` are `ConsoleNew/KeystoneUI/…` gamepad chrome (`Tab_01` is 1.7 MB) —
  deliberately skipped.
- `mainbgexpanded` deliberately NOT shipped: 227 KB of fixed-size 940×900 panel frame that can't reflow, and
  positioning a grid inside it would fight the responsive layout. It was still load-bearing as EVIDENCE for
  the four-row derivation above.
- ⚠️ Re-extracting bumped 72 pre-existing icons from an older bulk skill-icon run to quality 90 (~+1 KB
  each) — they were extracted at a lower quality for tree-sized display. The dir also holds `keystone13-15`
  art with no matching dat row; harmless, already committed.

### Page

`/atlas/masters` on `MechanicShell` (now `SectionShell` in `ui/section-shell.ts`, ui `d4a4475`) + `ATLAS_NAV`, a real `role="tablist"` strip using the tab plaques, then
per-master: portrait + how-to-unlock + four level rows of keystone cards on the shared `mech-grid`.
⚠️ **All three tab panels are ALWAYS rendered and the closed ones CSS-hidden — never `@if`.** Same reason as
the nav dropdowns ([nav-seo-crawlability](nav-seo-crawlability.md)): Googlebot renders but never clicks, so an `@if` would keep 24
of the 36 keystones out of the prerendered HTML. Verified: 36 keystone names in the built page.

⚠️ **The casing invariant from [local-dev-and-deploy](local-dev-and-deploy.md) applies.** Pre-empted this time by checking all 79
built asset URLs against the on-disk names SEGMENT BY SEGMENT (Windows is case-insensitive, so
`existsSync` alone proves nothing) — all case-exact before deploying.

## ⚠️⚠️ PoE1 LEFTOVERS — WORSE HERE THAN IN Incursion2

In [atziris-temple-feature](atziris-temple-feature.md) the leftovers were a whole separate table (the missing `2` was the tell).
In `Atlas*` **they sit in the same tables as live content**, so there is no structural tell at all. The
only reliable signal is a **PoE1 proper noun: Awakener, Maven, Conqueror, Sirus, Elder, Shaper.**
Confirmed leftovers, none of which resolve-atlas.ts reads:
- `MapSeries` (20) — "Original", "The Awakening" (PoE1 2.0 map series)
- `AtlasExiles` (4) — Crusader / Redeemer / Eyrie, the PoE1 Conquerors
- `AtlasInfluence*`, and the Maven icons in `AtlasPrimordialBossOptions`
- `atlas_orion_*` / `atlas_warlord_*` KeywordPopups — Awakener-fight buff descriptions.
  **This is why the overview is curated by explicit id**: a prefix match on `/atlas/i` pulls them in.

(`AtlasPrimordialBosses` is genuinely mixed — `CleansingFire` and `Tangle` ARE PoE2 pinnacles.)

## Data facts worth keeping

- **`EndgameMapContent` (67) is the best cross-link surface on the site.** Every description is the
  game's own keyword-linked text — "Area contains [ContainsIncursion|Vaal Beacons]" — so the content
  page resolves into /temple, /expedition, /sekhemas, /chaos through the existing tooltip machinery for
  free. 212 tooltips on one page. Works only because the slices go through copy-catalog's `writeJson`,
  which is what harvests link ids ([keyword-popups-glossary](keyword-popups-glossary.md)).
- **The drop rule is the DAT'S OWN, not a heuristic.** `BreachCity` is the only row with no
  `VisualIdentity`; its name says "[DNT] Breach City - Not Shown to Players" and its description says
  "[DNT] No visual identity = not shown". The resolver ASSERTS the rule only ever removes `[DNT]` rows,
  so a patch that changes the meaning fails the build. 66 of 67 ship.
- **Content splits exactly 33/33** on whether it sets a `MapObjective`. Objectives are their own table
  because they are SHARED (all six Shrine variants set "Activate all Shrines") — which is why the page
  groups by objective rather than listing flat.
- **Only 13 distinct icons for 66 rows** — the art is per MECHANIC, not per content type. A grouping
  cue, never an identifier.
- ⚠️ **The two tables spell the same texture two ways**: `EndgameMapContent.AtlasIcon` gives
  `2dart/uiimages/...`, `EndgameMapObjectives.ContentIcon` gives
  `textures/interface/2d/2dart/uiimages/...`. Same files. `resolve-atlas.ts` canonicalises to the SHORT
  form (what sanctum/expedition art uses); 31 raw refs → 21 real files. 21/21 extracted, 0 missing.
- 13 biomes, but the glossary calls only six common (Grass/Forest/Swamp/Desert/Mountain/Water); the rest
  are city/stronghold/ocean specials. The overview page splits them on that.

## ⚠️ THE act-10 SPLIT — read before touching area links

**`act: 10` is not a real act.** It is the synthetic "Endgame" bucket the dat files every map under, and
it held **181 areas**: 146 maps, 20 unique maps, 14 portal-entered mechanic areas (the Expedition
excavation rooms, Lightless Void, Dark Domain) and the endgame town. They were being served under
`/campaign/area/<slug>` behind a fake seventh act. User asked for them moved (2026-07-31); they now live
at **`/atlas/maps`** and `/atlas/maps/:slug`.

Consequences, all load-bearing:
- **`areaLinkById` bakes a full `route`, and EVERY consumer must use it.** Nine slices link to areas and
  a slug does NOT say which section it is in. `['/campaign/area', slug]` is now a bug — fixed in
  bestiary spawns, quest areas, expedition excavation rooms, sekhemas floors and area connections.
  Verified after the move: 79 bestiary pages link into /atlas/maps, 235 into /campaign/area, 0 stale.
- **One `AreaDetailPage` serves both routes**, switched by `data: { section: 'atlas' }` on the route —
  NOT by inspecting the loaded area, or the rail flashes the wrong nav before data arrives. The flag
  also picks the slice prefix (`atlas/map/` vs `campaign/area/`).
- `campaign/index.json` dropped 289 → 108 areas and 6 → 5 acts. Act 10 is gone from the rail and from
  the prerender enumeration, so there is no `/campaign/act/10` page.
- ⚠️ **Lost Temple and Vaal Ruins did NOT move and are STILL ORPHANED.** They are `kind: 'other'` but
  their dat Act is 1 and 3 (with a contradicting AreaLevel — see resolve-areas.ts), so they stay in the
  campaign set. Their home is a link from `/temple`, which is what the removed "Where" section used to
  be. I wrote two comments claiming the move rescued them before checking; it doesn't.

## Redirects: deliberately NONE

User, 2026-07-31: *"we don't need to build redirects, nobody is using the site. we can remove any
existing ones."* So **all back-compat redirects were deleted** — the five `/endgame/*`, `/equipment`,
`/crafting`, `/currency`, `granted-skills*`, the four legacy `items/*-gems`, and `campaign/act/10`. Only
SECTION-LANDING redirects remain (`items`→`items/bow`, `campaign`→`campaign/act/1`, `uniques`,
`passives`, `modifiers`) because the app itself navigates to those. Verified no in-app links to any
removed path first. `public/_redirects` was untouched — everything in it is a functional CSR rewrite,
not a legacy redirect. **Don't re-add redirects for moved URLs until the site has traffic worth keeping.**
Update 2026-12-11: RETIRED by the user (*"we can do redirects, the site is live. before, it was just me."*). Moved
URLs now get a 301 in `public/_redirects`; the ones deleted above are not being restored.

Update 2026-12-11: that point has since been reached for some URLs. `public/_redirects` now carries real
301s: the four section-landing roots (ui `bc8097e`, 2026-12-10; Angular's meta-refresh stubs are deleted at
postbuild), renamed notables (0.5.4/0.5.5 tree), the 74 notables the 1.0.0 tree removed or repurposed (to
`/passives`), and the 8 unused map areas ([world-area-league-chances](world-area-league-chances.md)). The rule
in practice: a URL that was live and indexed gets a 301 when it moves.

## Files

- ext: `resolve-atlas.ts`, `extract-atlas-art.ts`, `data/atlas.{json,schema.json}`, +3 tables in
  `config.json` (`EndgameMapContent`, `EndgameMapObjectives`, `EndgameMapContentVisualIdentity`),
  `resolve:atlas` + `extract:atlas-art` scripts, wired into the `resolve` chain and `sync-ui-data.ts`.
- assets: 21 webps under `2dart/uiimages/ingame/atlasscreen/atlasiconcontent/`.
- ui: `features/endgame/atlas/atlas.{models,service}.ts` (moved into the per-mechanic subfolder 2026-09-05), `atlas-{overview,content,maps}-page.{ts,html}`,
  `ATLAS_NAV`, a copy-catalog block, the act-10 split in the campaign block, routes.
- v2 (masters) reused all of the above rather than adding a resolver/extractor/service: +2 config tables,
  a `masters` block in `resolve-atlas.ts` (+the schema), the masters art folded into
  `extract-atlas-art.ts`, `atlas/masters.json` in the same copy-catalog block, `loadMasters()` on
  `AtlasService`, and `atlas-masters-page.{ts,html}`. 85 webps in two new dirs.

**SHIPPED 2026-07-31** — assets `e5936f2` (+ Pages deploy, 21 files uploaded), ext `6d6a837`, ui
`23029b9`. Verified against the built artifact, not just a green build: 181 `/atlas/maps/<slug>` pages
prerendered, `/atlas/maps` carries 185 atlas hrefs, `campaign/act/` contains only 1/2/3/4/6 (no act 10),
6176 routes total.

Related: [endgame-page-consistency](endgame-page-consistency.md), [endgame-mechanic-survey](endgame-mechanic-survey.md), [flat-feature-routes](flat-feature-routes.md),
[campaign-quests-feature](campaign-quests-feature.md), [atziris-temple-feature](atziris-temple-feature.md), [dont-declare-data-absent](dont-declare-data-absent.md).

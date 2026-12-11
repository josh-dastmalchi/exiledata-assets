---
description: "Why the endgame pages looked like four different designs (user complaint 2026-07-30) and the fix. SHIPPED 2026-07-31 (ui cc1c9c4): all four mechanics on MechanicShell + MechanicSidebar + mech-card/mech-grid, flat routes, per-page slices. Also: don't tone mech-card with a border class (use --mech-card-border), and measure brotli not raw before calling a prerendered page heavy."
type: project
updated: 2026-12-11
---

# Endgame page consistency

> ⚠️ **NAMES BELOW ARE STALE as of 2026-08-05.** The utilities this memory created were renamed when the
> same failure turned up outside endgame: `mech-card` → **`panel`** (the two merged),
> `mech-grid`/`mech-grid-tight` → **`card-grid`**/**`card-grid-tight`**, `mech-icon-plate` →
> **`icon-plate`**, `--mech-card-border` → **`--panel-border`**. `MechanicShell`/`MechanicSidebar` had
> already become `SectionShell`/`SectionRail`. The REASONING here is all still correct — only the names
> moved. See [ui-shared-primitives](ui-shared-primitives.md).
> Update 2026-12-11: the files moved too. `endgame/mechanic-{shell,sidebar,nav}.ts` are now
> `ui/section-shell.ts`, `ui/section-rail.ts` and `ui/section-nav.ts` (`SectionNav`/`SectionLink`, ui `d4a4475`).
> The five `/endgame/*` redirects mentioned below were deleted the same day they shipped (ui `23029b9`).

The user asked "why do the endgame pages all look so different from each other?" I compared them rather
than guessing, and the answer is **not** that they use different frameworks:

All four DO share `browse-shell` + the endgame rail + `app-mobile-nav-opener` + `section-head` h2s + the
identical card idiom `rounded border border-neutral-800 bg-neutral-900/40` + a search filter. What drifted
was **unenforced magic numbers**, re-chosen per page:

| page | h2 sections | grid card min-widths | prerendered (before) |
|---|---|---|---|
| Expedition | 3 | 24rem | **812 KB** ← the worst, not Temple |
| Sekhemas | 6 | 20 / 22 / 14rem | 221 KB |
| Chaos | 4 | 18 / 24rem | 149 KB |
| Temple | 7 | 26 / 22 / 24rem | 400 KB |

Cards being visibly different sizes page to page is what reads as "different design". Temple also
introduced a rose card (`border-rose-900/50 bg-rose-950/20`) for Atziri that no other page used.

## The fix (Temple only so far)

- **`src/styles.css`**: `@utility mech-card`, `@utility mech-grid` (auto-fill at ONE scale, 24rem),
  `@utility mech-grid-tight` (18rem, for one-line entries). ⚠️ Both grids use `minmax(min(24rem, 100%), 1fr)`
  — a bare `minmax(24rem, 1fr)` forces horizontal scroll below 24rem, i.e. most phones.
- **`MechanicShell`** (rail + mobile nav + heading + blurb + optional back-crumb + `<ng-content>`),
  **`MechanicSidebar`** and **`mechanic-nav.ts`** (all four navs in one file). The page-level chrome
  existed in four hand-copied versions; now there's one. (These started as `TempleShell`/`TempleNav`,
  generalised before the second copy.)
  ⚠️ `routerLinkActive` must be `exact: true` for the section root only — the others must be non-exact or
  `/temple/rooms` unlights on `/temple/rooms/garrison`. Hence the per-entry `exact` flag on `MechanicLink`
  rather than a blanket option.

- **`@utility mech-icon-plate`** — a lit plate for dark game glyphs. The temple's 60x60 room icons are
  near-black (rgb mean ~20-48) with partial alpha, drawn to sit on lit temple stone; on our near-black
  card they read as smudges. The user spotted this as "the ones in use look like they are supposed to
  have a background". Expect the same need wherever else raw in-game glyph art is used.

## ⚠️ THE RAIL IS THE MECHANIC'S OWN SECTIONS (user correction, 2026-07-30)

I first built a tab strip on the page AND kept the endgame-mechanic rail, then added an "In this section"
tile grid. Both wrong. The user's rule: **inside a mechanic, the left rail IS that mechanic's sections** —
exactly like Campaign's rail is acts and Skills' is skill types. Cross-mechanic navigation is the top
nav's Endgame group. Consequences:
- The mechanic's own rail replaces the cross-mechanic one (and feeds the mobile nav opener).
- **No tab strip and no in-page section index** — the rail is the index; a tile grid is a second copy.
- Taken to its conclusion 2026-07-31: once every mechanic had its own rail, `EndgameSidebar` had no
  renderer left and was deleted.
- ⚠️ Rail `exact` must be TRUE for the section root only and FALSE for the rest, or Rooms unlights on
  /temple/rooms/garrison.
- Deliberately NO counts in the rail (unlike CampaignSidebar): it renders on all 37 temple pages, and
  loading the index just to print "32" would inline 9 KB into pages that otherwise don't need it.

## MIGRATION COMPLETE — SHIPPED 2026-07-31 (ui `cc1c9c4`, ext `90b1dea`, assets `d305f25`)

All four mechanics now run on the same shell, the same rail component, the same card/grid utilities, and
per-page data slices. Green at build time; lint + prettier clean. (The Atlas joined them as a fifth
mechanic later the same day — [atlas-feature](atlas-feature.md) — and is the only endgame work still uncommitted.)

**⚠️ CORRECTION to the size framing above — raw prerender size was never the real cost.** Those KB
figures are uncompressed HTML, and these pages are thousands of near-identical repeated strings, which is
exactly what brotli eats. Measured after the split: `/expedition/recipes` is **743 KB raw but 28 KB
brotli**, next to `/items/bow` at 140 KB / 16 KB. So "the worst page on the site by 4×" was true of the
raw file and NOT of what a reader downloads. The split is still worth it for the reasons that survive:
the recipe deck no longer rides along on the three sibling pages, and the client parses ~3 KB of JSON to
show the areas table instead of 104 KB. **Measure brotli before calling a prerendered page heavy.**

**DONE — the shared infrastructure**, extracted from the temple's one-off versions so a third copy
couldn't re-create the drift:
- `endgame/mechanic-nav.ts` — `MechanicNav`/`MechanicLink` + **all four navs in one file** (TEMPLE_NAV,
  EXPEDITION_NAV, SEKHEMAS_NAV, CHAOS_NAV), so an inconsistency is visible side by side.
- `endgame/mechanic-sidebar.ts` — data-driven rail (`[nav]` input). ⚠️ Data-driven rather than one
  component per mechanic **because the rail renders TWICE per page** (sidebar slot + mobile nav opener),
  so it cannot be content-projected.
- `endgame/mechanic-shell.ts` — `[nav] heading blurb backLabel backLink` + `<ng-content>`.
- `temple-shell.ts` / `temple-sidebar.ts` DELETED; all 6 temple pages now use `MechanicShell` + TEMPLE_NAV.

**DONE — Chaos.** `/chaos` (overview: run length, round objectives, wagers) + `/chaos/modifiers` (the 51
in 32 tier ladders). Slice split `ultimatum.json` → `chaos/index.json` + `chaos/modifiers.json` (the
modifiers were 25 of 27 KB). `TrialsService` kept (both mechanics ARE trials) but gained
`loadChaosModifiers()` + `chaosModsLoaded`. Old `chaos-page.*` deleted. Redirect `/endgame/chaos` →
`/chaos` in place. Page weight 149 KB → **53 + 141 KB**, verified prerendered with correct rail lighting.

**DONE — Sekhemas.** `sanctum.json` (45 KB) → `sekhemas/{index,effects,rooms,merchant}.json`
(3.4 / 37 / 3.6 / 2.3 KB). Pages `/sekhemas` (4 floors + 3 Resolve defences) + `/sekhemas/effects` (the
90-entry deck, 36 of the 45 KB) + `/sekhemas/rooms` (6 encounter + 15 award) + `/sekhemas/merchant`
(shrines + relic shop, together because neither is a page's worth alone). `TrialsService` gained one
`loaded` flag and one loader per slice over a shared generic body. `sekhemas-page.*` deleted.

**DONE — Expedition.** `expedition.json` (104 KB) → `expedition/{index,runes,recipes,areas}.json`.
Pages `/expedition` (overview) + `/expedition/runes` (34) + `/expedition/recipes` (321) +
`/expedition/areas` (15 + relics + the 12 excavation rooms). Two things worth knowing:
- **The overview is NEW content**, not a reshuffle. The `Expedition2*` tables hold entities, not rules —
  nothing in them says a recipe's wave count is one less than its slot count. That is in `KeywordPopups`,
  the same source the temple overview uses. Built in **copy-catalog** (not the resolver, which needs the
  extracted tables) from the six curated ids `ContainsExpedition`, `ContainsExpedition2`,
  `ExpeditionSentinel`, `Expedition2PowerRune`, `RemnantBonusReward`, `GrandExpedition`.
  ⚠️ **`Remnant` is a FALSE FRIEND** — it defines the ground remnants player SKILLS leave behind
  ("walking over a Remnant collects it"), nothing to do with Expedition. Matching `/remnant/i` puts it on
  the page. Curate by id.
- **`recipes.json` carries its own `runeIndex`** ({id,name,art} × 34, 3.5 KB). A recipe stores only rune
  ids and every cost cell renders a name + icon, so the lookup is mandatory — and ids/names genuinely
  diverge (`Gasp` is the "Volcanic Rune"). Cheaper than making the page load the full 10 KB rune list.

**`endgame-sidebar.ts` DELETED** and `/endgame` repointed to `/expedition`. Five `/endgame/*` redirects
remain; see [flat-feature-routes](flat-feature-routes.md).

## Cross-cutting things this migration settled

- **⚠️ Don't tone a `mech-card` with a `border-<colour>` class.** Both are single-class selectors, so
  which wins is decided by Tailwind's emission order, not by attribute order — a coin flip. `mech-card`'s
  border is now `var(--mech-card-border, …)`; bind `[style.--mech-card-border]` (an inline custom
  property always wins). The Sekhemas deck tones boon/affliction/pledge this way, via `color-mix` to keep
  the old `/50` alpha.
- **`mech-icon-plate` was needed again, exactly as predicted.** Every Sanctum glyph is near-black
  (rgb mean 39–69, measured) — boon/curse icons, Resolve defences, award-room icons, floor boss icons.
  Expedition is the exception that proves it: the game ships its OWN bronze rune-slot medallion
  (`remnant/runebgregular.webp`), so the runes page uses that instead of the generic plate.
- `mech-grid-tight` is no longer unused (Chaos objectives, Sekhemas encounter rooms).

## Also: the template whitespace traps

Building these pages hit both of them three times — see [angular-template-whitespace-traps](angular-template-whitespace-traps.md).

Related: [atziris-temple-feature](atziris-temple-feature.md), [flat-feature-routes](flat-feature-routes.md), [site-look-and-feel-revamp](site-look-and-feel-revamp.md),
[ui-container-grid-preference](ui-container-grid-preference.md), [angular-template-whitespace-traps](angular-template-whitespace-traps.md).

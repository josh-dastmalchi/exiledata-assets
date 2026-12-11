---
description: "The /classes guide section — per-ascendancy read-only tree + node list; build layout + follow-ups"
type: project
updated: 2026-12-11
---

# Classes guide section

`/classes` (+ `/classes/:ascendancy`) under the Guide nav: a sidebar of classes → ascendancies, and
per-ascendancy pages showing the ascendancy's slice of the passive tree read-only + a card list of
every node (icon + description). **SHIPPED 2026-07-22** — exiledata-ui `086ad94` + polish `1431ef3`
pushed to main (Cloudflare Workers Builds); assets `6914e84` (35 class/ascendancy icon webps) pushed
+ deployed to the `exiledata-assets` Pages project. (Spans exiledata-ui + extraction + assets.) Files:

- `exiledata-ui/src/app/features/classes/` — `classes-page.ts/.html` (shell + sidebar, copies the
  guide-page custom-sidebar pattern), `ascendancy-detail.ts` (browser-only: **static SVG** tree +
  node list + hover tooltip), `class-slug.ts` (ascendancySlug).
- `exiledata-ui/src/app/features/skill-tree/tree-scene.service.ts` — browser-only cached loader of the
  raw tree export + atlases (used only for geometry + atlas crop metadata).
- **The ascendancy tree is a STATIC SVG, not Pixi** (rewritten after the Pixi `ascendancyOnly` hack
  caused pan/overflow bugs — a static tooltip view doesn't need WebGL). ascendancy-detail builds the
  tree-core scene, filters to the ascendancy, sets the SVG `viewBox` to the node bounds (auto-fits,
  no pan), draws edges as `<path>` and node icon/frame as nested-`<svg viewBox>` atlas crops from
  skills.webp/frame.webp (deployed, so it renders in local dev). `/classes` no longer loads Pixi at
  all. `tree-view/tree-view.ts` was reverted to its original interactive-planner-only state.
- Routes in `app.routes.ts` + prerender params in `app.routes.server.ts` (per-ascendancy, from
  index.json). Guide nav entry in `browse-shell.ts` (now the "Classes" entry of the Character group in
  `NAV_MENUS`, `ui/site-nav.ts`).

Ascendancy flavour banner + disc centring — RESOLVED MODEL (2026-07-22): rendered from RAW export
fields (`flavourText`/`flavourTextColour`/`flavourTextSize`/`flavourTextRect`) that tree-core drops —
surfaced via `TreeSceneService.ascendancyFlavour` (parses raw.classes[].ascendancies[]). Drawn as native
SVG `<text>`+`<tspan>` in ascendancy-detail's `flavour` computed. Two coordinate facts, both verified
against the built scene:

1. **DISC CENTRE = `worldAnchor`, matching the Pixi renderer (NOT the node group centre).** I chased a
   group-centre theory (nodes orbit `data.groups[gid]`, outermost node ~1320u out, disc r=1500) but the
   USER is authoritative: the Pixi `/passives/tree` disc "draws the nodes appropriately on the background,"
   and `tree-view.buildAscendancyDisc` centres the bg on `worldAnchor` (`atlasSprite(..., disc.size.width*2)`
   = 3000 world) with nodes at RAW positions. So the SVG disc bg + flavour anchor on `worldAnchor` too.
   `worldAnchor` sits 388–493u off the orbit centre in a DIFFERENT direction per class (below for Huntress,
   above for Sorceress) — so a group-centre "fix" moves the disc the wrong way for half the classes and
   breaks them (Disciple of Varashta). DON'T re-derive this; match Pixi.
   The REAL framing bug was the viewBox: a fixed `worldAnchor ± size` box CLIPPED the outer nodes (they
   reach ~1800u from worldAnchor). FIX: viewBox = union bbox of the disc rect AND every node frame + ~40u
   margin (the `viewBox` computed). No pan (static).
2. **Flavour rect/size are in the disc's NATIVE image space (1500²), origin at disc centre = `worldAnchor`**
   (rect.x=0=centred). native→world = `(size.width*2)/1500` = ×2, applied to BOTH position (rect×2) and font.
   The exact `flavourTextRect` lands the banner OPPOSITE the start node — verified across all 23 ascendancies:
   bottom-of-tree classes (Huntress/Ranger/Warrior/Merc) have rect.y<0 → banner at TOP; top-of-tree classes
   (Sorceress/Witch/Monk) have rect.y>0 → banner at BOTTOM. **User chose DATA-FAITHFUL** (2026-07-22): render
   each banner exactly where GGG puts it, do NOT normalise all to the top. The authored `flavourTextSize`
   (135) reads large vs in-game, so ONE global `FLAVOUR_SCALE` (≈0.28, whole-banner scale, user-endorsed —
   NOT per-element fudge) → ~75 world. Wrap to `flavourTextRect.width`×2 (world) with `GLYPH_EM`≈0.54 (tuned
   so Spirit Walker breaks "…enact the" / "Spirit's will."). Knobs at top of ascendancy-detail.ts:
   DISC_NATIVE_SIZE=1500, GLYPH_EM, FLAVOUR_SCALE.
   **ANCHOR SIDE (confirmed vs in-game Gemling shot 2026-07-22):** `flavourTextRect.y` marks the banner's
   OUTER edge (the side toward the disc rim). Gemling `y=-600`×2 → text TOP ~10% down the disc = matches
   in-game. So `y<0` → `y` is the text TOP, lines flow DOWN; `y>0` (Sorceress/Witch/Monk) → `y` is the text
   BOTTOM, lines flow UP. Anchoring the top on a `y>0` banner spills it off the bottom (the bug the user
   caught). firstBaseline: `y<0 ? anchorY+size : anchorY - size*0.2 - (nLines-1)*lineHeight`.

Key decisions: node list = EVERY node from the same tree-data.json scene (browser-only, matches the
visual), not the notables-only nodes.json. Tree data is the 0.5.2 GGG export (current; trees don't
change mid-major). (Update 2026-12-11: now the 1.0.0 export, vendored 2026-12-10 in assets `06a09cb`;
/classes reads the `ascendancy-tree-data.json` slice, see below.) Sidebar taxonomy from `skilltree/index.json` (guarantees renderable in the visual).
Class/ascendancy icons: see [class-ascendancy-icons](class-ascendancy-icons.md).

FOLLOW-UP — DONE 2026-07-23 (data-derived ASCENDANCY CHANGES): built the geometry-free ascendancy diff
from `PassiveSkills`(Ascendancy!=null) + `Ascendancy` + `Characters` dat tables (present in ALL 20
snapshots 0.1.0→0.5.4c, unlike the 0.5-only tree export). See [patch-diff-feature](patch-diff-feature.md) "Ascendancies
section". It REPLACED the curated Spirit Walker/Martial Artist overlay in [home-since-major-rollup](home-since-major-rollup.md)
(now data-derived + linked), added an `Ascendancies` section to /changes, and dropped an
`<app-entity-history>` "Patch history" block onto /classes/:ascendancy. SHIPPED 2026-07-23 (ext 9bd880c,
ui d44e922). Still open: passive NODES have no detail page yet (a future /passives node page would let
/classes node titles link out); and /classes loads the full 5.2MB tree-data.json to render ~8 nodes
(pre-slice follow-up — see [ascendancy-diff-feature](ascendancy-diff-feature.md)).
Update 2026-12-11: both closed. The tree-data slice shipped 2026-07-23 (assets `cff2687`, ui `030d016`,
~5.1 MB to 0.37 MB). Notable and keystone detail pages shipped 2026-08-13 (`/passives/notables/:slug`,
`/passives/keystones/:slug`), but for BASE-TREE nodes only, so ascendancy node titles on /classes still
have nothing to link to.

FOLLOW-UP — ALTERNATE ASCENDANCIES (parked 2026-07-22): Abyssal Lich (Witch3b) and other "alternate"
ascendancies (Pathfinder alternates, per-class node swaps) render EMPTY. Root cause is the LIBRARY, not
our code: `@poe2-toolkit/tree-core`'s `normalizeGggTree` reads the raw `skillOverrides` table but
DELIBERATELY keeps only the `generic_attribute` (Str/Dex/Int) overrides and filters out the
alternate-ascendancy/node-swap ones (see its own comment in
`C:\dev\poe2-toolkit\packages\poe2-tree-core\src\ggg\normalize.ts` ~line 314). The raw tree-data.json
DOES contain Abyssal Lich (classes[].ascendancies Witch3b + its nodes in `skillOverrides`, e.g. "Rupture
the Flesh"). We OWN the lib source (sibling monorepo `C:\dev\poe2-toolkit`, MIT, workspace
`packages/poe2-tree-core`; UI depends on npm ^0.4.3) — so the fix belongs in the library normalizer
(applies to both the SVG /classes view and the Pixi /passives/tree planner). For now /classes shows a
graceful "Not Yet Supported" message; the other 22 ascendancies work. Don't reverse-engineer overrides
in the app layer — fix the normalizer. **PLANNED: open a PR to poe2-tree-core (sibling repo) adding
alternate-ascendancy support** (apply the `skillOverrides` for Witch3b-style variants onto their base
layout in `normalizeGggTree`), then bump the UI's `@poe2-toolkit/tree-core` dep.

Update 2026-12-11: the library PR did not happen; the fix landed in the APP layer instead (ui `edf0822`,
2026-11-13, "1.0 prep"), against the advice above. `features/skill-tree/override-nodes.ts`
(`withOverrideNodes`) merges the `skillOverrides` targets position-free, and an ascendancy that REPLACES
another (Abyssal Lich on the Lich's disc) now plays on the replaced one's nodes in both /classes and the
planner. The file says it becomes a no-op once tree-core handles it. The UI is on tree-core `^3.1.1`.
**Decision 2026-12-11 (user): keep fixing these in the app** and look for the real fix at each update; the
"fix the normalizer / open a PR" plan above is retired. The live list is [app-side-upstream-fixes](app-side-upstream-fixes.md).
"Not Yet Supported" still exists as the fallback in `ascendancy-detail.ts`; whether any ascendancy still
hits it with the 1.0.0 export was not checked.

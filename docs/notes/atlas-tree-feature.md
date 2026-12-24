---
description: "/atlas/tree — the 573-node atlas PASSIVE tree through the same tree-core + Pixi view as /passives/tree. SHIPPED 2026-08-02 (assets fdbc2a2+af7030e, ext 4cd9de7, ui 2aaf0fc). Sub-trees are framing buttons, not separate data. Reusing the renderer needed only 2 changes; the work was the .psg geometry. Also holds the hard-won sprite lessons: draw-size-derived caps, content-hashed sheets, per-tree bundle frames, and THREE separate causes of header seams."
type: project
updated: 2026-12-24
---

# Atlas tree feature

Built 2026-08-01 after [psg-tree-graphs](psg-tree-graphs.md) established the atlas graph was live and reachable. User's
ask: *"let's try building the atlas tree viewer in the same way we draw the passive tree"* — so the
point was reuse, and reuse is what happened.

## What shipped

`/atlas/tree` — full-viewport WebGL canvas, `RenderMode.Client`, opened in a new tab from the Atlas
rail (same treatment as `/passives/tree`, which wants the whole viewport and so has no rail of its own).
Read-only: pan/zoom, hover tooltips with rendered effect lines + flavour, search highlight, and a
per-sub-tree framing button row.

**573 nodes** (44 keystones, 223 notables, 38 mastery patterns), 253 groups, 112 arc + 472 line edges,
7 roots. Sub-trees: Generic 375, Ritual 35, Incursion 37, Abyss 36, Breach 33, Delirium 32,
Expedition 25.

**No allocation, deliberately.** The atlas point budget comes from completing mechanic content, not
from levelling, so a planner would be inventing a rule the dat doesn't state.

## Reusing the renderer cost TWO changes, both in tree-view.ts

That's the headline: `buildScene`, orbit/arc projection, node sizing, connections, viewport, hit-testing
and the whole Pixi draw layer took the atlas graph unmodified. The only edits:

1. **`buildCentre` returns early when `scene.centre.classes` is empty.** The atlas tree has no classes,
   so the vector hub fallback would stroke zero-radius rings and drop a stray dot at the world origin —
   which on this tree isn't even inside the tree.
2. **`fullBuild` fits `mainBounds` instead of calling `centreViewport` for a hubless tree.**
   `centreViewport` frames a 2000-unit window around the origin; the atlas tree spans ~11,000 × ~11,700
   with the origin off in a corner, so it opened on empty space.

⚠️ **`TreeData` is class-centric and that's the whole structural difference.** `classes: []`,
`constants.centreInnerRadius: 0`. Per-node extras (`subTree`, `flavourText`, `isRoot`) ride along on the
node objects — inert to tree-core.

## ⭐ CHOICE (multi-selection) NODES — 44 families / 142 options, and they were MISSING entirely

Found 2026-08-01 when the user sent the in-game tooltip for **`Craftsman's Creed`**
(`AtlasStrongboxNotable10`). A choice node is one placed node offering mutually-exclusive outcomes; the
parent's own stat line is the general statement and the options carry the real text:

> parent: "Allows Blacksmith's, Armourer's and Basic Strongboxes to roll Prefix Modifiers that cause
> dropped items to require particular Attributes"
> `…10a`–`…10d`: "…require **Strength** if possible" / Dexterity / Intelligence / (no stats at all)

The page had been rendering only the parent line — which reads as a complete but oddly vague effect, so
nothing looked broken. Now extracted by the shared **`passive-choices.ts`** (also used by
[breach-skill-tree](breach-skill-tree.md)).

⚠️ **THERE IS NO MARKER COLUMN, and I verified that properly instead of assuming one:**
- **`IsMultipleChoice` is set on only 11 rows** — 5 ascendancy notables plus 6 atlas "*<X> Type Selector*"
  nodes — and **none of the 11 is placed in either graph**. The Selectors look like `AtlasClassPassives`
  master-tab content (the parked "Atlas v2" job), not tree nodes.
- `IsMultipleChoiceOption` is equally narrow (36 rows).
- **`UnlockedBy` (200 rows) contains no `Atlas*` or `BrequelTree*` row at all** — it carries character-tree
  prerequisites and ascendancy links.
So the only signal is the Id convention + placement: **parent placed, options unplaced with the parent's
Id plus one letter**. Strip trailing `_` first (GGG dedup noise). Option counts per family run 2–8.
⚠️ An option can legitimately have **no stats** ("Starkness of Heart" = the opt-out); render its NAME.
⚠️ Atlas choice parents are **`IsKeystone`** (notable=false); Genesis parents are the opposite
(`IsNotable`, keystone=false). Don't infer one tree's shape from the other.

## Other columns that were being ignored (all now in config.json)

- **`Requirement` -> ClientStrings: a progression gate on 323 placed atlas nodes**, shown nowhere until
  now: "Requires completing the Burning Monolith" (139), "Requires completing the Eastern or Western
  Gateway" (143), "Requires defeating Vruun", … Now on each node as `requirement`.
- ⚠️ **`Stat6Value` / `Stat7Value` existed and were unread, and truncating produced GIBBERISH rather than
  a missing line.** `AscendancyMonk1Notable6` has 7 stats and rendered as three fragments — *"100%
  Surpassing chance per enemy Power to gain"* / *"Mountain's Teachings on Immobilising an enemy if"* /
  *"you have the Way of the Mountain Ascendancy Passive Skill"* — because a multi-stat template consumed
  placeholders never supplied. With 6–7 read it is two clean sentences. This affected **/classes and
  /passives**, not just the new trees. Every passive resolver walks `Stats.length` and reads
  `Stat${j+1}Value` dynamically, so adding the columns to config fixed them all with no code change.
  **Verified no row exceeds 7 stats**, so coverage is now complete.
- **`NodeFrameArt`** — a per-node frame override (unused by any placed node today).

## ⭐ "Applies to Level 70+/75+ Areas" is DERIVED FROM THE REQUIREMENT — resolved

The game prints this line on many atlas nodes (template `AtlasPassiveAreaRequirements` = "Applies
to<rgb(219,217,206)>{{ Level {0}+}} Areas"), and **no column holds the number** — I looked at every
non-null field on `Corrupted Mutations` and it has nothing but its `Requirement`.

**The user worked it out: the level follows from WHICH requirement the node carries**, and the two
dominant requirements are the waystone tier-band gates. Corroborated from data — `BaseItemTypes`
waystone drop levels run **Tier 6 = 70** and **Tier 11 = 75** exactly:

| `Requirement` (ClientStrings Id) | unlocks | area level | placed nodes |
|---|---|---|---|
| `AtlasPassiveEndgameYellowFortressMapsAccessible` ("Eastern or Western Gateway") | yellow maps, Tier 6+ | **70** | 143 |
| `AtlasPassiveFinalPinnacleBossKilled` ("Burning Monolith") | red maps, Tier 11+ | **75** | 121 |

The Burning Monolith is itself a **level 74** area — the top of the yellow band, exactly where the gate
boss for red maps sits. The remaining **59** requirement-carrying nodes are CONTENT gates (Atziri, Vruun,
the pinnacle bosses) and correctly get no level line. Shipped as `appliesToAreaLevel`, keyed on the
ClientStrings **Id** — never the Text, which is localised.
⚠️ **This is a DERIVATION with a 2-entry curated map**, not stored data. If GGG adds a tier band the map
needs a new entry; the giveaway would be a node showing a bare requirement where the game shows a level.
⚠️ **The game shows the level line INSTEAD of the requirement text** (the screenshot proves it: Corrupted
Mutations shows only "Applies to Level 75+ Areas"), so the UI prefers it. Both fields ship.

## The in-game tooltip — BUILT 2026-08-01

The user's screenshots: an **item-style tooltip**, partially transparent, with an ornate **header bar** and
a centred title, then an optional small-caps gold qualifier line, then the stat lines.
- Title for a choice node is **`<parent name>: <selected option name>`** — the option's raw dat `Name` is
  already exactly that, which is why the resolver strips the `"<parent>: "` prefix for the option list.
- **`PassiveSkillMultiSelectionNodePopupDescription`** = *"Selected option can be reallocated at any
  time"*, with the options as a NUMBERED list (selected one highlighted). We are read-only, so there is no
  selection to show — list the options.
- ⚠️ **The `Header` column is a PREFIX, not a file**: GGG 3-slices it into `…HeaderLeft` /
  `…HeaderMiddle` / `…HeaderRight`, each **72×88** (Breach: 112/72/112 × 96), under
  `art/textures/interface/2d/2dart/uiimages/ingame/` (a `4k/` set also exists). The bare path resolves to
  nothing, which is why a first look said "not in the bundle". Left cap + stretched middle + right cap —
  and [ingame-item-frame](ingame-item-frame.md) already does 3-slice header art for item tooltips, so reuse that idea.
- The area-level line is derived — see the section above.

`PsgTreePage` now renders it: a 3-slice header bar with the title centred, then the gold small-caps
qualifier (level line, else the requirement), then the effect lines, then for a choice node the
"reallocated at any time" italic and a NUMBERED option list. Semi-transparent (`bg-black/72`) as in game.
All text is **Fontin** — `font-mod-regular` for the title/body/options, `font-mod` (Fontin SmallCaps) for
the qualifier, which is what gives it the in-game small-caps look **without** a `uppercase` class. The
header files are content-hashed like the sheet and listed under `headers` in the manifest, so a repack
can't skew against a cached bar.

⚠️ **SEAMS BETWEEN THE SEGMENTS — two independent causes, both hit (user: "the header slices have some
lines between segments… sometimes the pieces had transparent pixels").**
1. **Every slice ships fully-transparent columns on its RIGHT edge** — 1 on each atlas piece, 3 on each
   Breach piece (measured: `edgeAlpha last=0` on all 12). Butted together, each join is a transparent gap
   = a visible line. **Now trimmed at extraction** (`trimClearColumns`, logged), so 72→71 and 112→109.
   Columns only, never rows: the bar doesn't tile vertically and trimming rows would misalign the slices.
2. **My own fractional scaling.** The middle slice is **not uniform across x** (measured), so it must TILE,
   not stretch — and a scaled tile lands on fractional pixels, so `repeat-x` accumulates rounding error
   into seams of its own.

⚠️ **THE FIX FOR (2) WENT THROUGH A WRONG ANSWER FIRST.** Drawing at the art's native size does kill the
seams, but the user immediately caught both consequences: *"the header became considerably taller now, and
there seems to be a slight height difference between the breach section headers and the atlas keystone
section headers"* — the raw bars are **88px (atlas) and 96px (Breach)**, which is far too tall for a
tooltip and visibly inconsistent between trees. Three constraints, all real:
  * seam-free tiling wants an **integer tile width** (⇒ browser scale 1);
  * a tooltip wants a **short bar**, the **same** on every tree;
  * a 2× display wants **2× the display height** in stored pixels.
Resolved by normalising in the EXTRACTOR, not in CSS: each slice is resized to **2 × 44 = 88px tall with an
EVEN width**, and the manifest publishes the **display** size (half). The UI binds
`background-size: auto <bar.h>px`, so every slice halves to whole pixels — atlas **36/36/36 × 44**, Breach
**50/33/50 × 44**. Integer tile, one height everywhere, native pixels at DPR 2. Verified by decoding the
shipped files: all six stored dimensions are exactly 2× the published display size.
**Lesson: when three constraints fight over pixel sizes, settle it once at asset-build time; CSS scaling
can only satisfy two of them.**
3. ⚠️ **NOT EVERY MIDDLE SLICE TILES — and exactly one doesn't.** After (1) and (2) the user reported a
   line still showing, and corrected me twice on which bar: it is the **ATLAS KEYSTONE**, and only that
   one. Measuring settled it — compare the wrap seam (first vs last column) against the detail already
   inside the slice (worst adjacent-column change); a seam no worse than the internal variation is
   invisible, a seam much worse reads as a hard line:

   | middle | wrap | inner | |
   |---|---|---|---|
   | atlas normal | 1.49 | 1.76 | tiles |
   | atlas notable | 1.82 | 2.31 | tiles |
   | **atlas keystone** | **4.73** | 3.10 | **SEAMS** |
   | breach (all 3 kinds) | 1.51 | 1.73 | tiles |

   So the extractor now **measures each middle on the trimmed source** (before resampling can blur the
   edges) and publishes `repeat: 'tile' | 'stretch'` per kind; the UI honours it. Atlas keystone stretches,
   everything else tiles. Don't hardcode either mode — the art decides.

⚠️ **The bar is THREE GRID CELLS, not three stacked backgrounds.** Stacked backgrounds tile from the
element's left edge, so the filler's phase is only correct where the cap width happens to be a whole number
of tiles (it is on the atlas — cap 36, tile 36 — and is not on Breach — cap 50, tile 33). Giving each cap
its own cell makes the filler start exactly where the cap ends, by construction. I chased that phase theory
first and it was NOT the reported bug; the measurement above was.

**Lessons: before butting sprite slices together, measure the edge alpha, keep the scale at 1, and test
whether the filler actually wraps. And when a user says which element is wrong, believe them over your own
read of the screenshot — I twice diagnosed the wrong bar.**

⚠️ **NO BACKTICKS IN AN INLINE `template:` — I hit this again.** A backtick inside an HTML comment in the
template literal ends the template; the error surfaces as `SyntaxError: ',' expected` / "@Component
argument must be an object literal" pointing at a comment line. Already recorded once (footer work,
[pending-work](pending-work.md)) and repeated here. `npm run check` catches it.

## ⭐ BACKDROPS + the undrawn start nodes (2026-08-01)

**Painted backdrops.** Both trees have a screen backdrop and the atlas additionally has one per mechanic
sub-tree. ⚠️ **The backdrop path is NOT in the dat** — `PassiveSkillTreeUIArt` has per-GROUP backgrounds
and a Glow but nothing for the screen, so these two are curated constants found by walking the bundle path
index. The per-SUB-TREE art IS in the dat (`AtlasPassiveSkillSubTrees.UI_Background`) and is read.

| art | native | note |
|---|---|---|
| `AtlasScreen/AtlasPassiveBackground` | 4096×3952 | atlas backdrop |
| `BreachLeague/BreachTreePassiveBackground` | **9960×8728** | the Genesis backdrop — it is a painting of a TREE, as the user said, and its aspect (1.141) nearly matches the tree's world span 9157×8419 (1.088) |
| `AtlasScreen/PrecursorTheme/<Mechanic>SubTreeBG` | 600² | what the dat references |
| `AtlasScreen/<mechanic>subtreebg` | 1572×1596 | ⚠️ the SAME names at 2.6× the resolution, not referenced by the dat — likely an older theme. Try these if the 600² ones look soft |

Capped at 2048 on the long side (`MAX_BACKDROP`): atlas 2048×1976, Genesis 2048×1795, sub-trees kept at
600². Total 363 KB Genesis / 564 KB atlas. Loaded AFTER the tree renders and failure-tolerant — they are
decoration, so they must never delay or break the graph.

Rendered by a new `bgLayer` (first child of `world`, so furthest back) fed by a new **`backgrounds` input**
on TreeView: `{id, image, rect, alpha}` in WORLD coordinates, scaled to **cover** the rect with aspect
preserved (crop, never squash — a stretched painting looks broken where a cropped one doesn't). Rebuilt only
when the id set changes, since the textures are large. Default `[]`, so /passives/tree is untouched.
Alpha 0.55 for the main backdrop / 0.7 per sub-tree: unallocated icons already draw at half brightness and
stop reading against a full-strength painting.

**⚠️ The Genesis start nodes must not be drawn.** User: *"in the real game, the start node is the wombgift
slot — if a start node is even drawn, it must be invisible or behind that slot"*. Measured: the 5 roots are
**400–610 world units away** from their Womb (not co-located), carry no icon and no stats, and each connects
to nothing but its Womb — so they were rendering as five empty frames floating beside the tree. They are
genuinely in the `.psg`, so the resolver **keeps** them and flags `isHidden`; `PsgTreePage` strips hidden
nodes **and their connections** before `buildScene` (a surviving edge to a removed node would make tree-core
place a connection to nothing). Sub-tree framing bounds now cover only what is drawn, and are padded to a
**900-unit minimum** — the unfinished Breachstone Womb has ONE visible node and a zero-size rect gives the
viewport nothing to fit.
⚠️ **The atlas roots are different — they ARE drawn** (`StartingPoint<Mechanic>Active` art). Don't
generalise "roots are hidden" across trees.

## Data facts worth keeping

- **`AtlasPassiveSkillSubTrees` is exactly 6: Breach, Expedition, Delirium, Ritual, Abyss, Incursion**,
  and the graph's mechanic clusters match them one-for-one with 7 roots = trunk + 6. Two independent
  sources agreeing is what confirmed the graph is live PoE2 content, not a PoE1 leftover.
- **Stat rendering is total: 529 of 529 nodes with stats render.** The atlas templates come from
  `atlas_stat_descriptions`, which `resolve:stats` already reads — nothing extra was needed.
- **`IsJustIcon` marks the 38 `AtlasGenericMastery*` rows** — unnamed, statless, edgeless, and their
  icon is a large group-background pattern. Mapped to `isMastery` + `activeEffectImage` so tree-core
  emits them as background effects rather than nameless dots. (PoB calls this `isOnlyImage`.)
- **The 7 `Atlas<SubTree>Start` roots carry no `Name`** — labelled from their sub-tree so a hover reads
  "Breach" and not blank.
- ⚠️ **`AtlasAbyssNotable6` is placed TWICE** (groups 127 and 130, both isolated, orbit 0, no edges).
  `TreeData.nodes` is keyed by skill id and can't hold both; the resolver keeps the first and **names
  the duplicate in its log** — if a patch ever duplicates a *connected* node, silently dropping it
  would sever a branch.
- **`AtlasClassPassives` (36 keystones in the Doryani / Hilda / Jado master tabs) is NOT in this graph.**
  It's a separate tabbed panel, the old "Atlas v2" task, BUILT 2026-08-02 as `/atlas/masters` (ui
  `c801f9e`; see [atlas-feature](atlas-feature.md)). Don't conflate them.

## ⭐ The page is now SHARED — `features/skill-tree/psg-tree-page.ts`

When [breach-skill-tree](breach-skill-tree.md) landed 2026-08-01 the second `.psg` tree would have been a ~95% copy of
`atlas-tree-page.ts`, so the page was extracted into **`PsgTreePage`** (inputs: `treeUrl`, `spriteDir`,
`treeName`, `backLink`, `backLabel`). `atlas-tree-page.ts` and `genesis-tree-page.ts` are now ~30-line
wrappers that only set those five inputs and their page title. Everything structural — tooltip anchoring
+ edge flipping, the touch toggle, search highlighting (including inside `choices`), sub-tree framing —
lives in one place.
Update 2026-12-11: `PsgTreePage` was renamed **`TreeShell`** (`features/skill-tree/tree-shell.ts`, ui
`2d88a0e`, 2026-08-05); read every `PsgTreePage` in this note as `TreeShell`. It also gained two things the atlas tree alone didn't need: rendering a node's
`choices` under "Choose one", and disabling the framing button for a sub-tree with **no bounds** (the
Genesis Tree's empty Breachstone Womb).

Likewise `extract-atlas-tree-art.ts` became **`extract-tree-art.ts <tree>`**, driven by
`../data/<tree>.json`. It now also narrows the sheet to the widest shelf actually used, which took the
atlas sheet 1024 → 964 px wide at the same 367 KB (a 9-sprite tree would otherwise pad a 1024 sheet).

## Verification without eyes on the canvas

A WebGL page can't be asserted in vitest, so the check was a headless dry-run: fetch the same three
files the page fetches, run the same `buildScene`, then resolve **every sprite key the Pixi view would
ask for** through the merged manifest. Result: **0 missing keys**, 0 malformed arcs, 0 non-finite
coordinates, worst arc endpoint-to-circle error 0.016 units, and **535/573 nodes reachable from the 7
roots with 0 non-mastery orphans** — that last one is what proves the edges parsed correctly. Worth
repeating for the Genesis tree.

## Files

- ext: `psg.ts` + `psg.test.ts` (14 tests), `resolve-atlas-tree.ts` → `data/atlas-tree.json` (345 KB),
  `extract-tree-art.ts atlas-tree` → the packed sheet, `+6 PassiveSkills columns` and
  `AtlasPassiveSkillSubTrees` in config.json, `resolve:atlas-tree` in the `resolve` chain, sync:ui entry.
- assets: `atlas-tree/{icons.<hash>.webp, manifest.json}` — 126 icons + 6 own frames, **755 KB**. Every icon is registered
  under **all four** key prefixes (`normalActive:` / `notableActive:` / `keystoneActive:` /
  `masteryEffectActive:`) so `sprite-keys.ts` is reused unchanged.

  ⚠️ **THE SPRITE CAP: I GOT THIS WRONG ONCE, AND IT WAS VISIBLE.** The first version used a flat
  `MAX_ICON = 72`, justified with "the biggest a node icon is ever drawn at is 164 world units (a
  keystone)". **164 is a keystone's OVERLAY FRAME** — which comes from GGG's vendored `skilltree/`
  sheet, not from ours. A keystone's *icon* is 82. So 72 was below the draw size of a keystone icon at
  1:1 zoom before any device-pixel scaling, and the user spotted the result on /breach/tree ("the nodes
  seem to render at a lower quality than I'd expect"). The cap is now derived per sprite from
  tree-core's `nodeTargetSize().icon` — **normal 37 · notable 54 · keystone 82 · jewel 80 · mastery
  380** world units — times `PIXEL_RATIO = 2` (crisp on a 2× display at 1:1 zoom), with a `MAX_SPRITE =
  256` ceiling so a mastery can't demand 760², and **downscale only** (upscaling a 64² source invents
  nothing). One icon shared by several kinds takes the LARGEST consumer's cap.
  Cost: atlas 367 → **693 KB**; Genesis 22 → **37 KB**. Worth it — the atlas page is a dedicated
  full-viewport canvas, and the masteries (38 sprites at the 256 ceiling) are most of the atlas total, so
  lowering `MAX_SPRITE` is the knob if it ever needs clawing back (they draw at 0.15 alpha, where
  resolution matters least).
  **Lesson: before capping a texture, check the size the RENDERER draws it at, and don't confuse the
  icon with the frame around it.**

  ⚠️⚠️ **AND THE SHEET FILENAME MUST BE CONTENT-HASHED — repacking it at a stable path CORRUPTS the
  render for a year.** `exiledata-assets/_headers` serves `/*.webp` as `max-age=31536000, immutable`,
  while `manifest.json` is served `max-age=0, must-revalidate`. So at a fixed `icons.webp` the two files
  **skew**: the browser takes the fresh rects and keeps last year's sheet — and `immutable` means it
  won't revalidate even on a hard reload, so the corruption sticks. **Symptom (user, 2026-08-01, on
  /breach/tree): "a low quality border with two different square icons inside"** — the new 164²
  MasteryBlank rect sampled from the stale 636×76 sheet spans two of its sprites. The files on disk were
  perfectly consistent; only the browser's pair was mismatched. Fixed by emitting
  **`icons.<contenthash8>.webp`** plus a top-level **`atlases: { icons: '<file>' }`** in the manifest,
  deleting superseded sheets, and having `PsgTreePage` read the filename from the manifest
  (`?? 'icons.webp'` fallback). Now the image URL changes with its bytes, `immutable` is true instead of
  a lie, and a manifest can only be read against the sheet it was built with — the user's broken view
  self-heals on a plain reload.
  ✅ **The vendored `skilltree/` sheets are hashed too now (2026-08-02) — follow-up CLOSED.** All 13
  (`skills`, `frame`, `line`, `group-background`, `mastery-effect-active` + the 8 `background-<class>`)
  are emitted as `<id>.<hash8>.webp` with an `atlases` map in `manifest.json`, and the 13 unhashed files
  are deleted. Three consumers updated: `tree-scene.service.ts`, `passives-tree-page.ts` (both had to be
  **re-ordered — the manifest must land BEFORE the sheets it names**, so only the raw export can still be
  fetched in parallel with it) and `tree-scene`'s `atlasUrl()`/`ensureClassAtlas()`, which the `/classes`
  ascendancy node lists use for CSS-cropped icons. `PsgTreePage` already read `atlases`.
  ⚠️ **This cutover has an INVERTED deploy order — ship the UI BEFORE the assets repo.** See
  [local-dev-and-deploy](local-dev-and-deploy.md); the short version is that the new loaders fall back to `<id>.webp` so they work
  against either manifest, while the deployed UI hardcodes it and would 404 the moment those files vanish.
  **General rule: two files that must agree cannot be cached independently — version the one whose name
  the other carries.**
- ui: `features/endgame/atlas/atlas-tree-page.ts` (subfolder since 2026-09-05), the 2 tree-view.ts edits, `MechanicLink.newTab` +
  the divider branch in `mechanic-sidebar.ts`, route + `app.routes.server.ts` + `public/_redirects`
  (⚠️ a `RenderMode.Client` route needs BOTH), a copy-catalog block → `data/atlas-tree/tree.json`, and
  `/passives/tree` + `/atlas/tree` added to `gen-sitemap.mjs`'s `CSR_ROUTES` (both visual trees were
  absent from the sitemap entirely — see [nav-seo-crawlability](nav-seo-crawlability.md)).
  Update 2026-12-11: `mechanic-sidebar.ts` is now `ui/section-rail.ts` (ui `d4a4475`), and
  `gen-sitemap.mjs` has no `CSR_ROUTES` list any more: `csrRoutesFromRedirects()` derives the
  client-rendered routes from the `/index.csr 200` rules in `public/_redirects`.

## ⭐ EACH TREE NOW DRAWS ITS OWN FRAMES, FROM THE BUNDLE (2026-08-01)

The user reported it twice — *"the nodes seem to render at a lower quality than I'd expect"*, then *"the
borders on both the atlas and genesis trees still look low quality, even with caching off"*. The second
one was NOT the icon cap; it was the **overlay frames**, which come from the vendored `skilltree/` sheet,
a source I hadn't touched. Two faults at once:

1. **WRONG ART.** `PassiveSkillTrees` gives every tree its own `UIArt` row — **Default/Royale → 0
   `Character`, Atlas + EndgameMap → 4 `Atlas`, BrequelTree → 8 `BrequelSkillTree`** — resolving through
   `PassiveSkillTreeUIArt` → `PassiveSkillTreeNodeFrameArt` (`Normal`/`CanAllocate`/`Active`/`Mask`).
   Both new trees were drawing the CHARACTER tree's frames, because that's all GGG's web export ships.
2. **HALF RESOLUTION.** The export downsamples by exactly 2×: it gives **51²/76²/109×111** for frames
   drawn at **54/80/120** world units (tree-core's `nodeTargetSize().overlay`), i.e. pixel-exact at 1×
   and 2× upscaled on a 2× display. The BUNDLE has them at **104²/152×156/220×224**.

Fixed by packing each tree's own frames into its own sheet, which **overrides the vendored ones for
free** — the page merges `{...skilltreeFrames, ...ourFrames}` with ours last (verified: `PSSkillFrame`
92² for Genesis / 84² for atlas, `KeystoneFrameUnallocated` 157×240 / 220×224, all winning over the
vendored 51²/109×111). Cost: Genesis 37 → **93 KB**, atlas 693 → **755 KB**.

⚠️ **Frames are NOT all square, and the renderer assumed they were.** The Genesis Womb frame is
`BreachTreeInventorySlot1x1` at **240×368** — a Womb literally is a 1×1 item slot. `atlasSprite` and
`updateNode` both did `setSize(size, size)`, which squashed it; they now call a shared **`fitSprite`**
that scales the LONGER side to `size` and keeps the aspect. GGG's near-square export frames (109×111)
are why this was never exposed.

⚠️ **Mastery patterns** draw at 0.15 alpha because tree-core dims an unallocated cluster — correct for
the character tree, possibly too faint on the atlas. Still parked.

## ⭐ POLISH PASS SHIPPED 2026-08-05 (ext `ccb7fe6`, assets `c61d55f`, ui `6f1a205`)

Of the four parked polish items, **two were resolved as described and two had a WRONG PREMISE.** That
ratio is the lesson — re-verify a parked item's framing before costing it.

- ✅ **Choice frames.** `MultipleChoiceFrame` now packs as `ChoiceFrame{Unallocated,Allocated}` and the
  Genesis tree's 37 choice nodes wear GGG's ornate frame. `choiceNodes` is a **TreeView input**, not a
  node property — tree-core has no such `NodeKind`; `frameKeyOf` falls back to the kind's frame when a
  sheet has no choice art. ⚠️ **Only `BrequelSkillTree` has this slot — it is NULL on Character AND
  Atlas** (checked in the dat, not assumed), and all 37 parents are notables.
- ✅ **Header dedupe.** Genesis 9 files/21 KB → **3 files/7 KB**. Cause: the KIND was in the filename
  while its three frame slots share one header prefix, so identical bytes were written three times.
  Now `header-<slice>.<hash>.webp`; the atlas's three bars are genuinely different and stay 9.
- ❌ **KILLED: the "higher-res" 1572² sub-tree backdrops.** They are **NOT higher-res versions — they
  are a DIFFERENT THEME.** The dat-referenced `PrecursorTheme/` art is carved stone medallions; the
  `AtlasScreen/<mechanic>subtreebg` set is neon constellation sigils. A numeric diff put all five in an
  ambiguous "similar" band and could not tell these apart — **rendering them side by side was the only
  thing that settled it.** Incursion has no neon twin either, so a swap would change 5 and leave 1.
  Don't re-propose.
- ⚠️ **"Connectors are still the character tree's" WAS WRONG.** They are not sprites at all:
  `tree-view.ts buildConnections` strokes **flat-coloured vector paths**, and the per-theme 1436² curve
  atlases are never sampled (which is why `arcConnectorKeyFor`/`lineConnectorKeyFor` were dead code and
  got deleted). Slicing those atlases would serve a renderer that doesn't exist. Delivered the actual
  goal instead: **per-tree connector COLOUR**, sampled from each theme's own curve atlas and published
  in the manifest as `connections`.
  ⚠️ **HUE ONLY, after two wrong turns.** (a) The **brightest** pixel gives saturation ZERO — the
  brightest thing in a glowing arc is its white-hot core. Use the alpha-weighted MEAN. (b) Adopting the
  art's **saturation** washes the allocated rail to near-white (0.43 measured vs the tuned 0.95), and
  adopting its lightness dims every tree including /passives/tree. Legibility stays in the renderer's
  constants; only hue travels. Result: atlas warms slightly, Genesis purple, character unchanged.

⚠️ **CDN propagation lags a Pages deploy by tens of seconds, and it looks EXACTLY like a broken deploy** —
a stale manifest naming a just-deleted file, i.e. the skew signature. Two files 404'd on the first pass
and both were 200 moments later. **Retry with a cache-buster before diagnosing**; only then is a 404 real.

**Path-normalisation trap:** the frame-art columns carry **no file extension** (`Art/2DArt/UIImages/
InGame/…FrameNormal`), while node icons arrive as `….png` and some Mask columns already say `.dds`. The
extractor's `candidates()` only rewrote `.png`, so every frame reported "missing from the bundle". It now
strips any `.png`/`.dds` and appends `.dds`.

## 2026-12-24: 1.0 choice nodes

30 of the 48 choice nodes showed no options after 1.0. The trunk was renamed (`White*`/`Yellow*`/`Red*`), so the
old `Atlas` id filter skipped its options, and an option can now end in a capital letter, or in a word ("The Chosen
Path: Shrines"). `passive-choices.ts` reads all three forms and there is no id filter any more: an option only
counts when its parent is placed in this graph. The resolver warns when a placed `Multichoice` node has no
options: read that line after a patch.

Related: [psg-tree-graphs](psg-tree-graphs.md), [atlas-feature](atlas-feature.md), [skilltree-feature](skilltree-feature.md), [breach-skill-tree](breach-skill-tree.md),
[endgame-page-consistency](endgame-page-consistency.md), [flat-feature-routes](flat-feature-routes.md).

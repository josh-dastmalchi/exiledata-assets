---
description: "Passive skill tree — /passives list, /passives/changes, and the /passives/tree WebGL planner, ALL SHIPPED. 2026-08-05: node art + frames now come from the game bundle instead of GGG's half-resolution web export. Every 'uncommitted' note below is from July and long since shipped."
type: project
updated: 2026-12-24
---

# Skill tree feature

> ⚠️ **Everything below marked "uncommitted"/"BUILT" is from July 2026 and SHIPPED long ago.** Read this
> file for the DESIGN DECISIONS and TRAPS, not for status.

## ⭐ 2026-08-05 — full-resolution node art (ext `b13bf54`, assets `c2cc335`, ui `df5ec7b`, all live)

`/passives/tree` and the `/classes` ascendancy discs now draw from **our own** sheet, not GGG's web
export. **The export downsamples everything by 2×** — icons 34²/49²/68² for nodes drawn at 37/54/82
world units, frames 51²/76²/109² for frames drawn at 54/80/120 — so the tree upscaled at every zoom
level. Bundle art is up to 256² icons and 104²/152×156/220×224 frames.

- `node extract-tree-art.ts passives-tree --steam "<gameDir>"` → `exiledata-assets/passives-tree/`:
  **568 icons + 8 Character frames, 4096×2252, 2618 KB**. Manifest is 288 KB raw but **12 KB brotli**
  (repeated key prefixes compress away) — don't judge it raw, and don't trim the 4-prefix registration
  to "save" it; that registration is what stops an icon losing a key it needs.
- ⚠️ **`--steam` is REQUIRED for this tree, and NOT because the CDN lacks the art.** On the correct host
  (**`patch-poe2.poecdn.com`** — PoE2 patches are `4.*`; see `toCdnUrl` in pathofexile-dat) the CDN
  serves only **74 of 94** `art/2dart/skillicons/<shard>/passives.bundle.bin` shards for pinned
  4.5.4.8. Cause never established — treat it as a limit of the flat `/{version}/Bundles2/{path}`
  scheme, not as absent data. A miss calls **`process.exit(1)` inside `CdnBundleLoader.fetchFile`**, so
  no try/catch survives it. The atlas + Genesis trees need few enough icons to still work from the CDN.
- **Frames were included deliberately**: sharper icons inside export frames only moves the softness out.
- Both loaders (`passives-tree-page`, `tree-scene.service`) fetch the second manifest and merge it LAST
  so its rects win — the same override the `.psg` trees use — and **`.catch(() => null)` it**, so the
  repos deploy in either order. Verified by hiding the directory: page fine on export art, one 404.
- ⚠️ **`tree-scene.service.atlasUrl` had to become BASE-AWARE.** The /classes node list builds CSS crops
  from `frame.atlas`, so a rect pointing at `icons` must resolve to `passives-tree/`, not `skilltree/`.
- Tooltip header bars are skipped for this tree (only the `.psg` trees render that popup).

Passive Skill Tree feature for ExileData, consuming GGG's **official** export repo
`C:\dev\poe2-skilltree-export` (one `data.json` ~5.3MB + sprite atlases; one commit per patch).
Reference implementation: `C:\dev\poe2-toolkit` (rajtik76, MIT) — see [poe2-toolkit-reference](poe2-toolkit-reference.md).

**Design doc:** `exiledata-extraction/SKILLTREE-DESIGN.md` (full scope for both tracks).

**⭐ Vendoring a new export (done for 0.5.4 + 0.5.5 on 2026-09-25):** (1) `git show <sha>:data.json` into
`dat-export/skilltree-versions/<v>.json` + a manifest entry (raw byte count; the file is then prettier'd, as the
old ones are); (2) `npm run resolve:skilltree` + `sync:ui`; (3) `node exiledata-assets/scripts/vendor-skilltree.mjs`;
(4) DIFF THE NOTABLE SLUGS before/after (a rename moves a live URL; add a 301 to `public/_redirects`); (5) assets
deploy before the UI push. Nothing flags a stale export: re-check poe2-skilltree-export after every patch.
Step (1) is scripted-by-hand: format the snapshot with the extraction repo's prettier API (resolveConfig on the
target path), never `npx prettier <abs>` from another cwd.

**⚠️ 1.0.0 export (vendored 2026-12-10, a day before the game update):** GGG DROPPED the top-level `edges` table;
curved links moved onto nodes as `connections: [{to, orbit, orbitX?, orbitY?}]` (same fields, rebuilds exactly).
tree-core reads arcs ONLY from `edges`, so without the rebuild every curve silently draws straight. Rebuilt in
vendor-skilltree.mjs + resolve-tree-additions.ts. 1.0 also repurposed 55 notable ids and removed 19 notables:
all 74 slugs 301 to /passives (user's call). The 1.0 preview export omits Dance with Death entirely, though
the 1.0 notes say it was reworked and moved to the Duelist area. **User, 2026-12-11: it is NOT live, GGG removed
it.** Its keystone page now 301s to /passives like the others (ui `_redirects`). Lesson kept: a node missing from
a preview export is not automatically a removal; check the game's `.psg` and ask the user.

**Preview export vs the 1.0 bundle (checked 2026-12-11, Steam build 27312575, scratch `tree-vs-bundle.ts`):** the
same 5592 nodes, with positions, links, names and stat values identical. The game's `.psg` places 21 more: 19 quest
boons (Medved's Boon...; the game never draws them), Blood Mage 13254 "Minion Damage" (LIVE per poe2-toolkit, so the
export lacks a real node; resolve-tree-additions drops it as unshipped) and 53403 "[DNT] Risen Flesh". ⚠️ **Dance
with Death (gid 14226) is NOT in the game's `.psg` either**: its `PassiveSkills` row and the reworked stat text
("Danced with Death") ship, but nothing places it. The user confirmed it is removed in live 1.0 (2026-12-11):
leftover data, despite the notes. tree-additions regenerated EMPTY on the 1.0 bundle. **User, 2026-12-11: KEEP the
pipeline dormant** (resolver, copy-catalog block, `mergeAdditions`, the `unreleased` flag): the game files still
place unreleased ascendancies (Duelist3, Shadow3, Druid3, Marauder/Templar), so the next announced class needs it.
Don't re-propose removing it; to use it, add the class to `ANNOUNCED_CLASSES`.

**Decisions:** repo split — data + diff logic in `exiledata-extraction`, sprite atlases in
`exiledata-assets`. Use toolkit's `tree-core` (zero-dep geometry + `ggg/normalize`) directly/ported;
`tree-react` is only a draw spec (we're Angular); skip `tree-extractor`/`ggpk` (official `data.json`
IS the extracted artifact). Route prefix chosen as `/passives`.

**Why a semantic differ:** `git diff` on `data.json` is useless (pretty-printed). The 0.5.1→0.5.2
change was a 14-line git diff but semantically an identity SWAP (Infused Spell Damage ↔ Infusion
Consumption Chance across node ids 3091/18793/24060/33639). Diff MUST key on `skill` id + content
{name,stats,icon,flags,ascendancy}; NEVER on group/orbit (group ids renumber every patch); position
uses baked x/y only.

**Foundation SHIPPED (uncommitted, in exiledata-extraction/dat-export):**
- `skilltree-versions/` — vendored 0.5.1 + 0.5.2 `data.json` snapshots + `manifest.json` (backfill
  older via the one-off vendoring: `git show <sha>:data.json` from poe2-skilltree-export).
- `skilltree-diff.ts` — semantic differ + CLI (`node skilltree-diff.ts 0.5.1 0.5.2`); reuses
  stat-render `stripLinks`.
- `resolve-skilltree.ts` (`npm run resolve:skilltree`) — emits `data/skilltree.json` (4901 browseable
  nodes, ~895KB, no geometry) + `data/skilltree-changes.json` (per-transition changelog).
- Wired both into `sync-ui-data.ts` FILES (required:false). typecheck+lint+prettier clean.

**Track A SHIPPED (uncommitted, build-verified):** `/passives` searchable node grid (search name/effect,
kind chips, ascendancy `<select>`; default kind=keystone; RENDER_CAP 400) + `/passives/changes` diff page,
via the [dataset-backed-page-recipe](dataset-backed-page-recipe.md). copy-catalog buildSkillTree emits `public/data/skilltree/{index,
nodes,changes}.json`; nodes.json (~900KB) fetched with **skipTransfer** (server renders grid, NOT inlined —
prerendered /passives is 62KB). Files: `features/skill-tree/{skill-tree.models,skill-tree.service,
passives-page(.html),passives-changes-page}.ts`; routes in app.routes.ts; nav in browse-shell.html + home tile.
Derived tag facets (fire/minion/life…) still a curated-overlay TODO.

**Track B BUILT (uncommitted, build-verified; NOT yet runtime-tested — needs assets deploy):**
- **Do NOT port tree-core** — it's a zero-dep ESM npm pkg (`@poe2-toolkit/tree-core@0.4.1`, == local repo
  version). Installed directly + `pixi.js@8`. Only `tree-react` is unusable (React/Pixi) → its `viewport.ts`
  + `spriteKeys.ts` copied (pure helpers, MIT attrib in `tree-view/NOTICE.md`); `TreeView.tsx` reimplemented
  as Angular+Pixi `tree-view/tree-view.ts` (retained scene graph; pan/zoom = world-container transform =
  smooth on mobile; WebGL, single-atlas batching; browser-only via afterNextRender).
- **Assets:** `exiledata-assets/scripts/vendor-skilltree.mjs` reads sibling `poe2-skilltree-export/` →
  `exiledata-assets/skilltree/{tree-data.json (raw 5.2MB), manifest.json (803 keys, 0 missing vs data),
  skills/frame/line/mastery-effect-active.webp}`. Served from assets.exiledata.com (CORS `*` already set;
  stage-deploy auto-picks-up new top dirs). Centre-hub art (background-*/group-background) NOT vendored →
  renderer draws a vector hub fallback (fine).
- **Page:** `/passives/tree` = `passives-tree-page.ts`, **RenderMode.Client** (like /valuation, served via
  index.csr.html). Fetches data+manifest+4 atlases, normalizeGggTree('0_5')→buildScene, hover tooltip, class
  highlight `<select>`. Pixi lazy-chunked (zero initial-bundle cost).
- **⚠️ A new RenderMode.Client route ALSO needs a hand-added `exiledata-ui/public/_redirects` line**
  (`/passives/tree  /index.csr  200`) — else the CF worker 404s it (static assets have no per-route HTML; the
  redirect rewrites to the CSR shell). RenderMode.Client in app.routes.server.ts is necessary but NOT sufficient.
  See [local-dev-and-deploy](local-dev-and-deploy.md).
- **DEPLOYED LIVE + COMMITTED + PUSHED 2026-07-12** (durable). All 3 routes verified 200 on exiledata.com
  (/passives 62KB + /passives/changes 52KB prerendered; /passives/tree CSR shell); user confirmed "looks good".
  Commits: extraction `50a07fc`, ui `b99144b`, assets `0359fd6` — all on main. UI push retriggers Workers Builds
  CI (redeploys identically from git). Assets were CLI-deployed (`npm run deploy` → 6 skilltree/ files, CORS `*`).
  User next step: "we'll tweak it" (iterate on the tree — see PENDING polish below).

**Interactivity SHIPPED (commit `2ad9c07`, pushed + deploy:app'd 2026-07-12; WebGL visuals user-verified-pending):**
scope = "allocate-to-explore + shareable URL". Class `<select>` → `freshAllocation(classId)` (class start = implicit
root, reframes via `classBounds`); optional ascendancy `<select>` → separate pool, disc relocated into hub (ascLayer
offset = centre−worldAnchor; hit-test via `hitTest(activeAscendancy)`). Click = `toggleAllocation` /
`toggleAscendancyAllocation` (path/prune); hover preview via `pathToNode`/`removalSet` (removal preview highlights
only edges INTERNAL to the removed set); live point counter; reset; build encoded in URL `?c=&a=&n=` where n =
delta-sorted LEB128 varints → base64url (`encodeNodes`/`decodeNodes`; ~290 chars for 120 nodes), `history.replaceState`.
Class picker hides classes w/ no ascendancies; dropdowns use `[selected]` on `<option>` (not `[value]` on `<select>`,
which doesn't reflect on reload). **Perf: allocation change PATCHES flipped nodes'
tint/frame + redraws the connection Graphics in place — no ~5000-sprite rebuild per click** (the key to smooth mobile).
Files: `tree-view/tree-view.ts` (+ascLayer/preview/focus/patch), `passives-tree-page.ts`.

**Centre art + polish SHIPPED (assets `39ebb02`, ui `a29324e`, 2026-07-12):** vendored hub rings (group-background:
`startNode:MainCircle[Active]`) + all 8 playable-class backgrounds (`class<Name>:Class0`=portrait, `Class1..N`=
ascendancy discs) into skilltree/ (manifest 838 keys). TreeView draws portrait+rotating-active-ring+ornate-frame at
the hub (sizes = ring radii ×2; active ring rotated by `ringRotation`) + the active ascendancy's disc behind its
relocated nodes; **rings load up front, `background-<class>` (~0.5MB) lazy per selected class** (ensureClassAtlas →
republish resources signal → hub redraws); vector hub is the fallback. Also: tooltip is a DOM overlay (NOT Pixi) that
edge-flips via CSS `translate(calc(-100%…))` so it never leaves the canvas (transparent/blurred, tight padding);
class picker has no labels (aria-labels) + "Select class…"/"Select ascendancy" placeholders; class select no longer
reframes (stays hub-centred); removal preview only lights edges internal to the removed set; stray hub line fixed.

**diff-on-tree BUILT (uncommitted, build-verified 2026-07-12):** read-only patch-diff overlay on the visual tree.
`tree-view.ts` has input `diffMarks {added,changed,moved: ReadonlySet<number>}|null`; `drawOverlay` rings each in its
colour (added `0x5fd98a` green, changed `0xf5c451` amber, moved `0xa78bfa` violet; priority added→changed→moved),
same asc-offset + inactive-asc skip as search highlight; `diffMarks()` added to overlay effect deps. `passives-tree-
page.ts`: `?diff=<version>` → `diffMode` signal set up front (hides all controls), fetches same-origin
`/data/skilltree/changes.json`, matches transition by `to` (else latest), builds 3 number-sets (`Number(id)`), sets
`diffMarks`+`diffInfo`; legend row (colour key + counts + "N removed (not shown)" + "All changes →"); `onClick` returns
after tooltip when `diffMode` (no allocation); "Select a class" hint hidden in diff mode. `passives-changes-page.ts`:
"View on tree →" RouterLink per section (`routerLink="/passives/tree" [queryParams]="{diff: t.to}"`, shown when
added|changed|moved>0). Same route → existing `_redirects` line covers it (query param only). Currently 1 transition
(0.5.1→0.5.2); ids align since tree-data.json and changelog `to` are both 0.5.2. SHIPPED — commit `8b20e25`, pushed to
main 2026-07-12 (Workers Builds redeploys; UI-only, no assets change). User to verify live.

**Superseded plan — diff-on-tree (scoped + ready to build; user-approved 2026-07-12):** overlay a patch's changes as coloured
rings on the CURRENT visual tree. Renders **added + changed + moved** only — REMOVED nodes have no position in the
latest tree-data.json so can't be placed (show removed as a text note/legend count only). Entry: a **"View on tree"
link on `/passives/changes`** per transition → `/passives/tree?diff=<t.to>` (query param). Build steps:
1. `tree-view.ts`: add input `diffMarks: { added: ReadonlySet<number>; changed: ReadonlySet<number>; moved: ReadonlySet<number> } | null`.
   In `drawOverlay`, ring each group in its colour (added green, changed amber, moved violet) — same asc-offset +
   skip-inactive-asc handling as the search `highlight`; add `diffMarks()` to the overlay effect deps.
2. `passives-tree-page.ts`: in `load()`, read `?diff=` from `location.search`; if set, fetch same-origin
   `/data/skilltree/changes.json` (UI static, built by copy-catalog — NOT the assets CDN), find the transition whose
   `to` matches (or latest), build 3 number-sets from `added[].id`/`changed[].id`/`moved[]` (ids are STRING keys →
   `Number()`; they align with scene `node.skill` since the diff's `to` == current tree version — both 0.5.2). Set a
   `diffMarks` signal, pass `[diffMarks]`. Add a small legend (colour key + counts + patch label + "removed: N (not shown)").
3. `passives-changes-page.ts`: add `RouterLink` "View on tree" per `<section>` → `routerLink="/passives/tree"
   [queryParams]="{ diff: t.to }"`.
4. **READ-ONLY in diff mode (user-clarified 2026-07-12):** when `?diff=` is active the tree is a pure visualization —
   HIDE the class/ascendancy selects + point counter + reset, and DISABLE allocation (`onClick` shows the tooltip only,
   never toggles). Keep pan/zoom + hover tooltips + the diff legend. (Search highlight may stay — it's read-only too —
   or be hidden; author's call.) No class → hub shows the vector fallback (fine). A `diffMode = computed(() => !!diff param)`
   gates the controls + the allocation branch in onClick.
Caveat: if poe2-skilltree-export (tree-data) drifts ahead of the extraction manifest (changes.json), ids may mismatch —
keep them in lockstep when vendoring a new patch.

**Share link v2 + attribute picks BUILT 2026-12-14 (uncommitted at time of writing; lessons from exile2exile, see
[exile2exile-reference](exile2exile-reference.md)):** the codec moved to `skill-tree/share-link.ts` (`readBuild`/`writeBuild`,
spec alongside). Link = `?c=<class NAME>&a=<asc>&n=<nodes>&p=<skill>.<effect id>&as|ad|ai=<nodes per attribute>`. Old links
(`c=<index>`, `v=<skill>.<option index>`) still read, and the page REWRITES the URL in the new form on load. Reading cuts the
build to the tree it's opened on: unknown nodes, a foreign or inactive ascendancy's nodes, picks naming no option, then
whatever no longer connects (`pruneAllocation`, which on its own keeps an inactive ascendancy's connected nodes). No
tree-version stamp: without per-patch tree snapshots it could only be stored, never used. Attribute picks (user's
choice): a click on an ALLOCATED generic +attribute node opens a Str/Dex/Int chooser (with "Any attribute" and Remove
passive) instead of removing it; the hover preview shows nothing for it; the tooltip goes through `shownNode`; tree-core
draws the pick's icon from `attributeChoices`. Verified on the real 1.0 tree in headless Chrome (pick, reload, old link,
stray node, Remove).

**PENDING Track B polish (after diff-on-tree):** weapon sets (`toggleAllocationInMode` — engine ready); jewel
choices; PoB import/export; optional WebGPU preference; point-budget enforcement (counter is display-only, cap 123
plus what the allocated nodes grant, via tree-core 3's `pointUsage`/`passivePointBonus` since 2026-12-11. 123 =
99 level points + 24 weapon-set points, per tree-extractor's DATA.md; it was 120, unsourced, until the user
approved the change on 2026-12-11). Weapon set III (Master at Arms' Manifold Master) came with tree-core 3.

**MISSING DATA — weapon-set passive-point budget (noted 2026-07-15 during the poe2-toolkit audit):** the number of
weapon-set passive points the game grants is NOT extracted anywhere. It lives in the dat `QuestStaticRewards` table
in an UNNAMED column (index 1) that the community schema doesn't name — poe2-toolkit shims its schema to name it
`WeaponPassives` (fetch-intercept in their extract.mjs). Our `config.json` has no `QuestStaticRewards` table and
`resolve-skilltree.ts` (GGG official export, no dat) never reads it, so `skilltree.json` has no weapon-set (or any)
point-budget field. Needed before weapon-set allocation can enforce a real cap. To add: include `QuestStaticRewards`
in config.json, name column 1 (a schema override / the toolkit's shim), and emit the budget. Feature work, not a
rendering tweak — see `exiledata-extraction/PIPELINE-UPGRADES.md` §4 and [poe2-toolkit-reference](poe2-toolkit-reference.md).
Update 2026-12-11: the DATA half is done. `QuestStaticRewards` is in `config.json` and decoded by
`resolve-quest-bonuses.ts` (ext `2151bda`, 2026-11-13; `#7` = weapon-set points, `#1` = passive points,
totals +24 / +24), shown on `/quests/bonuses` ([quest-permanent-bonuses](quest-permanent-bonuses.md)). The planner still does not
read it: no weapon-set allocation or point cap in `passives-tree-page.ts`. (PIPELINE-UPGRADES.md §4 still
calls the table absent; that doc is stale on this point.)
Ascendancy-disc bg size (`disc.size.width*2`) was user-confirmed OK 2026-07-12.
Also: keep the extraction `skilltree-versions` manifest version in lockstep with poe2-skilltree-export HEAD when
vendoring a new patch (Track A resolver + Track B vendor read different repos).

**UPDATE 2026-07-21 (shipped ui b1ba0c5):** `/passives` list `nodes.json` now ships ONLY keystone+notable
(the two kinds the list renders) — 873KB→267KB. copy-catalog filters `tree.nodes` to those kinds; other
kinds (small/mastery/attribute/…) live on the visual tree (assets-CDN tree-data.json), not this file.
`index.json` keeps the full per-kind counts. ALSO: the pathing shim is GONE — tree-core bumped to 0.4.3
(buildTreeGraph `activeStart`); see (resolved).

## 2026-12-24: blank names in the tree diff

GGG places nodes with no name or stats and fills them in a version later (51 in 1.0.0, 19 in 1.0.1). A node that is
blank on one side is not a rename: `skilltree-diff.ts` lists it as added or removed. Names lose their link markup
there ("[Jewel] Socket"); `skilltree.json` keeps the raw name, which no page shows.

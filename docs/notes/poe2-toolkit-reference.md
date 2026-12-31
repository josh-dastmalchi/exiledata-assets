---
description: "Local sibling repo C:\\dev\\poe2-toolkit — PoE2 extraction reference; what to reuse and what NOT to copy"
type: reference
updated: 2026-12-31
---

# poe2-toolkit reference

`C:\dev\poe2-toolkit` (published `@poe2-toolkit/*`, MIT, by rajtik76) is a code-only PoE2
extraction toolkit built on the same `pathofexile-dat` foundation we use. Examined 2026-06 to learn
from its data extraction.

**Useful as reference** (in `packages/poe2-ggpk/src/`):
- `GgpkSource` abstraction — `table(name)` / `file(path)` interface decoupling extractors from
  acquisition (CDN vs Steam vs cache).
- `CdnCachingLoader` — wraps `pathofexile-dat`'s `FileLoader` to throw instead of `process.exit(1)`
  on a 404, so CDN-absent texture bundles skip gracefully. Confirms [dont-declare-data-absent](dont-declare-data-absent.md):
  not all bundles are on the patch CDN.
- `image/dds.ts` + `image/bc7.ts` — pure-TS BC1/2/3/7 DDS decoder (all 8 BC7 modes), no native deps.

**Do NOT copy its stat renderer** (`statDescriptions.ts`) — it has bugs our
`exiledata-extraction/dat-export/stat-render.ts` does not: `per_minute_to_per_second` ÷100 (should
be ÷60), and `Math.round()` to integer that drops `_Ndp` decimal precision. Our renderer is correct.
Its `SpriteRef.top`/`.left` are also X/Y-swapped (inherited from `pathofexile-dat`'s
`layout-parser.ts`, where `top`=x1, `left`=y1).

**Upstream state, checked 2026-08-21 (origin/main `e5a839b`):** 4 new commits since `b2b23dd`, all
housekeeping — CONTRIBUTING/SECURITY docs, a runnable quick start, fixtures resolving the live patch
instead of a pinned version, and `chore: release all packages as 1.0.0` (8 new `*-v1.0.0` tags). Our
vendored `image/bc7.ts` + `image/dds.ts` are **byte-identical to upstream** (`git diff HEAD origin/main
-- packages/poe2-ggpk/src/image` = empty), so the vendored decoder is current and `@poe2-toolkit/tree-core`
`^1.0.0` already is the `tree-core-v1.0.0` tag. Nothing to pull in. Re-run that one diff next sweep.

**2026-11-12 sweep (origin/main `6a76992`):** vendored image files differ ONLY by trimmed comments —
nothing to pull. tree-core is at **1.2.0** (we run 1.0.0 via `^1.0.0`; source lives at
`packages/poe2-tree-core/`): choice/free/socket-holder node flags, replacing-ascendancy disc, ~700
lines refactored. Not taken; needs a visual check of /passives/tree + /atlas/tree if bumped. API is purely ADDITIVE
(new exports `ascendancyNodeOwner`/`findAscendancy`, optional `classOverrideNode(…, ascendId)`).
⭐ Real reason to take it: on 1.0.0 our planner lets you allocate EVERY option of a pick-one set
(Deadeye Far Shot+Point Blank, Pathfinder Brew Concoction ×5 / Path Seeker, Invoker Lucid Dreaming,
Gemling Implanted Gems); 1.2.0's `toggleAscendancyAllocation` drops siblings. Our UI has no guard.
Also needed for 1.0: `replaces` (Abyssal Lich on the Lich disc) is absent from the 0.5.5 export, and
1.0.0 would DROP a replacing ascendancy entirely. (Update 2026-12-11: synthesized at vendor time, see
[app-side-upstream-fixes](app-side-upstream-fixes.md); the user's call is to keep such fixes app-side.)
⭐ UPSTREAM GAP (found 2026-11-13, worked around locally, NOT reported yet): tree-core 1.2.0's
`normalizeGggTree` keeps only `generic_attribute*` from `skillOverrides`, but ALL 74 `overridePairs`
targets live there (class start-area swaps for Witch/Huntress/Druid + Abyssal Lich's own nodes). So
`classOverrideNode` and buildScene's override icon never resolve. Our workaround:
`exiledata-ui/src/app/features/skill-tree/override-nodes.ts` (`withOverrideNodes`) normalizes those
entries with tree-core itself and merges them position-free. PR-shaped for poe2-toolkit; becomes a no-op
once fixed there. See [tree-core-upstream](tree-core-upstream.md).
Their ggpk now also does "stat described twice → later block" (= our [csd-duplicate-stat-blocks](csd-duplicate-stat-blocks.md)).
Update 2026-12-11: TAKEN, past 1.2.0. exiledata-ui now runs **tree-core 2.0.0** (`^2.0.0`, ui `cd746bb`,
2026-12-07): PoB-style allocation, so picking a choice drops its allocated sibling (the pick-one guard
above is no longer missing). The `withOverrideNodes` workaround (`override-nodes.ts`) is still in place.

**2026-12-11 sweep (origin/main `5fde1a0`):** 37 commits, all 1.0. **tree-core 3.1.1** (3.1.0 never reached npm).
3.0 is BREAKING: `WeaponSet = 1|2|3` (Master at Arms' Manifold Master grants set III) and weapon-set paths detour
around unallocated keystones/sockets (PoB #2624). Added: variant nodes (`isMultipleChoiceVariant` + `options`,
`variantChoices` on the allocation, `chooseVariant`, unlock-on-pick, `alternateClassStarts`), `pointUsage`,
`passivePointBonus`, `weaponSetPointBonus`, `pruneAllocation`, `effectiveStatLines`; `<tag>{text}` markup stripped.
TAKEN the same day: the UI runs **tree-core 3.1.1** (`^3.1.1`), see [dependency-upgrade-policy](dependency-upgrade-policy.md).
Still NOT fixed: `overridePairs` targets dropped, arcs read only from `raw.edges`. **tree-extractor 2.0** builds a
GGG-export-shaped `data.json` + atlases straight from the game files (released content only, granted skills/items,
variant picks, point budget). Its `DATA.md` is the best map of the tree's game data, and it records that the 1.0.0
preview export predates live 1.0.0.1 (older Owl Feathers value, a fixed typo, Blood Mage 13254 missing). Live CDN
patch at that time: **1.0.0.2**.

**2026-12-13 sweep (clone fast-forwarded to origin/main `ee7d609`):** tree-core **3.5.1** TAKEN in the UI (see
[dependency-upgrade-policy](dependency-upgrade-policy.md)); tree-extractor 2.3.0 (writes `classes.json`, exports the
GGPK tables it reads), ggpk 1.6.0, gem-extractor 2.5.0, plus an "explorer" reference viewer app. `packages/poe2-ggpk/src/image`
unchanged since `5fde1a0`, so the vendored decoder is still current. Still NOT fixed upstream: `overridePairs` targets
dropped, arcs read only from `raw.edges`. ⚠️ The local clone had sat 176 commits behind origin: compare against
`origin/main` after a fetch, never the clone's HEAD.

**2026-12-14 sweep (origin/main `2b5857f`):** tree-core **3.6.0** TAKEN (markup kept apart from shown text, see
[dependency-upgrade-policy](dependency-upgrade-policy.md)); tree-extractor 2.4.1, ggpk 1.8.0, gem-extractor 2.7.0, and a
new tooltip-core/-extractor/-react family. Still NOT fixed upstream: `overridePairs` targets dropped, arcs read only
from `raw.edges`, no ascendancy flavour on `AscendancyDef`.

**2026-12-31 sweep (origin/main `ffb4635f`, unified 6.0.0):** tree-core **6.0.0** + tree-scene **6.0.0** TAKEN in
the UI (geometry moved to `@poe2-toolkit/tree-scene`; fixes 19 `hideConnection` lines, `migrateVariantChoices` wired
in `share-link.ts`). In `packages/poe2-ggpk/src/image`, `bc7.ts` is unchanged; `dds.ts` added `straightAlpha()` to
un-premultiply alpha (verified on 9 live 1.0.1.3 textures: `rgb > a` = 0.0% across both `2DItems` RGBA8 and BC7 UI
art; ported into `dat-export/dds.ts` for both `decodeDds` and `readRgba`). Still NOT fixed upstream: `overridePairs`
targets dropped, arcs read only from `raw.edges`, no ascendancy flavour on `AscendancyDef`.

**BC decoder porting verdict (2026-07): DONE — vendored, ImageMagick dropped entirely.** Supersedes
the earlier "keep ImageMagick" call. We vendored the toolkit's `image/bc7.ts` + `decodeDds` verbatim
into `dat-export/bc7.ts` + `dat-export/dds.ts` (attribution in repo `NOTICE.md`), added `ddsToWebp`
(decodeDds → sharp) in `bundle.ts`, and rewired all three BC callers (`extract-ui-art.ts`,
`extract-hover-images.ts`, `extract-res-icons.ts`) plus a `decodeDds` fallback in `extract-assets.ts`.
No `magick` spawn remains. Unit test: `dat-export/dds.test.ts` (synthetic BC1/RGBA8/BGRA8).
Parity vs ImageMagick over ~130 real DDS: **BC7 exact (Δ=0)**, BC1 within ±1/channel (RGB565
rounding). The one earlier "mode-2 mismatch" that scared off the prior attempt was ImageMagick's bug,
not ours — proved by verifying the vendored 3-subset anchor/fixup tables match the canonical D3D11
BC7 tables exactly (the prior hand-port had a transcription error and wrongly blamed itself). The
only lingering `child_process` uses in dat-export are unrelated (pathofexile-dat CLI, RAD/ffmpeg
video). The Node strip-only runtime rejects TS "parameter properties" — the vendored `BitReader` was
adjusted to assign fields explicitly. See [art-inventory](art-inventory.md) and [exiledata-extraction-tooling](exiledata-extraction-tooling.md).

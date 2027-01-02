---
description: "PoE2 1.0 full release is 2026-12-11 (user, 2026-10-30). What was handled ahead of it (tree vendored pre-launch, Abyssal Lich `replaces` synthesized at vendor time), the superseded launch-day checklist, and the history of the LEAGUE_LAUNCHES trap. The runbook is exiledata-extraction/LEAGUE-LAUNCH.md."
type: project
updated: 2027-01-01
---

# PoE2 1.0 launch prep

PoE2 **1.0 launches 2026-12-11** (told by the user on 2026-10-30).

**Already handled (2026-10-30, ext `01ca23d`):** provenance.ts owns the engine<->player mapping
(`playerFromEngine`/`engineFromPlayer`); only 4.x == 0.x is known, any other engine major THROWS and asks
for `versionLabel` (1.0 may move the engine major; pathofexile-dat 16.0.1 already stopped assuming `4.`).
Patch-notes title regexes (patchnotes-parse.ts, worker feeds.ts) and cmpVersion accept 1.0 / 1.0.0.

**⭐ 2026-11-13: THE RUNBOOK IS NOW `exiledata-extraction/LEAGUE-LAUNCH.md`** (linked from the catalog-extraction
skill). Follow that, not the list below (kept for history). The dry run found and FIXED 3 silent traps:
`LEAGUE_LAUNCHES` now FAILS the build when the chain reaches a major (`X.Y` or `X.Y.0`) with no entry;
`HIDDEN_ACTS` is derived (acts with no areas); `vendor-skilltree.mjs` reads classes from the export (Duelist).
Plus: `versionLabel` must equal the notes-title version EXACTLY (notes page joins data changes by string), and the
tree has TWO vendoring steps (assets + `skilltree-versions/` manifest).

**Launch day (2026-12-11), what was done ahead of the game data:** the runbook's two tree vendoring steps, from
GGG's 1.0.0 preview export `73854d1` (ext `51d4101`, ui `ae3656a`, assets `06a09cb`, 2026-12-10); the Duelist left
`ANNOUNCED_CLASSES` (now empty, `resolve-tree-additions.ts`); patch notes 1.0.0 ingested (ext `34841bd`).
⚠️ The 1.0.0 export has NO `replaces` on Abyssal Lich (`Witch3b`), and tree-core drops a replacing ascendancy
without it, so `vendor-skilltree.mjs` synthesizes `replaces: "Witch3"` (only `tree-data.json` +
`ascendancy-tree-data.json` changed; deployed to assets.exiledata.com and verified in the live picker the same
day: Abyssal Lich is in the Witch picker and draws on the Lich disc). See
[app-side-upstream-fixes](app-side-upstream-fixes.md).

**After launch day:** the 1.0 game data was extracted per `exiledata-extraction/LEAGUE-LAUNCH.md` (datasets are
on 1.0.1.3 as of 2027-01-01, and `LEAGUE_LAUNCHES` has its `1.0.0` entry); the dated record is in
[ship-history](ship-history.md). The rule that governed the first deploy carrying 1.0 data is in
[reveals-retirement-1-0](reveals-retirement-1-0.md): the per-unique reveal gate had to exist first, or every new
unique would drop off the live site and every changed one would show 0.5.5 mods.

**Launch-day checklist (superseded by LEAGUE-LAUNCH.md):**
- Read Client.txt's `poe2_production/tags/` value, set `versionLabel`, teach `playerFromEngine` the new mapping.
- ⚠️ Add 1.0 to `LEAGUE_LAUNCHES` in exiledata-ui `scripts/copy-catalog.mjs`. The newest CURATED launch
  wins over the `X.Y.0` heuristic, so without the entry the homepage "New Since" panel stays on 0.5.5
  Forbidden Rites with NO warning (the fallback warning only fires when no curated launch is in the chain).
- Expect the community schema to lag badly: `extract:tables:patched` + overrides, `schema:verify` gate ([dat-schema-drift](dat-schema-drift.md)).
- League rollover steps in [league-rollover](league-rollover.md): POE_LEAGUE, empty-economy window, read `/notes/<v>` yourself.
- A full unique re-crawl is likely (content patches always add Unique* affixes; `--plan` refuses to skip).
- Re-vendor the passive tree; re-run art and skill-video extraction.
- ✅ REPLACING ASCENDANCY SUPPORT SHIPPED 2026-11-13 (ui `edf0822`, pushed): all 7 sites compare
  against the owner (`ascendancyNodeOwner` in the pages, `discOwner(disc)` = `disc.replaces ?? disc.id` in
  tree-view/viewport); tooltips + detail cards go through `classOverrideNode(…, ascId)`. Verified by a
  Playwright run that injected ONLY `replaces: 'Witch3'` on the export's existing Witch3b: Abyssal Lich in
  the picker, Lich-disc clicks allocate, "Steward of Kulemak" tooltip, /classes/abyssal-lich lists its own
  notables, green disc art draws. ⭐ The 0.5.5 export ALREADY defines Abyssal Lich fully (Witch3b + 13
  overridePairs + its nodes in `skillOverrides`); only `replaces` is missing, so tree-core drops it. If 1.0
  still omits `replaces`, the fix is one synthesized field (Witch3b → Witch3), not new work.
  Scratchpad e2e: `replace-e2e.mjs [--sim]`.

**Before launch:** optionally get 0.5.5e (manifest 7366357142270402355) into DEPOT_ARCHIVE, since
`snapshot:verify 0.5.5e` cannot run without it.

**Pre-1.0 content shown from the GAME FILES (built 2026-10-30, user's call: real data, indexed like
normal, never announcement-only pages).** Homepage "Patch 1.0: Full Release" panel = `upcoming.json`
(copy-catalog), mirroring the since-major panel; links only real pages:
- Duelist ascendancies Deathmarked/Gladiator/Champion: `resolve-tree-additions.ts` -> `tree-additions.json`
  (GGG-export-shaped fragment from the .psg + dat, PROVEN against all 23 released ascendancies; names =
  start-node names, placeholder nodes "Unrevealed Notable/Passive"). Merged by copy-catalog (index) and
  `TreeSceneService.mergeAdditions` (drawing). GGG's export ships the 51 nodes BLANKED.
- Swords: `One/Two Hand Swords` in class-taxonomy.json + 4 routes. No regular affixes in the files yet.
- Act 5 quests: shown despite HIDDEN_ACTS via reveals.json `unreleasedActs`.
- `reveals.json` `unreleasedItemClasses`/`unreleasedActs` drive `UnreleasedNote`; they lapse with the
  reveals. ⚠️ AT 1.0: empty HIDDEN_ACTS in copy-catalog once Act 5 has areas; tree-additions skips any
  ascendancy the export names, so it empties itself; drop `ANNOUNCED_CLASSES` entries after.
- ⚠️ Correction: I once said Act 5 quests were "already on the site". They were HIDDEN (HIDDEN_ACTS).
- The Duelist half of tree-additions is retired: the 1.0.0 export names Master at Arms and Knight
  (Duelist3 is still unnamed), copy-catalog now ignores tree-additions entries for any class the export ships (ui
  `ae3656a`), and `ANNOUNCED_CLASSES` is empty (ext `51d4101`).

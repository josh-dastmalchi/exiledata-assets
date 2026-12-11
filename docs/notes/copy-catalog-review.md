---
description: "✅ ALL 13 FINDINGS ARE BUILT AND SHIPPED — #1-#3 on 2026-09-05, #4-#13 on 2026-09-08 (ui a1e4640..eb6bd7b, 7 commits, pushed). DON'T RE-PROPOSE THEM. What survives is the METHOD (a sha1 manifest of public/data is the only real test of a change here) and the three things the review got WRONG, each of which was a live bug or a bad estimate: Requiem's ammo name, the whitespace-eating magnitude rewrite, and #11's payoff."
type: project
updated: 2026-09-08
---

# copy-catalog review

Review by a subagent that read the whole file, plus my spot-checks (#1, #2, #5 confirmed by reading the lines and
re-running the video join). Output determinism verified: a scratch run reproduced public/data byte-identically
(5403/5403 files), so the measurements below are faithful. Line numbers are as of ui `95aca31` + the two unpushed commits.

**Why:** the file is the one hand-maintained hub every data tier passes through, with no tests of its own, so a silent
data regression is most likely to hide here. **How to apply:** pick from this list when the crawl work is done; verify
each anchor still holds (the file moves).

## ✅ ALL OF IT IS BUILT AND SHIPPED — #4-#13 on 2026-09-08, ui `a1e4640`..`eb6bd7b` (7 commits)

Order: (1) #5+#6+#10 the log lie, the dead overlay and three census warnings; (2) #4 the mirrored
helpers; (3) #8 one gem-detail emitter; (4) #7+#9 the route/tag helpers; (5) #11; (6) #12+#13
`scripts/catalog-lib.mjs` + 47 tests; (7) #13's naming hygiene. `npm run check` green throughout
(50 app + 83 worker + 54 script tests). copy-catalog.mjs 5062 → 4840 lines.

⭐ **THE METHOD IS THE REUSABLE PART: hash `public/data` before and after, every time.** All 5403 files,
sha1, diff the maps. Six of the seven commits came out byte-identical, and the two that didn't were
*located by the diff naming the exact file*. Without it none of this is verifiable — there is no other
test of this script's output. A change asserted to be a pure refactor here is worth nothing until the
manifest says so.

⚠️⚠️ **THREE OF THE REVIEW'S OWN CLAIMS WERE WRONG, AND EACH ONE HID SOMETHING:**

1. **#8's "harmless today" was false — collapsing the two emitters changed a live page.** The review
   reasoned that the view loop's extra patches (gemLevel-0, the ammo rename) were gated on
   cuttable/ammo and the second path only sees non-cuttable gems, so neither could apply. **Requiem is
   the one non-cuttable crossbow ammo gem in the game** — 16 ammo gems, 15 cuttable "Load <gem>" and
   Requiem "Compose Requiem" — so it was the single base that is both, and it had been titled by its
   verb on the gem page while its 15 siblings showed the gem name. Fixing it then exposed that
   /skills carried its OWN copy of the ammo rule and the exclusive-skill row (the row Requiem
   actually lands on) carried none, so the rule is now one `skillDisplayName` used by all three.
   **Lesson: "the two branches can't diverge because of a gate" is a claim about the DATA, so check
   the data for the one row that sits on both sides of the gate.**
2. **Writing tests for #12 found a shipped display bug in `invertNegativeMagnitudes`.** Its regex opens
   with `\s*` (to allow a parenthesised magnitude) and the replacement rebuilt only "<value>% <word>",
   so it **ate the whitespace in front of any magnitude not at the start of its string**. Live:
   Vis Mortis read "Minions have50% reduced maximum Life" and Keeper of the Arc "Take40% less Damage
   from Hits", each in 3 emitted files. Two more source strings carry it and will surface when they
   route (Zarokh's line on The Desperate Alliance — a Relic, an unwired class — and an Offerings gem
   stat line). Now captured and re-emitted, with a regression test. See [affix-zero-spanning-range-bug](affix-zero-spanning-range-bug.md):
   this is the SECOND live bug in that one function, which is the argument for the tests existing.
3. **#11's filed payoff was in the wrong half.** The duplicate PARSES were worth 18 ms total, not
   "~0.3 s" — and the deep-freeze that makes sharing safe costs 14 ms back, so that half is a wash
   kept for the invariant, not the speed. The real 0.3 s was `segmentProse` re-calling `normalizeName`
   once per window length per token: **380 ms → 136 ms, 2.8x**, measured A/B against HEAD over the
   real 6906-string corpus with identical output. **Lesson: a profile line attached to a finding may
   be the cost of a DIFFERENT thing in the same paragraph — attribute it before promising the win.**

Verified the way the whole file has to be: a **sha1 manifest of all 5403 output files before and after**.
The video fix changed exactly 22 gem files and nothing else; the write and catch changes were byte-neutral.
Reuse that harness for any future change here (`hashdata.mjs` shape: walk public/data, sha1 each, diff maps).

- **#2 (videos):** the fix is `heroVideoForBase(b) = heroVideoFor(b.gem?.skillName) ?? heroVideoFor(b.name)`,
  plus registering a manifest key's `_\d+`-stripped form as an alias. **161 → 184 gems matched, 28 → 6
  unmatched video keys, and no gem's existing video changed.** All the gained files were already live on the
  CDN (HEAD-checked five of them) — only the join was missing. The 6 residual keys (DragonBreath,
  EmberFusilade, FrostMages, RapidStrikes, SkeletalBrutes, Twisters) name no base item at all; leave them.
- **#1 (bare catch):** ⚠️ **NOT done as the review proposed.** `readOptional` + hoisting every body out of
  its try would have restructured a 5000-line file; instead every one of the 33 catches now opens with
  `rethrowUnlessMissing(err, '<file>.json')`, which swallows ONLY an ENOENT **whose `err.path` is that
  file** and rethrows everything else named. Same observable fix (a malformed input can no longer read as
  "absent", and a TypeError inside a 148-line try can no longer read as missing data) for a one-line diff
  per site. The `path` check is load-bearing: an ENOENT from a different file inside the same block is a
  real failure. **Proved by running it**: a truncated `unique-mods.json` now exits 1 naming the file and the
  JSON position, while deleting the file still degrades quietly to 5004 files, exit 0.
- **#3 (writes):** `writeJson` now parks its promise in `pendingWrites` and one `drainWrites()` joins them
  before the final log; the `await` came off all 64 call sites, since awaiting each one was the serialization.
  **4.28/4.76 s → 3.16/3.50 s.** A failure is captured into `writeFailures` rather than rethrown at the
  write, so no rejected promise sits unhandled mid-run; drain reports them all. ⚠️ **Safe only because no
  `fs.rm` removes a tree an EARLIER writeJson targeted** — checked across all 64 sites, `atlas/map` is the
  near miss (removed at the campaign step, written only after). Adding an rm over an earlier-written tree
  means draining first; the comment at `writeJson` says so.

## What exists now (so it isn't re-derived)

- **`scripts/catalog-lib.mjs`** — the pure transforms, with `scripts/catalog-lib.test.mjs` (47 tests) and
  `test:scripts` now globbing `scripts/*.test.mjs`. The line drawn: a function of its arguments alone
  moves; anything reading the ~25 module-level maps copy-catalog fills in a fixed order stays. Two
  transforms take their one or two maps as arguments instead (`resolvePool(p, poolSources)`,
  `toItemMods(m, baseImplicits, {poolSources, grantedSkillIdByName})`) — that is what made them testable.
  ⚠️ `.map(resolvePool)` had to become `.map((p) => resolvePool(p, poolSources))`: adding a 2nd parameter
  to a function used as a `.map` callback silently receives the INDEX.
- **#4 is an import, not a copy:** copy-catalog `await import()`s the app's `class-slug.ts`,
  `campaign.models.ts` and `monster-stats.ts` (Node 24 strips the types). Dynamic + a warning filter
  installed first, because static imports hoist above every statement and Node warns once that a .ts
  file's package.json declares no module type — `exiledata-ui/package.json` can't take `"type":"module"`
  without changing how every other .js in the repo resolves. All three app files now carry a comment
  saying the data build imports them and to keep their syntax erasable (no enum/namespace/param property).
- **`readShared(f)` deep-freezes what it caches, and that immediately paid:** sharing `skilltree.json`
  THREW, because the /passives tier adds a `slug` to the nodes of whatever it parsed, **in place** — the
  second consumer has been relying on getting a pristine copy. So that file keeps its two reads and says
  why; only monsters.json and catalog-changes.json are shared. The freeze turns an aliasing bug into a
  TypeError naming the property instead of wrong data in a slice.
- **#10's three census warnings are all SILENT on today's data** (that's why they were worth adding, not
  fixing). The taxonomy one is scoped to rendered categories only: `Misc / Special` legitimately names
  `Instance Local Items`, a dat pseudo-class, and warning about it every run would just train us to
  ignore the warning.
- **`bases` was indexed by id three times** (two block-local `byId` + a module-level `baseById`), and a
  fourth `byId` was a map of AREAS. One `baseById` + `areaById` now. `sections` was declared three times,
  two of them passed by shorthand into a `writeJson` — now `uniqueSections` / `rollupSections`.

## Ranked findings (the ORIGINAL 2026-09-05 diagnosis — all now built; kept for the reasoning)

1. ✅ DONE (differently) — **Bare `catch {}` conflates "input absent" with "our code threw"** (CONFIRMED, high). 33 bare catches; the dangerous
   ones wrap whole processing blocks: 241-371 (history + retunes), 1957-2067 (skilltree), 4394-4740 (340 lines of
   changelog enrichment + since-major, catch says "catalog-changes.json missing"), 3023-3041, and **154-159**
   (`unique-mods.json`, logs NOTHING: a malformed file drops all 438 mod-bearing uniques with only a count changing).
   `read()` at 122 throws identically for ENOENT and a TypeError. Fix: `readOptional(f)` returning null only on
   `e.code === 'ENOENT'`, rethrow otherwise; bodies outside any try.
2. ✅ DONE — **22 real gems have a tutorial video the site never shows** (CONFIRMED). `heroVideoFor` (733-738) matches the video
   key against `gem.skillName` only; 28 of 188 videos match none, 22 of them cuttable gems: 16 crossbow ammo
   (`ArmourPiercingRounds` vs skillName `Load Armour Piercing Rounds`), 6 skeletal minions (`SkeletalArsonist` vs
   `Skeletal Arsonist Minion`), plus `BallLightning_1`, `RapidShot_1`. Call sites 2279 (computed BEFORE the ammo
   `skillName: b.name` rename at 2291) and 2781. Only 158 of 938 gem files carry `heroVideo`. Fix:
   `heroVideoFor(b.gem?.skillName) ?? heroVideoFor(b.name)` at both sites, strip `/_\d+$/` from the manifest key.
3. ✅ DONE — **59 % of the run is idle: 5401 sequential `await writeFile`** (CONFIRMED). `--cpu-prof`: 2824 ms idle of 4815; CPU
   ~2 s. Collecting the promises in `writeJson` (1664-1669) and one `Promise.all` before the final log ran 3.65 to 3.94 s
   vs 4.78 to 5.25 s, byte-identical output. The `fs.rm` calls at 3403/3457/4551-4552/4766 each precede their own
   tree's writes, so no ordering hazard today; bound concurrency ~32 if wanted. Payoff ~1.3 s per prestart/prebuild.
4. **Four helpers hand-mirrored between script and app** (CONFIRMED): `ascSlug` 219 ↔ `class-slug.ts:4`; `actLabelFor`
   3282 ↔ `campaign.models.ts:20`; `resTier` 1862 ↔ `monster-stats.ts:9`; line 26 claims the view config "mirrors
   catalog.service.ts" but that file holds none of it. Node 24 can `import()` the TS sources directly (verified, with a
   MODULE_TYPELESS warning; PLAUSIBLE route, needs `--no-warnings` or a `.mjs` sibling).
5. **Misleading log**: 3432 filters `!a.slug` but excavation entries carry `route` (3391), so it always prints
   "12 without an area page" while 12/12 have a route. Fix `!a.route`.
6. **Dead since-major overlay machinery**: `sections: []` on both `LEAGUE_LAUNCHES` entries (4583-4586), 4612, and
   `firstBulk = sections.findIndex(s => !s.added)` at 4717-4723 is always -1. Drop it.
7. **Route joins written 4 to 5 times**: `/items/${r.view}/${r.detailSlug}` at 2828, 3864, 3991 plus `routeByUniqueName`
   (4399-4403) rebuilt by parsing search ids although `uniqueRouteByName` (2257) exists; the `monsterRouteByName`
   spread at 3483, 3881, 3960, 4304 + `linkBoss` 3602; the `routeForBase(x)` double call at 3514, 3895, 3979, 4172, 4178.
8. **Gem detail file emitted by two code paths**: 2298-2308 (gemLevel-0 fix, ammo rename, heroVideo, history) vs
   `emitGemDetail` 2778-2795 (heroVideo, history only). Harmless today only because the two patches are gated on
   cuttable/ammo which path two never sees. Hoist `emitGemDetail(b, override?)` above the loop.
9. **Tag-union loop written four times**: `modsForClass` 814-819, `modsForWaystone` 844-849, `modsForArmour` 925-933,
   `tagsForModView` 1594-1615; `b.effectiveTags ?? b.tags ?? []` ×8. One `tagsOf(b)` + `classTags()`.
10. **Hand-maintained lists: in sync today, three silent failure shapes** (CONFIRMED in sync: `CURRENCY_ORDER` 8/8
    stashTabs, `AUG_CATEGORY_SLOTS` 29/29 (+1 unused key), every unique-mods/byUnique/sources/cultivation/stonefist key
    and 14 pool refs resolve, `TIP_KEEP` covers every field item-tooltip reads). Silent shapes: a new stashTab gets no
    view and its bases vanish from nav/slices/search (760, no log); an unknown augment category falls back to
    `targetClasses` (1029); an unknown taxonomy class is dropped by `.filter(Boolean)` (1230, `Instance Local Items`
    already is). `UNIQUE_VIEW_SLUG` (2094) restates `ATLAS_ITEM_VIEWS`. `DEF_STAT` (897) misses the two
    `local_hand_wraps_*_per_level` stats (PLAUSIBLE, low). Fix: three one-line census warnings.
11. **Secondary CPU** (PLAUSIBLE ~0.3 s): entity-linker `segmentProse` 298 ms + `normalizeName` 155 ms re-run per
    n-gram window; `monsters.json` (5.2 MB) parsed at 1843 and 4084, `skilltree.json` at 1958 and 3024,
    `catalog-changes.json` at 241 and 4395.
12. **Tests**: `test:scripts` = entity-linker only. Unexported pure helpers with no test: `invertNegativeMagnitudes` 423,
    `parseWeaponMods` 629, `combineLine` 1449, `toItemMods` 491, `resolvePool` 453, `makeSlugger` 104, `runeMeta` 1088.
    No assertion on 38 item / 68 mod slices, 5030 search records, or that history keys are detailSlugs in the slice.
    Fix: `scripts/catalog-lib.mjs` + `node --test`; a 20-line count-floor smoke test.
13. **Structure**: clean seams are the pure transforms (413-701, 1439-1473, 2507-2515), load/config/nav (1-412,
    703-1430), and the mechanic emitters 3296-4036 (self-contained blocks using only `writeJson`, `routeForBase`,
    `areaLinkById`, `monsterRouteByName`, `uniqueRouteByName`; safest first extraction, ~740 lines). Risky: ~25
    module-level mutable maps filled in a fixed order (view loop → bestiary → areas; `writeJson` fills
    `keywordLinkIds`, forcing keyword-tips last). `sections` shadowed (1408 vs 3087, 4688); `byId` declared four times.

**Negative results:** `catalog-inputs.ts` scan matches data-src 37/37; no dead exports; `GEM_DETAIL_DEAD` stripping is
safe (GemTip keys on link kind).

See [pending-work](pending-work.md), [worker-review](worker-review.md), [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [verify-my-own-wiring-first](verify-my-own-wiring-first.md).

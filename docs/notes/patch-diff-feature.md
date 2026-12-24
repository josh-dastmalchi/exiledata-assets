---
description: "Patch-diff feature — semantic changelog between two PoE2 patches; SHIPPED. 2026-08-12: the config-growth regression is CLOSED — `backfill:chain --stale` re-extracted all 21 snapshots and `changelog` now reports driftExposed = 0 on all 22 transitions, including 0.5.4e→0.5.4f. Archive is config-independent + topped up (~1.09 GB); snapshots record WHY each table is absent; TWO-SCHEMA extraction recovered 66 tables. 2026-08-04: the flag is SURFACED in the UI as a per-transition caveat — see the last section for how to verify a code path no current data triggers."
type: project
updated: 2026-12-24
---

# Patch-diff feature

## 2026-12-24: content GGG tags unused is not in the changelog
A `DNT` / `UNUSED` tag means no player has seen the thing, so `isUnused` in `catalog-diff.ts` leaves it out of that side of the diff:
the build that DROPS the tag adds it (Shroud, 1.0.0), the build that GAINS one removes it. Before, Shroud read as renamed from
"DNT-UNUSED Shroud". A tag can sit in four places: the name, a mod's first line (a text over several lines carries it on the first
only), a mod id ending in `UNUSED` (25 of them, with normal text), and one notable of a real ascendancy (that line alone is dropped).
`isDevText` in `util.ts` is the shared test. A mod that gains a tag has only developer text today, so copy-catalog shows its label.

**Bases and gems are dropped earlier, in `resolve.ts`** (`isUnfinished`), so the site and the loot filter lose them too. The tag counts
in the skill name, the skill description, the support text or the flavour text. GGG's own notes agree with the rule: Eonyr's Thunder and
Helbrym's Hide were tagged in 0.4.0 and are "New Lineage Support" in the 0.5.0 notes, which is where the changelog now adds them.
⚠️ **A tagged stat line alone means nothing**: released gems have had one (Queen's Procession in 0.5.3, Glaciation in 0.1.0, Amanamu's
Tithe in 0.3.0). Mana Burst has only that, so it sits in `UNOBTAINABLE_IDS` by hand. The 1.0.0 notes do list a change to Dreamer's
Knell, but it has been tagged in every build since 0.4.0, so that line does not make it real.

Feature: diff two PoE2 patches and present the changes to users (a data-driven changelog). Started
2026-07-16 during the 0.5.4c extraction.

**Built & validated in `exiledata-extraction/dat-export/` (UNCOMMITTED):**
- `catalog-diff.ts` (`npm run diff <fromDir> <toDir>`): identity-keyed semantic diff per entity type
  (Base Items, Gems, Affixes, Uniques, Monsters) modeled on `skilltree-diff.ts` — links stripped,
  provenance ignored, `added/removed/changed{before,after}`.
- `catalog-snapshot.ts` (`npm run snapshot`): captures a COMPLETE per-patch snapshot →
  `patches/<version>/` = 81 raw tables (root) + resolved catalog incl. `stat-translations.json`
  (`resolved/`) + `_meta.json`. Captured `patches/0.5.4c/`.
- `catalog-reresolve.ts` (`npm run reresolve <version>`): re-resolves a snapshot's raw tables with
  CURRENT code via `DAT_TABLES`/`DAT_OUT` (now env-overridable in `tables.ts`) + seeded CSDs →
  `.cache/reresolve/<v>/`. Runs resolve.ts + resolve-monsters.ts, carries raw UniqueStashLayout+Words.

**Locked design decisions:**
- **Re-resolve raw tables with ONE codebase** = drift-free diffs (pure game change, no resolver churn).
  Proven: re-resolving 0.5.4c reproduces its as-extracted catalog 0/0/0 across all sections.
- **Uniques diff by EXISTENCE from the dat** (`UniqueStashLayout`→`Words`), which is exact. Do NOT diff
  unique **mods** (trade-crawl-sourced, un-attributable to a patch). The trade list lags the game +
  carries placeholders (showed `Ironbound` as 0.5.4c-new though dat had it in 0.5.4b; `INCOMPLETE`
  placeholder). See [uniques-feature](uniques-feature.md), [unique-crawl-pipeline](unique-crawl-pipeline.md).
- **Consecutive patch feed** (newest-first transitions), like `/passives/changes`.
- **Storage: snapshots in git** (~113MB raw → ~7MB zlib, 16×; consecutive patches delta to ~KB). Never
  pre-gzip (defeats git deltas). R2/object-storage ONLY for caching the big Steam-depot bundle
  downloads, never the snapshots.

**Depot-download archive location (2026-07-17):** the ~4.25GB of Steam-depot build downloads (all 10 builds)
lives at `C:\Users\redta\Documents\exiledata\depot-archive\<version>\Path of Exile 2\Bundles2\` — OUTSIDE the
repo so `.cache` cleanup / `git clean -xdf` can't wipe it (user: "keep everything so we don't ever have to
redownload"). catalog-backfill.ts reads `DEPOT_ARCHIVE` (in `dat-export/.env`); unset → falls back to the old
gitignored `dat-export/.cache/backfill`. Verified: re-running a backfill validates from the archive (0 bytes
downloaded) and reproduces the snapshot byte-identically. NOT on off-machine storage yet — R2 upload is the
still-open durability step (memory's locked decision: R2 for the big depot downloads, never the snapshots).

**Track B backfill — DONE & WORKING (2026-07-17).** DepotDownloader 3.4.0 at `C:\dev\tools\DepotDownloader`.
Full 0.5 line backfilled from Steam depots → complete snapshots `patches/{0.5.0,0.5.1,0.5.2,0.5.3,0.5.4,0.5.4b,0.5.4c}/`
(750MB) + 6-transition changelog `data/catalog-changes.json` (e.g. 0.5.2→0.5.3 = 178-armour rebalance;
0.5.4b→0.5.4c = nothing). Tooling: `catalog-backfill.ts` (`npm run backfill <ver>`), `depot-bundle-plan.ts`
(`plan`), `catalog-changelog.ts` (`changelog`). `manifests.json` maps version→Steam manifest id (0.5 line
labeled; 0.1–0.4 recorded by date, unlabeled). Steam login cached; `STEAM_USER` in gitignored `dat-export/.env`.
**Four hard-won backfill gotchas (all fixed):** (1) `-validate` always (pre-alloc + resume corruption →
index getFileInfo null); (2) download dir MUST contain the string "Path of Exile 2" or pathofexile-dat picks
PoE1 table layout (`Data/` vs `Data/Balance/`); (3) name-based filelist misses bundles (GGG packs by
hash-shard — a stat .csd can be in shaders.bundle.bin) → two-phase: index → `depot-bundle-plan` computes exact
89 bundles → download; (4) old builds predate config tables (AbyssStashTabLayout absent in 0.5.0) → plan writes
`present-tables.json`, backfill filters extract config + sets `DAT_ALLOW_MISSING=1` (tables.ts soft-read).
Download ≈336MB/build; transient bundles cached in `dat-export/.cache/backfill/` (~2.9GB, re-fetchable).

**Pre-0.5 backfill — SOLVED for 0.4.0 (2026-07-17) via CLIP-TO-WIDTH; era-schema plan ABANDONED.**
Root cause of old-build failure: pathofexile-dat computes each column's byte offset from TODAY's dat-schema
(`SCHEMA_URL` `latest`, format `version`===`SCHEMA_VERSION`===7) but strides each file by the file's OWN row
width. Old builds drift two independent ways:
- **Column drift (append-only).** Many tables had columns APPENDED over time (rows GREW). The schema is wider
  than the historical row, so appended-column offsets walk past the fixed-data section → `RangeError` / cross-row
  garbage. e.g. 0.4.0: AbyssBenchTicketTypes 53→69B, SoulCores 68→97B, GrantedEffectQualityStats 96→144B (+17
  more). The prefix is byte-identical; only the tail moved.
- **File layout changed 0.3.0→0.4.0.** Pre-0.4 = OLD PoE1-style layout: tables at `Data/<T>.datc64` (NOT
  `Data/Balance/`), CSDs at `metadata/statdescriptions` (NOT `data/statdescriptions`). Still PoE2 DATA
  (validFor:2 columns) — only the PATHS differ. Confirmed via `probe-layout.ts` on 0.3.0: 917 `data/*.datc64`,
  22 CSDs incl. all 7 resolve:stats needs.

**THE FIX (shipped, both mechanisms):**
- **`extract-tables-clip.ts`** (NEW) — a drop-in for the CLI's table export, built on the pathofexile-dat PUBLIC
  API (`bundles.js` + reader fns imported by direct file path to dodge `dat.js`'s import-time wasm fetch; durable
  across `npm ci`, NO node_modules patch). `.datc64` self-describes its fixed-row width (dat-file.js derives it
  from the `0xBB…` boundary), so it CLIPS each table's schema columns to the file's rowLength: keep columns while
  `offset+width ≤ rowLength`, drop the rest. Append-only drift ⇒ the retained prefix tiles the row EXACTLY —
  ASSERTED (`sum(kept widths)===rowLength`); if not (non-append drift, e.g. EndgameMapBiomes 112≠116) skip the
  table under `--allow-missing`. For current builds nothing clips → byte-identical to the CLI, so it safely
  replaces the CLI call in catalog-backfill for EVERY build. Args: `<steamDir> [outRoot] --allow-missing`;
  `DAT_SCHEMA_FILE` optional (defaults to network `latest`, version-gated). Validated on 0.4.0: 20 tables clipped
  exactly, data byte-correct (4265 bases etc.), and 0.4.0→0.5.0 diff is 100% real (0/521 armour null-flips; the
  changes are genuine defence/weapon-range rescales, gem `Repeatable` tag, affix roll rebalances).
- **Old-layout toggle** (`DAT_OLD_LAYOUT=1`) for pre-0.4: depot-bundle-plan AUTO-DETECTS layout (probe
  `Data/Balance/BaseItemTypes.datc64` absent ⇒ old) and writes `layout.json`; backfill reads it and passes
  `DAT_OLD_LAYOUT` to extract-tables-clip (table path `Data/` not `Data/Balance/`, schema stays PoE2) and
  resolve-stat-descriptions (CSD dir `metadata/statdescriptions`). No version list — index-driven.

**SHIPPED: 0.4.0→0.5.0 transition** in `data/catalog-changes.json` (now 7 transitions): Base +1132/−38/~747,
Gems +87/−2/~148, Affixes +1869/−14/~421, Uniques +31/−1. **Talismans note (CORRECTION to old skill note):** the
legacy `Talismans` DAT TABLE is empty (0 rows) in BOTH 0.4.0 & 0.5.4c — but talismans ARE a real weapon ItemClass
(`Talisman`/"Talismans", `Metadata/Items/Weapons/TwoHandWeapons/Talismans/…`), 25 bases in 0.4.0 → 32 in 0.5.4c
(the 6 added = Runeforged/Runemastered variants). Captured via BaseItemTypes+WeaponTypes, NOT the empty table.
Idols (`SoulCores/Talisman*`, ItemClass 104) are a SEPARATE thing (soul cores). ItemClass INDEX shifts between
builds (108→109) — diff keys on resolved identity, index-independent.

**0.1–0.3 OUTCOME (SHIPPED 2026-07-17, commit 5083362 extraction + UI data):** old-layout toggle worked.
- **0.3.0 = CLEAN, committed + chained.** Core data verified (category correct, 0/14253 non-ASCII mod names, 0.3→0.4
  diff all plausible: Socketable→Augment rune class rename, currency adds, gem tag adds). Only `WorldAreas` dropped
  (non-append drift) → monster area-level/rareMods absent (Monsters section was already 0/0/0 anyway).
- **0.1.0 + 0.2.0 = NOW RECOVERED via ERA SCHEMAS (2026-07-17), no longer excluded.** See the "ERA-SCHEMA RECOVERY"
  section below. (They were briefly excluded/gitignored/chainable:false; that's been REVERSED — committed + chained.)
- **Changelog 8→15→17 transitions.** catalog-changelog `chainable(b)` = honors `chainable:false` + requires
  `_meta.rawTables` to include core `Mods`. Synced to `exiledata-ui/data-src` (git-deployed).

**/changes UI is LAZY-LOADED (SHIPPED 2026-07-17).** The full changelog grows unbounded (~2MB, was embedded in the
prerendered /changes HTML via TransferState; 88% of bytes = 4 major-version jumps). SPLIT in `copy-catalog.mjs`
(NOT catalog-changelog — extraction/`data-src` still carry the monolith `catalog-changes.json` build input; the
split is build-time + client-fetch only): emits served `public/data/changes-index.json` (chain + per-section
summary COUNTS, ~5KB, prerendered) + `public/data/changes/<to>.json` per transition (heavy before/after arrays),
keyed by the `to` version. `ChangesService` loads the index TransferState-first (prerendered, no refetch) +
`loadTransition(to)` fetches+caches detail on FIRST expand (signal Map, immutable updates). `changes-page` renders
all transitions/sections collapsed from the index (counts instant) with loading/error states on expand. Kept
PRERENDERED (not CSR — CSR wouldn't shrink the download and loses SEO/first-paint; the split is the lever).
Result: prerendered /changes 2MB→79KB, payload no longer grows with patch history.
Update 2026-12-11: the standalone `/changes` route was RETIRED 2026-08-04 (ui `520e5d3`); the diff now
renders as the embedded `app-catalog-changes` component (`features/changes/catalog-changes.ts`, no
`changes-page.ts`) on `/notes/:version`. The split files (`changes-index.json`, `changes/<to>.json`) are
unchanged. Read `/changes` below as history.

**ITERATING ON /changes (resume ref — more refinements planned 2026-07-17).**
- FILES: `exiledata-ui/src/app/features/changes/` = `changes-page.ts` (component, all template inline),
  `changes.service.ts` (loads INDEX eagerly/TransferState + `loadTransition(to)` lazy+cached), `changes.models.ts`
  (types), `line-diff.ts` (word-level LCS). Data split + LINK-ENRICHMENT = `exiledata-ui/scripts/copy-catalog.mjs`,
  the block after `search.json` is written (search for "catalog changelog"; it runs late so searchRecords is complete).
- DATA FLOW: extraction `catalog-changelog.ts` → `data/catalog-changes.json` (monolith) → `npm run sync:ui` →
  `exiledata-ui/data-src/` (committed build input) → copy-catalog splits+enriches → served
  `public/data/changes-index.json` (~5KB, prerendered) + `public/data/changes/<to>.json` (lazy, per patch).
- ITERATE LOOP: edit page/service/copy-catalog → regenerate served data `node /c/dev/exiledata-ui/scripts/copy-catalog.mjs`
  → iterate on `ng serve` (npm --prefix /c/dev/exiledata-ui run start, :4200). VERIFY with `npm --prefix
  /c/dev/exiledata-ui run build` — **do NOT pipe build through `node`/anything (masks npm's exit code — a real
  failure once read as exit 0); check the raw log for `[ERROR]` + "Prerendered N routes".**
- GOTCHAS: strict `noUncheckedIndexedAccess` (every array/typed-array index is `T|undefined` → guard with `?? `,
  no non-null `!`). eslint `curly` (braces on every if/while) + `no-base-to-string` (don't `String(obj)`). Pre-commit
  hook = husky lint-staged (eslint --fix + prettier on staged) → commit in BACKGROUND; if it fails it reverts cleanly.
- STATE: 6 cleanup items DONE (efd0a79): version-line removed; unified inline diffs; 2-level collapse+chevrons;
  nested indent; item/gem/unique detail links; readable affix text. mod→specific-unique deliberately NOT done.
- REFINEMENTS DONE (4015bda, 2026-07-17): (1) RENAMES — differ (`catalog-diff.ts`) re-pairs a spurious add+remove
  into a `renamed` category (`{id,label,fromId,fromLabel}` + `summary.renamed`). Detection: curated overlay
  `dat-export/catalog-renames.json` for semantic renames (`{version=to,section,from,to}`; seeded Blood of the
  Karui→Warrior) + AUTO normalized-equal labels (all sections; caught Rondel De→de + re-keys like
  Pinnacle→BurningMonolith, Impale skill→support gem) + tiny-edit (≤2, existence-only/Uniques; caught Lavianga's
  Spirit→Spirits). Zero false positives across 17 transitions. Threaded through copy-catalog `enrichSection`
  (routes by NEW id) + UI models + violet badge + "old → new" render. (2) base-item label drops `(class)` unless
  `weapon||armour` (currency/jewellery/etc. name already says the type). (3) patch-header colored badges restored.
  (4) `line-diff.ts` now has `lineDiff()` → CHANGED-ONLY line hunks (nested weapon obj shows only the moved stat,
  not all 6) + adjacency spacing (two changed numbers "825"→"8 25"). (5) persistent dotted underline = link
  affordance. (6) per-section render cap (25 changed/50 listed) + "show N more" toggle (`fullSections` signal).
  NOTE: pushed 2026-07-17 (deploy = push; UI 4015bda, extraction 0fdc3ae) — live via Workers Build.
- 0.1/0.2 PER-PATCH GRANULARITY (DONE 2026-07-17, extraction f9c0def / ui 56c56df): backfilled **0.1.1** (Jan 16
  2025, manifest 3048308254353412051) + **0.2.1** (Jun 6 2025, manifest 6279511188214770000) via the EXISTING era
  schemas — the 0.1 schema covers the whole 0.1 line, the 0.2 schema the whole 0.2 line (NO per-build era schema
  needed after all; both held on builds they weren't generated against — clip-to-width exact, sane counts). Chain
  is now 0.1.0→0.1.1→0.2.0→0.2.1→0.3.0→… (19 transitions). 0.1.1 = balance/QoL refinement (small churn); Dawn of
  the Hunt content is 0.1.1→0.2.0. FINER granularity still possible if wanted (0.1.0b–e Dec hotfixes, 0.1.1d Feb
  Map Stash, 0.2.0b–g Apr) — same recipe: label the manifest-date row + `npm run backfill -- <ver>`. Env is ready:
  DepotDownloader C:\dev\tools\, STEAM_USER + DEPOT_ARCHIVE (C:\Users\redta\Documents\exiledata\depot-archive) in
  dat-export/.env; downloads ~150–220MB each, cached durably. See memory `local-dev-and-deploy` + skill catalog-extraction.

**/changes UI cleanup (SHIPPED 2026-07-17).** Two-level accordion (patches collapse, newest open, with a
+add/−rem/~chg tally; sections collapse within), rotating-chevron icons, nested indentation behind a left rule,
version-history line removed. Changed values render GitHub-style UNIFIED INLINE diffs (grey/red/green) via a
memoized word-level LCS (`features/changes/line-diff.ts`) — replaced the two-column before/after.
**LINK ENRICHMENT (baked at BUILD time in copy-catalog, NOT page-side — keeps /changes lean):** after
searchRecords is built, the changelog split attaches `route` (detail-page URL from the search index; ONLY
entities still in the current catalog resolve — removed/legacy get none) to Base Items/Gems/Monsters/Uniques
entries, and readable `text` (from affixes.json `lines`) to affix entries. Page renders routerLinks + `text||label`.
**KEY LINKING FINDINGS (for future/per-entity work):** search.json = `{records:[{id:"item:<Metadata>"|"item:unique:<name>"|"monster:…"|"aug:…", route}]}` — strip the type-prefix to map a diff entity id→route. Item detail
routes: `items/:view/:slug` (+ `items/gem/:slug`); uniques REUSE the item detail route. **mod→specific-unique is
NOT reliably joinable:** affix diff carries the dat `Mods.Id` (+ rendered `lines`); unique-mods.json is keyed by
`"<UniqueName>|<BaseType>"` with TRADE stat-ids (`explicit.stat_…`) + text — no shared key. Only fuzzy text-match
possible, and added/removed entries carry no text. So we did readability only. (`search.json` is ~716KB — do NOT
load it on the /changes page; that's why routes are baked in at build time.)

**SHIPPED (2026-07-21, ui `5058181` pushed) — per-ENTITY change history on detail pages.** "Patch history"
section at the bottom of item/unique/gem detail pages — the INVERSE of by-patch /changes. copy-catalog inverts
`catalog-changes.json` into newest-first per-entity lists keyed by the diff's own id (Metadata for base/gem,
name for uniques): base+unique → `public/data/history/items/<view>.json` (loaded by item-detail, skipTransfer);
gems folded into `gems/<slug>.json` (covers gem page + skill hub + support detail). Shared `<app-entity-history>`
(features/changes/entity-history.ts) reuses `/changes` `lineDiff` + a lifted-out `fmtValue` (line-diff.ts).
`removed` skipped (no detail page); Monsters inert; Affixes have NO detail page (out of scope). Renders nothing
when unchanged → drop-in unconditional; fits `@defer(hydrate never)` (baked into prerendered HTML, no client fetch).
`HistoryEntry` in changes.models.ts; `catalog.service.loadItemHistory`; `BaseItem.history` (gems only). Scope
decided by mapping resolved-catalog fields → catalog-diff SPECS: only sections WITH a detail page get history.

**BUG FOUND + FIXED via this feature (2026-07-21, extraction `b3c6272` local, ui data in `5058181`):** the
history surfaced a false "critChance 0→5 / weaponClass null→Bows" on 223 weapons at 0.2.1→0.3.0. Root cause: the
vendored **era dat-schemas** (`dat-export/era-schemas/schema-0.{1,2}.min.json`) left the PoE2 `WeaponTypes` entry's
columns **mislabeled/unnamed** — idx1 `Critical` (renamed to `CritChance` in current schema), idx2 unnamed
foreignrow (`WeaponClass`), idx7 unnamed i32 (`ReloadTime`). So pre-0.3 extraction dropped them and resolve.ts
filled 0/null → false diffs. **All three columns shipped in 0.1.0 with real values** (verified: crossbows
700–1100ms reload, 5/6/7% crit) — the table layout NEVER changed; only the community era-schema labels lagged.
Fix = name those columns on the PoE2 (`validFor & 2`) entry in both era schemas. `buildHeaders` picks the
`validFor & PoE2` entry, and column matching is by NAME (config asks `CritChance` etc.), which is why the rename
mattered. **[dont-declare-data-absent](dont-declare-data-absent.md) hit THREE times this session** — "not in table" / "reload absent in 0.1"
were both wrong; the data was under an unnamed/renamed column. Always check the PoE2 schema entry + name unnamed
columns before concluding absence.

**NEW-FIELD RULE (2026-07-26, learned adding `inherentSkills`).** Adding a dat table that feeds a
DIFFED section is never a one-patch change. The field exists only on the current patch, so the differ
reports it as a change on every affected entity at the newest transition (~250 phantom additions at
0.5.4c→0.5.4d). **Re-snapshotting only the endpoint does NOT fix it** — the other side still lacks the
field. Either exclude it from the `catalog-diff.ts` spec, or re-backfill the WHOLE chain. Unlike the
ascendancy diff (which worked off tables already in every snapshot), a new table needs
**re-EXTRACTION**, not just re-resolution. Done here: 19 builds from `DEPOT_ARCHIVE` (0 downloads) +
a 0.5.4c depot fetch + `snapshot -- 0.5.4d` from the live install + `changelog` → 20 transitions,
`0.5.4c→0.5.4d: no changes`, and real history (103 bases in 0.1 → 127 in 0.2.1 → 133 in 0.4 → 250 in
0.5.0; 33 base-item entries incl. Bucklers splitting from Shields at 0.1.1→0.2.0).
- **⚠️ `catalog-snapshot` `rmSync`s `patches/<version>/` first.** Every resolved file a snapshot should
  carry MUST be produced by a step inside `catalog-backfill` — anything added out-of-band is destroyed
  on the next re-backfill. `resolve-ascendancies-diff` was exactly that (added by a one-off scratchpad
  script); a chain re-backfill would have silently wiped ascendancy history from all 21 patches. It is
  now a step in catalog-backfill. Check this before ANY chain rebuild.
- **A batch driver must use `node --env-file-if-exists=.env catalog-backfill.ts`** (what `npm run
  backfill` does). Without it `DEPOT_ARCHIVE`/`STEAM_USER` are unset and DepotDownloader falls back to
  an anonymous login → instant "App 2694490 is not available from this account" on every build.
- The `[drift-exposed: archived resolve]` warning on the 14 pre-0.5.1 transitions is expected and safe
  *when the whole chain was just re-backfilled by one codebase* — reresolve can't redo era-schema/
  old-layout builds, so it falls back to the stored `resolved/`, which is current by construction.
  **⚠️ That caveat is LOAD-BEARING and is currently VIOLATED — see the 2026-07-31 section below.**

## 2026-08-12 — ✅ THE CONFIG-GROWTH REGRESSION IS CLOSED. driftExposed = 0 on all 22 transitions.

The `backfill:chain -- --stale` run that was left in flight at the 2026-08-09 compaction had actually
COMPLETED; its output was sitting uncommitted. It re-extracted all 21 archived snapshots with the tables
`config.json` had grown since each was captured (Affliction\*, Brequel\*, Ritual\*, AtlasClassPassive\*,
PassiveSkillTree\*, BlightCraftingItems, EndgameMapContentFrameType). Verified harmless: re-resolved
counts are IDENTICAL to the archived ones (4490 bases / 11709 affixes / 890 monsters on 0.5.4c-e), so it
is table coverage + provenance only. `npm run changelog` then re-resolved **all 22 snapshots `ok`** with
**zero fallbacks** — confirmed in the JSON (`driftExposed: 0`), not inferred from the log.

⚠️ **The rmSync trap (trap 2 below) FIRED AGAIN, and is the thing to check first next time.**
Re-snapshotting 0.5.4d and 0.5.4e deleted **62** resolved files that no step inside `catalog-backfill`
regenerates (patch-notes, unique-mods\*, skilltree\*, skills, atlas, quests, gem-hover, pob-uniques …) and
truncated both `_meta.json` `resolved` lists to the 6 the driver does produce. Repair that worked:
`git checkout --` the `--diff-filter=D` paths, then rebuild each `_meta.resolved` array from the actual
directory listing (restored 0.5.4d 6→32, 0.5.4e 6→42, matching HEAD exactly). **`backfill:chain` is
supposed to exit 1 when it deletes tracked `patches/` files — it did not surface here, so check
`git status --diff-filter=D` yourself after any chain run.**

## 2026-07-31 — snapshots go stale as config GROWS; the 0.5 line was rebuilt, pre-0.5 was not

**≪ SUPERSEDED — this "open problem" was CLOSED 2026-08-12, see the section above. Kept for the
mechanism, which recurs every time `config.json` gains a table. ≫**

Found while refreshing to 0.5.4e (ext `fbc8da3`, `e37d609`, `fbcc449`; ui `f846a29`, `e3ca7f5` — all pushed).

**Cause — config growth, NOT resolver drift.** `catalog-reresolve` aborted on EVERY snapshot except the
new one, because `resolve.ts` hard-reads every configured table and the snapshots predated recent config
additions (first casualty: `ThreeToOneRecipes`, added for /vendor-recipes). Snapshots held 84 tables
against a config now wanting 142 — `config.json` grew 84 → 142 in a few DAYS. So all 21 transitions fell
back to archived `resolved/`, and the newest reported four phantom `MemoryLine*Map` affix changes whose
only delta was a 7th line from `Stat7`/`Stat8` (added to config AFTER the 0.5.4d snapshot but BEFORE the
shipped 0.5.4d data was resolved). **This recurs every time a table is added.**

**Not fixable via `DAT_ALLOW_MISSING` in reresolve:** `tables.ts` and `resolve.ts` both state missing
TABLES are always fatal by design ("a silently skipped table would corrupt the catalog"); that flag is
opt-in for the backfill path, which also filters config to present tables. Tolerating them would just
move the phantom to whichever new tables feed a diffed section.

**Done:** re-backfilled `0.5.0 → 0.5.4c` from `DEPOT_ARCHIVE` (0 downloads, ~55s each) + one 115 MB depot
fetch for **0.5.4d**, the only 0.5-line build missing from the archive. Drift-exposed 21 → 14;
`0.5.4d→0.5.4e` now correctly reads **no changes** (verified independently: re-resolved both sides and
diffed → 0/0/0 across all six sections).

**⚠️ STILL OPEN — the phantom was RELOCATED, not removed.** Rebuilding only the 0.5 line left
`0.4.0l → 0.5.0` comparing an OLD-codebase 0.4.0l against a NEW-codebase 0.5.0. Measured: that
transition's Affixes went `1664/11/**417**` → `1664/11/**421**` — four fresh seam artifacts. Better in
practice (moved off the newest, most-viewed transition onto an old major jump) but it is the chain rule
biting exactly as documented: *fixing one endpoint pushes the phantom to the next un-rebuilt seam.*

**The 13 remaining builds:** `0.1.0, 0.1.1, 0.2.0, 0.2.1, 0.3.0, 0.3.0b, 0.3.0c, 0.3.1, 0.4.0, 0.4.0b,
0.4.0c, 0.4.0d, 0.4.0l` (driver pattern: a node script spawning `npm run backfill -- <v>` per version,
cwd `dat-export`). Then clear `.cache/reresolve` and run `changelog`.
⚠️ **I claimed these were "0 downloads, ~12 min". That was WRONG — see the audited section below;
it is ~442 MB.** Read that before starting.

**⚠️ TWO TRAPS, both cost real time today:**
1. **The reresolve cache is keyed by a hash of the RESOLVER SOURCES, not by snapshot content.**
   Re-backfilling a snapshot does NOT invalidate it, and a stale `.cache/reresolve/<version>._failed`
   marker stops the chain EVER retrying that build. **Always `rm -rf .cache/reresolve` after touching
   snapshots** or the regen silently reuses the old wrong answers and the fix looks like it failed.
2. **`catalog-snapshot` rmSync's `patches/<version>/`, so re-backfilling DELETES archived `resolved/`
   files the backfill driver doesn't produce.** Re-backfilling 0.5.4d dropped 26 of them, including
   `unique-mods*`/`unique-sources` (trade crawl), `pob-uniques`, `patch-notes` and the art manifests —
   **none recoverable by re-resolving raw tables.** Restored from git (0.5.4d now = 143 raw + full 32-file
   `resolved/`). **Check `git status` for deletions after any re-backfill and restore them.** Note the
   restore reverts the driver's 6 regenerated resolved files too; harmless, since a snapshot that
   re-resolves doesn't use its stored fallback — but re-verify the diff afterwards (I did: still 0/0/0).

## 2026-07-31 (later, AUDITED) — THREE failure modes, measured. Read this before any chain rebuild.

Built `npm run archive:verify` (`verify-archive.ts`) + `npm run depot:auth` (`check-depot-auth.ts`) and
made the bundle plan config-independent. The audit overturned two things I had asserted.

**#1 The DEPOT ARCHIVE was itself CONFIG-GATED — this is the one I got wrong.** `depot-bundle-plan.ts`
resolved the download list from `config.tables` **as of download time**, so the archive is only as
complete as the config it was planned against. Measured against today's 142-table config, the 13 pre-0.5
builds are short **80 bundles ≈ 442 MB** (0.2.x ~81 MB each, 0.3.x ~65 MB, 0.4.x ~4 MB, 0.1.x ~0). The
0.5 line reads 0 missing ONLY because today's re-backfill topped it up. **So "we archive everything so we
never redownload" was never true.** *A durable archive planned from mutable config is not durable.*
- **FIX A (SHIPPED):** the plan now covers **every `.datc64` in the table dir**, not `config.tables`.
  A build has ~1020 dat tables but they pack into only ~120 bundles vs 78 for the configured 142 →
  **+42 bundles / +38 MB on 265 MB (~14%)** per build; ~1115 MB one-time across all 22 builds (that
  figure INCLUDES the 442 MB above). Adding a table to config now never needs the network again.
  `present-tables.json` stays config-scoped on purpose (backfill filters the extract config with it).

**#2 Snapshots are config-gated too — this is what actually breaks the changelog.** `patches/<v>/` holds
only the tables extracted at snapshot time: pre-0.5 carry **63–78** raw tables vs 142 configured (0.4.0's
build HAS 130 of them — 52 were extractable and simply weren't extracted). `tables.ts` is explicit that
`--allow-partial` (which `catalog-reresolve` DOES pass) **never skips tables**; only `DAT_ALLOW_MISSING`
does, and reresolve didn't set it. So ONE absent table aborted the whole re-resolve → fall back to stored
`resolved/` → drift.
⚠️ **I first said "17 of 22 snapshots cannot be re-resolved". That was WRONG** — it counted snapshots
missing a *configured* table, but the binding constraint is only the tables the **three resolvers
catalog-reresolve actually runs** read (`resolve.ts`, `resolve-monsters.ts`, `resolve-ascendancies-diff.ts`).
Ground truth from running it: **0.5.3 re-resolves fine** (its one gap, `Expedition2Recipes`, is read only
by `resolve-expedition.ts`, which reresolve never runs), and **0.5.0 was blocked by exactly ONE table**
(`AbyssStashTabLayout`). *Don't infer "can't re-resolve" from a table count — run it.*

**#3 The supported diff range is ERODING FROM THE BOTTOM (new — nothing recorded this).** Re-extracted
0.5.3 in isolation: `extract-tables-clip` **silently skips `Expedition2Recipes`** — "unreadable (offset
drift — likely a mid-row column-width change)". The table IS in 0.5.0–0.5.3's index and its bundle is
archived; today's community schema just can't read that build's row layout. **Consequence: re-backfilling
0.5.0–0.5.3 can never fix them** — the snapshot stays 141/142, reresolve still aborts, re-running never
converges. And the skip is **stdout-only** (`extract-tables-clip.ts` ~L286), so downstream cannot tell
*absent in this build* from *unreadable* from *config grew*. All three look like one missing file.
As the schema keeps moving, more tables will fall into this on more builds.

**FIX B (SHIPPED `a370579`) — the three-way distinction, not blanket tolerance.** `extract-tables-clip`
now RECORDS its skips (they were stdout-only) → `_extract-report.json`; `catalog-snapshot` folds them into
`_meta.json` as `tablesAbsentInBuild` / `tablesUnreadable`; `catalog-reresolve` consults them via the
shared `snapshot-gaps.ts`. Key design points, each load-bearing:
- Tolerance is **scoped** — new `DAT_ALLOW_MISSING_TABLES=A,B` allowlist in `tables.ts`, NOT the blanket
  `DAT_ALLOW_MISSING=1`. An unexpected gap still hard-fails *mid-run*, so correctness doesn't rest on a
  pre-check having been run.
- **`absentInBuild` is safe even for a DIFFED section** — this reverses my earlier reasoning. For a build
  that never had the table, `[]` IS the truth: `AbyssStashTabLayout` feeds base-items' `stashMechanic`
  (diffed), and resolving 0.5.0 with it empty makes the diff correctly show Abyss *arriving*. What must
  never be tolerated is **`unreadable`**, where rows exist and `[]` is a lie. So the guard isn't
  "don't tolerate diffed tables", it's "don't tolerate unreadable ones".
- `snapshot-known-gaps.json` carries hand-verified entries for the 4 snapshots predating the report
  (0.5.0–0.5.3). **Prefer deleting entries over growing that file** — a re-backfill makes one redundant.
- **The audit and the decision now share one classifier**, because they had already disagreed:
  verify-archive asserted 0.5.0–0.5.3 "will abort" while 0.5.3 re-resolves fine. It now separates
  **short** (completeness) from **blocked** (actually stops re-resolve).
Verified both directions: 0.5.0 now re-resolves; 0.4.0l still refuses, naming all 64 unexplained tables
and the command that fixes it.

## 2026-07-31 — DONE: full top-up + chain rebuild. Drift-exposed 21 → 5.

Commits `b95c2fd` · `a370579` · `6e044f3` · `e68c5c6` · `0199bea` (extraction; **pushed** 2026-07-31 along
with `b32462f` · `c8b07a0` below — `fbcc449..c8b07a0`).

**Archive top-up: `npm run archive:topup`** — 570 bundles, **~1.09 GB**, 0 still missing (the verifier's
~1113 MB estimate was accurate). Uneven by era, worth knowing: 0.4/0.5 builds wanted ~21–25 MB each, but
**every 0.2/0.3 build wanted ~130 MB** — each was missing one large shared bundle. It is a
DOWNLOAD-ONLY tool on purpose (no extract/resolve/snapshot) because re-backfilling merely to top up a
download would risk trap 1 below. **The archive is now complete against the config-independent plan, so a
chain rebuild is genuinely 0 downloads — verified: the 13-build rebuild reported `Total downloaded: 0
bytes` and took 15.7 min.**

**`npm run backfill:chain`** replaces the driver hand-rolled in scratchpad three times: `--stale` selects
builds whose snapshot actually blocks re-resolve (shared classifier, so it agrees with `archive:verify`),
`--dry-run` shows the selection, and it encodes BOTH traps — clears `.cache/reresolve` by default and
diffs git afterwards, exiting 1 if the run deleted tracked `patches/` files (0 this time; pre-0.5
snapshots only carry the 6 driver-produced resolved files, so trap 1 mainly threatens 0.5.4c/d/e).

**⚠️ THE BUG THAT ALMOST WASTED THE WHOLE REBUILD — Fix B's first version fixed the wrong half.** After a
complete re-backfill, the chain was STILL 13-of-21 drift-exposed. Cause: `catalog-backfill` filters the
extract config down to `present-tables.json` **before** calling the extractor, so a table the build
genuinely predates is dropped and **the extractor never sees it and cannot report it**. Only the bundle
PLAN knows. 0.4.0l went 64 unexplained → 12, and those 12 were exactly its 12 absent-from-build tables.
Fixed (`e68c5c6`) by passing them through `DAT_ABSENT_TABLES` → `catalog-snapshot` merges BOTH sources.
**Lesson: when a pipeline stage filters its own input, the downstream record of "why" must come from the
stage that did the filtering, not the one that ran afterwards.**

**RESULT after re-running the chain + `changelog`:**
- **drift-exposed 21 → 5**
- **`0.4.0l → 0.5.0` Affixes back to `~417`** from the phantom `~421` — the seam artifact is gone
- `0.5.4b→c→d→e` all still correctly "no changes"

## 2026-07-31 — FINISHED: TWO-SCHEMA EXTRACTION. **driftExposed = 0 on all 21 transitions.**

Commits `b32462f` (tooling) + `c8b07a0` (8 rebuilt snapshots + changelog). **Neither schema alone can
extract a historical build** — that is the whole insight, and either one used alone loses tables silently:
- **CURRENT schema** knows every configured table but its layout has drifted mid-row for old builds
  (0.3.x `WorldAreas`: 51 columns then vs 82 now) → unalignable → table refused.
- **ERA schema** has the right layout but predates newer TABLES the build already shipped — 0.1.0 lists
  **13**, incl. `ThreeToOneRecipes` / `WieldableClasses` / `GoldBaseTypePrices` / `MonsterCategories`,
  all of which EXIST there and are read by resolvers.

So `extract-tables-clip` takes `--fallback-schema` and retries **per table** when the primary can't
produce it. Symmetric pairing, wired in `catalog-backfill` from manifests: era-primary builds (0.1/0.2)
fall back to `_schema.min.json`; current-primary builds (0.3.x) fall back to `era-schemas/schema-0.3.min.json`
via a new manifests field **`fallbackSchema`**. Result: **66 tables recovered**, `tablesUnreadable` empty
on all 8 rebuilt builds, and every pre-0.5 snapshot now holds EVERY table its build has (0.1.0 63→104 =
104/104 present; 0.3.x 74→119 = 119/119).

**⚠️ A MISLABEL I INTRODUCED AND THEN FIXED — worth remembering as a category error.** `notInSchema` was
merged into `tablesAbsentInBuild` ("empty is truth"). It isn't: the backfill filters build-absent tables
out BEFORE extracting, so anything reaching the extractor **exists** — `notInSchema` means *we failed to
read it*. Merging it silently resolved 13 populated tables to `[]` and reported the result as drift-free.
It now sits with `unreadable`. **Test for this class of bug: if a bucket says "empty is the truth", prove
the file is actually absent — don't infer it from "we produced nothing".**

**Era-schema column naming (reusable recipe).** The 0.3 schema left 6 `WorldAreas` columns unnamed, which
would have dropped them → `resolve-monsters` reads 5 → false Monsters diffs. Named them via an alignment
verified against the current schema: **era index = current index + 2** from `LoadingScreens` on, agreed by
6 independent named anchors (LoadingScreens 10/8, Topologies 14/12, ParentTown 15/13, Bosses 19/17,
AreaMods 27/25, Tags 35/33) — today's schema dropped two i32 columns at 8–9. `Bosses` was just a rename of
`Bosses_MonsterVarietiesKeys`. **Naming moves no offsets** (an array column is a fixed {count,offset} pair),
so this only changes which columns get emitted. Vendored from dat-schema `@f681d9d` (2025-09-19).
**VALIDATE SEMANTICALLY — a wrong mapping yields plausible garbage, never an error:** IsHideout true for 64
areas and **all 64** have "hideout" in their Id; IsMapArea picks MapSpiderJungle/MapVoidReliquary; `G1_1 →
The Bloated Miller` is really that Act 1 boss; 0 out-of-range monster refs. **And cross-check suspicious
signals against the CURRENT build before calling them bugs** — MaxLevel=100 everywhere, empty `Monsters_`
lists, populated `Bosses_` all reproduce on 0.5.4e, so they are game facts.

**Where the 0.3.x "honest" fallbacks went.** They were real (`WorldAreas` unreadable + read by
resolve-monsters ⇒ correct hard-fail), and the fallback schema removed the cause rather than tolerating it.
Nothing on this chain is outstanding now; `driftExposed: 0` verified in the JSON, not inferred from logs.

**DepotDownloader auth is fine and long-lived (checked 2026-07-31).** Session store is
`%USERPROFILE%\depots\.DepotDownloader\depot.config` — **last written 2026-07-17 and still valid two
weeks later**, so there is no monthly re-login to plan around. `npm run depot:auth` probes it in ~20s via
`-manifest-only` (needs the depot key, downloads no content) with **stdin ignored** so an expired session
EOFs instead of hanging a batch. It judges on `Got depot key … result: OK`, not the exit code.

**DRIFT LESSON (critical for any changelog regen):** the differ reads each snapshot's STORED `resolved/`, so the
whole chain must be resolved by ONE codebase or resolver-code churn shows as fake game changes. Re-backfilling only
the era builds (today's resolver) vs 0.3.0+ (2026-07-17 resolver) injected ~126 fake gem/affix diffs at 0.2.1→0.3.0
(Gems 395→493). Fix = re-resolve the ENTIRE chain: re-backfilled every archived build 0.1.0–0.5.4b from
`DEPOT_ARCHIVE` (0 downloads) + **re-snapshotted 0.5.4c from the live extraction** (`npm run snapshot -- 0.5.4c`;
it's the chain endpoint, NOT archived, and its snapshot was stale by 381 items). Result: 0.2.1→0.3.0 Base Items
441→228, all remaining weapon changes real, and real crit rebalances now surface (Crumbling Maul 5→8% in 0.4.0);
gem drift removed chain-wide. Re-resolving also folded in this session's gem-tooltip resolver improvements.
Batch driver: scratchpad `rebackfill-chain.mjs` (spawns backfill per version, cwd=dat-export).

**CORRECTION to earlier note:** exiledata-extraction now HAS a git remote (origin github.com/josh-dastmalchi/
exiledata-extraction). This fix committed LOCALLY only (b3c6272) — did NOT push extraction (unconfirmed policy);
UI ships the data via `data-src` → push as usual. lint-staged hook exists but does NOT prettier the 750MB patches/
(narrow match) — commit completed fine without background.

**Pre-0.5 broken into per-patch LETTER versions (SHIPPED 2026-07-17).** PoE2 versioning (from Game8 patch notes +
repoe-fork/poe2 commit build strings): player version = engine `4.A.B`→`0.A.B`; the 4th build segment = hotfix
LETTER (confirmed 0.5.4/b/c = 4.5.4.1/2/3).
- **0.3:** 0.3.0 → 0.3.0b → 0.3.0c → **0.3.1** (real minor). Old-layout, extract CLEAN via toggle.
- **0.4:** GGG NEVER bumped the minor — engine stayed `4.4.0` all league; patches were LETTERS 0.4.0b…0.4.0l.
- **0.5:** real minor bumps `4.5.1`–`4.5.4` (why 0.5 already had per-patch granularity).
- Chain: `0.3.0→0.3.0b→0.3.0c→0.3.1→0.4.0→0.4.0b→0.4.0c→0.4.0d→0.4.0l→0.5.0→…→0.5.4c`. manifests.json labels
  each version's LAUNCH build (earliest manifest ≥ patch date; depot pre-upload can be −1 day). 7 new snapshots
  backfilled, ALL validated clean (Iron-Greaves category + ASCII mod names). Highlights: 0.3.0→0.3.0b = 106 affix
  changes; 0.4.0b→0.4.0c = +195 affixes.
- **Middle 0.4 letters 0.4.0e–0.4.0k (Feb–Apr) NOT broken out**: don't map 1:1 to SteamDB manifests (gaps+doubles)
  AND the collapsed `0.4.0d→0.4.0l` diff is net +1 affix ⇒ negligible (bugfix hotfixes). To add later: pin each
  letter's exact date from Game8 per-patch pages (`game8.co/games/Path-of-Exile-2`). repoe-fork lags GGG a few
  days — use it for build-string shape, not exact dates. `probe-layout.ts` was temp (deleted).

**0.1/0.2 ROOT CAUSE — PRECISELY DIAGNOSED (2026-07-17), byte-level:** the current dat-schema has columns
added/removed/REORDERED in the MIDDLE of tables vs these old builds. clip-to-width only trims TRAILING appended
columns (schema wider than file) — it does NOTHING when the file is WIDER than the schema (columns removed since),
and can't realign a mid-row insertion/removal. Two failure modes, both proven:
- **0.2.0 = SILENT wrong values.** `ItemClasses` row is 182B (0.2.0) vs 150B (current schema). The correct
  `ItemClassCategory` value sits at byte offset **@32** in 0.2.0 (Boots=21, Gloves=20, Helmet=23, Ring=8 — all
  correct there) but the current schema reads it at **@16** → it reads a since-REMOVED ~16B column's value
  (Boots→1="One Hand Mace", Gloves→0="Flask"). File-wider-than-schema ⇒ no clip ⇒ no tiling-assertion trip ⇒
  silent. (Verified by dumping raw fixed-row u32s per offset.)
- **0.1.0 = RangeError crash.** `Mods` 657B vs 653B schema, `GrantedEffects` 261B — small mid-row structural
  diffs shift ARRAY columns' {count,offset} slots, so their variable-section pointer reads out of bounds → crash
  (extract-tables-clip catches it → skips the table → 0 affixes/0 gems).
**ERA-SCHEMA RECOVERY — DONE & SHIPPED (2026-07-17).** The identity of the removed 0.2.0 column: `ItemClasses`
had `TradeMarketCategory` (16B foreignrow) at @16, deleted since → shifted ItemClassCategory @32→@16. Fixed by
extracting each old build with the dat-schema AS IT WAS then:
- **How to regenerate an era schema:** `git clone https://github.com/poe-tool-dev/dat-schema` → `git checkout
  <era-commit>` → `npm install` → `npm run generate` (= `tsc --noCheck && node dist/cli.js`) → writes
  `schema.min.json` to cwd. Schema SOURCE is `.gql` (`dat-schema/_Core.gql`); `SCHEMA_VERSION` has been 7 since
  ≥Feb-2025 so era builds are parser-compatible. Find era commits via GitHub API
  `commits?path=dat-schema/_Core.gql&since=…&until=…`.
- **Vendored:** `dat-export/era-schemas/schema-0.1.min.json` (dat-schema @3f1d268, Feb-2025, for 0.1.x) +
  `schema-0.2.min.json` (@634a223, May-2025, for 0.2.x). ~1.4MB each, prettier-ignored (`era-schemas/`).
- **Wiring:** manifests.json build gets `eraSchema: "era-schemas/…"`; catalog-backfill passes it to
  extract-tables-clip via `--schema=<abs>` (also honored as `DAT_SCHEMA_FILE` env). extract-tables-clip now
  TOLERATES columns/tables absent from an older schema under --allow-missing (newer mechanics) instead of
  hard-failing. clip-to-width still layers on top (harmless when the era schema already matches).
- **Result:** 0.1.0 = 8222 affixes / 487 gems (was 0/0); 0.2.0 categories correct (Boots→Boots), WorldAreas
  reads; both Iron-Greaves→Boots, implicits render, 0 non-ASCII mods. 0.2.0→0.3.0 diff lost its ~1959 nonsense
  category flips. Chain now `0.1.0→0.2.0→0.3.0→…→0.5.4c` (17 transitions). 0.1/0.2 un-gitignored + committed.
- **To extend earlier/other broken builds:** same recipe — pick an era commit near the build date, regenerate,
  vendor, add `eraSchema`. (Alternative never needed: pathofexile-dat's `analyzeDatFile` wasm auto-detects
  column boundaries from data — more code, era-schema was enough.) Note 2 minor tables (ClientStrings2,
  MonsterCategories; +WieldableClasses in 0.1) weren't in the era PoE2 schema → skipped (non-core).

**COMMIT GOTCHA:** the extraction repo's lint-staged pre-commit hook git-stashes the whole working tree; with
the ~750MB `patches/` snapshots that's slow — a foreground commit hit the 3-min tool timeout and ORPHANED the
hook (stuck `git stash apply`, stale `.git/index.lock`). Fix: ensure lint passes first (`npm run lint`), then run
`git commit` in the BACKGROUND (no timeout to kill it mid-hook). Recovery if orphaned: kill lint-staged/git orphan
PIDs, `rm .git/index.lock`, changes are safe in the `lint-staged automatic backup` stash.

**SHIPPED 2026-07-17:** feature committed across exiledata-extraction (tooling+catalog+snapshots),
exiledata-ui (/changes view + data-src), exiledata-assets (0.5.4c art). UI ships via git push (Cloudflare).
- **Track C — `/changes` UI**: clone the mature `/passives/changes` stack in `exiledata-ui`
  (`passives-changes-page.ts` + `skill-tree.service.loadChanges` + copy-catalog `changes.json` block).
  Sectioned by entity type; uniques labeled existence-only. See [skilltree-feature](skilltree-feature.md), [nav-restructure](nav-restructure.md).
- Wire a `catalog-changes.json` emitter (consecutive transitions across all committed snapshots) +
  copy-catalog staging. Documented in the `catalog-extraction` skill (Step 6 + Patch-diffing section).

## 2026-08-04 — driftExposed is now SURFACED in the UI (3 ui files, uncommitted at time of writing)

The flag existed in the data and nothing rendered it, and `changes.models.ts` flatly asserted the whole
dataset was "drift-free" — true of the chain as it stands (0 of 21), false as a property of the DATASET.
That distinction is the point: a snapshot stops being re-resolvable the moment the extraction config gains a
table it predates, so drift returns on its own, silently, as fake balance changes.

- `copy-catalog.mjs` forwards `driftExposed` into `changes-index.json` only — every rendered header and
  caveat reads the index; the per-transition detail files hold arrays, not claims about the arrays.
- `CatalogChanges` renders a caveat line OUTSIDE the collapse, so a flagged transition warns while
  COLLAPSED — the counts are the only thing visible then, and they are exactly what may be wrong.
- Wording avoids the word "drift": "changes in how we read the game data, not only changes to the game".
- ⚠️ **Verifying a branch no data currently triggers:** flag one transition in the SERVED
  `public/data/changes-index.json`, fetch the dev server's SSR HTML (proves it's in crawlable output, not
  post-hydration), assert an UNflagged version stays quiet, then restore and check byte-identical. Don't
  claim a zero-instance code path works without doing this — nothing else exercises it.
- The comment in changes.models.ts now states drift is a property of each TRANSITION. Keep it that way.

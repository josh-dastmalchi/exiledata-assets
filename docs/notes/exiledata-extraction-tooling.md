---
description: "How to run the exiledata-extraction dat tooling on Windows + recurring gotchas (Node 24, EBUSY, schema validFor, PowerShell heredoc)"
type: reference
updated: 2026-12-23
---

# Exiledata extraction tooling

Operating the PoE2 dat pipeline in `c:\dev\exiledata-extraction\dat-export` (and the UI build). These cost real time before they were learned.

- **Run `npm`/`node` bare — do NOT prepend a PATH/fnm prefix.** System `node` is v24.18.0 / npm 11.7.0 on PATH (`/c/Program Files/nodejs`), satisfying every repo's `.node-version` = 24. The old `$n24=…; export PATH=…; npm …` dance is obsolete AND harmful: it turns the command into a compound string that no longer matches the `Bash(npm *)`/`Bash(node *)` allowlist, so it prompts every time. Just `npm run build`, `npm run lint`, `node script.ts`.
- **Fresh clone checklist (2026-12-23).** `npm ci` in `dat-export` and `exiledata-ui` first (ERR_MODULE_NOT_FOUND
  otherwise). Gitignored and so absent: `.env` files (deploys, trade crawl), `.cache/`, `tables/`, `C:/dev/tools`
  (DepotDownloader) and the `C:/dev/poe2-skilltree-export` clone the tree vendoring reads. The 1.0.1 run used system
  node v26.15.0 without trouble, though `.node-version` says 24.
- **Run `extract:templates` every patch**, before `resolve`: it is not in the skill's step list and went stale 0.5.5 to 1.0.1.
- **Bundle scripts are slow because `pathofexile-dat` finds files and directories by linear scan** (about 0.16 s per
  file). A hashed lookup gave a sha256-identical `stat-translations.json`; adding one to `bundle.ts` is a worthwhile follow-up.
- **`extract:tables` → `EBUSY: rmdir tables/English`** when any shell's cwd is inside `tables/` (it deletes the dir first). The Bash tool's cwd persists across calls and drifts there during inspection — `cd /c/dev` (out of it) before re-extracting.
- **Commit via the Bash tool with a `<<'EOF'` heredoc.** PowerShell here-strings (`@'…'@`) and `<<'EOF'` are parse errors in the PowerShell tool. Run `npm`/build there, but author commit messages in Bash.
- **Schema `validFor` 1/2/3 = PoE1/PoE2/both.** pathofexile-dat fetches the community schema (poe-tool-dev/dat-schema); a table can have two layouts with different column names (PoE1 `SkillGems.BaseItemTypesKey` vs PoE2 `BaseItemType`). Use **validFor:2** columns or extract fails. Some schema tables aren't in the PoE2 bundle (e.g. `IndexableSkillGems`) → "File no longer exists".
- **⚠️ 250 table names appear TWICE in the schema (one row per game).** In an ad-hoc probe,
  `schema.tables.find(t => t.name === 'MonsterVarieties')` grabs the **PoE1** layout and decodes
  plausible-looking GARBAGE at the wrong offsets — the tell is mojibake where strings should be
  (`뮻뮻뮻뮻Any` instead of `Feral Primate`), NOT an exception. Always
  `.filter(t => t.name === x).sort((a,b) => (b.validFor & 2) - (a.validFor & 2))[0]`. Cost ~20 min
  on 2026-07-28 before the mojibake was recognised for what it was.
- **⚠️ A schema `ref` is a community GUESS, not ground truth — a wrong one yields plausible nonsense.**
  `Characters.StartSkillGem` is typed `foreignrow → SkillGems`; read that way Warrior starts with "Called
  Shots" (a Deadeye ascendancy meta skill) and 5 of 12 rows index past the end of `SkillGems`. It actually
  indexes **`BaseItemTypes`** — redirected, every PoE2 class resolves correctly (Warrior/Rolling Slam,
  Sorceress/Spark, Monk/Falling Thunder), and the 4 PoE1 anchor rows land on `[DNT-UNUSED]` skills, which
  is the confirmation. **When a foreign-row join produces plausible-looking nonsense, try the other obvious
  target before concluding the data is broken** (`BaseItemTypes` is the usual real target for anything
  item/gem-shaped). Guard the redirect with a range check that throws. Sibling lesson to the validFor
  duplicate-name trap above: both decode *silently*, so the tell is always semantic, never an exception.
- **`.ot` object templates are a SECOND data source, not covered by the table catalog.** `Metadata/**/*.ot`
  in the bundle, **UTF-16LE**, sectioned (`Life { corpse_usable = false }`), and every one `extends` a
  parent so values must be resolved up the chain. **The bundle path index stores these paths lowercase** —
  filtering on `Metadata/Monsters/` returns 0 of 2,692 files; use `/^metadata\/monsters\//i`. Read them
  with `loadPathIndex` + `getDirContent(dir, pr, idx.dirsInfo)` (note the arg order — `getDirContent(pr, idx, dir)`
  throws a DataView error). `extract-monster-templates.ts` is the worked example. See
  [monster-data-investigation](monster-data-investigation.md) for what was found there.

- **Quality gate (added 2026-07-11):** `dat-export/` now has ESLint (flat `eslint.config.mjs`,
  typescript-eslint, relaxed for the `any`-heavy strict:false scripts, prettier owns formatting) +
  a **husky/lint-staged pre-commit** hook + `npm run check` (= `typecheck && lint && format:check`;
  update 2026-12-11: plus `node check-nul.ts`, ext `8924944`).
  Run `npm run check` before committing; the hook auto-runs `eslint --fix` + prettier on staged
  `*.{ts,mjs}`. **Husky subdir wiring:** package.json is in `dat-export/` but `.git` is at the repo
  root, so `prepare` = `cd .. && husky dat-export/.husky`, hooksPath=`dat-export/.husky/_`, and
  `.husky/pre-commit` does `cd "$(dirname -- "$0")/.." && npx lint-staged`. Generated dirs
  (`tables/`, `recon-snapshots/`, `.cache/`, `../data/`) are in `.prettierignore`.
- **Common footgun `check` catches:** `new Map(rows.map(r => [k, r]))` infers `Map<unknown,unknown>`
  (entry widens to `any[]`, not a tuple) → every `.get()` access errors. Annotate `new Map<K, any>(…)`.
  Also ESLint 10's `preserve-caught-error` wants `throw new Error(msg, { cause: e })` in catch blocks.

- **Shared modules (added 2026-07-11 code sweep) — reuse these, don't re-inline:** `tables.ts`
  (`read(name)` wrapped loader + `TABLES`/`OUT` + `readResolved`), `provenance.ts` (`buildProvenance(cfg,
  anchorTable, warning)` + `steamBuildId`/`clientVersion`/`versionFromBuild`), `segments.ts`
  (`textSegments` now lives here beside `parseSegments`), `util.ts` (`normalizeArtPath({lowercase?})`,
  `isPlaceholderName`, `pushInto`/`getOrCreate`, `catOf`/`isPool`, `warnOnce`), `gem-catalog.ts`
  (gem indices + `activeSkillFromGemRow` for the CONSUMERS of base-items — granted-skills/ascendancies,
  NOT resolve.ts which produces it), `bundle.ts` (`openBundle`/`loadPathIndex`/`ddsToWebp` +
  re-exports for the asset extractors), `dds.ts` (`readRgba`/`ddsFormatName`/`DXGI`). Casing rule baked
  into normalizeArtPath: 2DItems item-art tree is **case-preserved**; the 2dart icon + gemhover trees
  are **all-lowercase** (pass `{lowercase:true}`).
- **The depot archive is the real insurance, and CDN builds now land in it too (2026-07-31).**
  `DEPOT_ARCHIVE` (in `dat-export/.env`) = `C:\Users\redta\Documents\exiledata\depot-archive` — every build
  we've ever fetched, `<version>/Path of Exile 2/Bundles2/…`, ~330–440 MB each, deliberately OUTSIDE the
  repo so `git clean -xdf` can't wipe it.
  **⚠️ "Re-backfilling costs 0 downloads" was WRONG when I first asserted it** — the bundle plan was built
  from `config.tables` **as of download time**, so the archive was only ever as complete as the config it
  was planned against (the 13 pre-0.5 builds were short 80 bundles ≈ 442 MB against a 142-table config).
  Fixed 2026-07-31: `depot-bundle-plan.ts` plans on **every `.datc64` in the build** (~1020 tables → ~120
  bundles vs 78), and `npm run archive:topup` then fetched the shortfall — **570 bundles / ~1.09 GB, 0 still
  missing**. So it is 0 downloads NOW, and stays that way as config grows (verified: the 13-build chain
  rebuild reported `Total downloaded: 0 bytes`, 15.7 min).
  **Four commands, in this order, for any chain rebuild:**
  `npm run depot:auth` (~20s Steam session probe — a dead session fails every build in a batch) →
  `npm run archive:verify` (per build: missing bundles + MB estimate, snapshot tables "short" vs actually
  "blocking" re-resolve) → `npm run backfill:chain -- --stale [--dry-run]` (encodes both traps: clears
  `.cache/reresolve`, and exits 1 if the run deleted tracked `patches/` files) → `npm run changelog`.
  `npm run archive:topup` is download-only and safe to run any time; **never** re-backfill merely to top up
  a download. See [patch-diff-feature](patch-diff-feature.md) for the three failure modes and the outcome.
  **The gap that existed until 2026-07-31:** `backfill` wrote there, but `extract:tables` with `patch:`
  (CDN) cached only to `dat-export/.cache/<build>/` — gitignored, inside the repo, the exact fragile spot.
  `archive-cdn-build.ts` now mirrors it (reversing CdnBundleLoader's `'/'→'@'` flattening) and
  `extract:tables` chains `archive:build`, so it's automatic. It no-ops (exit 0) in steam mode — required,
  because catalog-backfill drives `extract:tables` itself. Mirrored builds get `_cdn-mirror.json` since
  they lack the driver's `filelist.txt`/`present-tables.json`.
  **Why bundles, not snapshots:** a snapshot preserves the tables you DID extract; only the bundles let you
  extract tables you hadn't configured yet — which is exactly what forced a re-download when config grew
  84 → 142. See [patch-diff-feature](patch-diff-feature.md).
- **⚠️ `openBundle` MUST wrap the loader in `CachingBundleLoader` — don't "simplify" it away.**
  `pathofexile-dat` 15.2 moved `FileLoader`'s internal bundle memo out into that opt-in decorator (15.1
  had it built in). Unwrapped, every `getFileContents` re-reads the whole containing bundle from disk:
  measured 609ms → 424ms over 304 `art/2ditems` .dds files spanning 35 bundles, and the gap widens with
  files-per-bundle. It typechecks and returns correct bytes either way — `openBundle` types both sides
  `any` — so nothing fails, it just gets slower. Fixed in `bundle.ts` 2026-07-31; see
  [dependency-upgrade-policy](dependency-upgrade-policy.md). Also note 15.2 made `FileLoader` public from `pathofexile-dat/bundles.js`,
  so `extract-tables-clip.ts`'s hand-rolled `SteamFileLoader` (and its "lives in a non-exported cli/
  module" comment) is now redundant — an available cleanup, not done. Update 2026-12-11: DONE in ext
  `42f7615` (2026-09-05); extract-tables-clip now goes through `openBundle` (Steam or CDN), one extraction path.
- **⚠️ `resolve:granted-skills` is DESTRUCTIVE to re-run locally — it needs the gitignored unique-crawl
  cache, and its shrink guard does NOT catch the loss.** Re-ran it 2026-08-06 as collateral after a
  `resolve:catalog` change: it reported a healthy `56 skills` and exited 0, while silently emptying every
  item→skill edge — `byUnique` 43 → 0 and `sources: []` on 49 of 56 skills (the "Grants Skill: X" lines on
  unique detail pages). **The guard watches the skills COUNT, which never moved**; the payload inside each
  skill did. Caught only by diffing against HEAD. So: after re-running ANY resolver, diff the JSON and check
  the nested arrays, not just the top-level counts — and re-run only the resolvers your change actually
  feeds. `resolve:catalog` → base-items is safe; granted-skills / unique-mods derives need the crawl.
  Recovery is `git checkout` of the file, then `sync:ui` again. See [unique-crawl-pipeline](unique-crawl-pipeline.md).
- **Verify a resolver refactor by DIFFING its JSON output** (`git diff --numstat data/…`, or a node
  structural compare via `execSync('git show HEAD:…')`), not just typecheck — that's how the sweep caught
  that `isPlaceholderName` drops 7 junk bases, the {n}-leak fix touches 1 gem, etc. Asset extractors
  (extract-*/survey-art) can't be run-verified here (need the install + write to the assets repo) —
  typecheck only. Data flows to the UI via `npm run sync:ui` → commit `exiledata-ui/data-src`.

Full extend-the-catalog workflow + reverse-engineered gem/currency joins live in the `catalog-extraction` skill. UI layout preference: [ui-container-grid-preference](ui-container-grid-preference.md).

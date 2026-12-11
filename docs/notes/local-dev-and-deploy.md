---
description: "full exiledata local-dev + Cloudflare deploy stack (UI + /api as ONE Worker, assets on Pages, D1/R2/cron); canonical doc is DEVELOPMENT.md"
type: reference
updated: 2026-12-11
---

# Local dev & deploy

## ⚠️ DEPLOY ORDER IS NOT ALWAYS ASSETS-FIRST — A DELETION INVERTS IT

**Assets normally ship first**, because the UI fetches art from the CDN and a UI-first deploy shows
holes. **But a deploy that DELETES a file the live UI still names inverts the order.** Ask every time:
*does this deploy remove anything the currently-deployed UI references?* If yes, ship the UI first.
Now also stated in `AGENTS.md`.

Worked example — the skilltree sheet-hashing cutover, **shipped UI-first 2026-08-02 and verified**: the
vendored `skilltree/*.webp` sheets moved from stable names (`frame.webp`) to content-hashed ones
(`frame.a87c8460.webp`) and the 13 unhashed files were DELETED (see [atlas-tree-feature](atlas-tree-feature.md) for why the
stable path was a live cache-skew bug). The two orders were NOT symmetric:

- **UI first → no broken window.** The new loaders read `manifest.atlases` but fall back to `<id>.webp`, so
  the new UI works against the OLD manifest too.
- **Assets first → every tree breaks** (`/passives/tree`, `/atlas/tree`, `/breach/tree`, the `/classes`
  ascendancy discs) until the UI catches up, because the deployed UI hardcodes `<id>.webp` and those files
  are gone.

So the worst case of UI-first was a brand-new page missing art for ~a minute; the worst case of
assets-first was four working features down for the whole ~2-min Workers Build. **Compare the blast radius
of each order, not just which one is conventional.**

⚠️ **Right after a Pages deploy, expect per-colo 404s for ~a minute.** The tell is `cf-cache-status:
BYPASS` + 404 from one colo while another returns `MISS` + 200 for the same URL. Poll until it settles
(20 s apart was enough) before concluding a file failed to upload — I nearly chased 7 phantom misses.

## ⚠️ STOP THE :4201 DEV SERVER BEFORE `npm run deploy` IN exiledata-assets (2026-09-04)

The assets deploy is `npm --prefix C:/dev/exiledata-assets run deploy` → `scripts/deploy.mjs` → stage +
`npx -y wrangler pages deploy`. The **assets dev server on :4201 is itself `npx wrangler pages dev`**, so
it holds a lock on the shared npx cache and the deploy dies mid-way with
`EBUSY: resource busy or locked, rename '…/npm-cache/_npx/…/node_modules/miniflare/dist/local-explorer-ui'`.
Stop :4201 first, deploy, then **RESTART IT** (`npm --prefix C:/dev/exiledata-assets run start`) — dev
`assetsUrl` is localhost:4201, so leaving it down reaches the user as "the art won't load".

Disambiguation, because the index line is easy to misread: **`npm run deploy` in the ASSETS repo is
correct and current.** The "retired Pages path" warning is about the **UI** repo, which deploys by
`git push` to main (Workers Builds). Two different repos, same script name.

## ⚠️ ART PATHS: THE DEPLOYED PATH MUST MATCH THE DATA PATH **CASE-EXACTLY**

**Cloudflare Pages is case-sensitive. Windows is not.** So a mis-cased art path serves perfectly from the
local `wrangler pages dev` and **404s in production** — the local dev server can never catch this class of
bug. Bit the Breach radial icons on the 2026-08-02 ship: files landed at
`2dart/uiimages/ingame/BreachLeague/…` while `breach.json` asked for `2DArt/UIImages/InGame/BreachLeague/…`,
so all 15 were dead live and fine locally.

Rules:
- **Verify new art against `https://assets.exiledata.com/<the exact data path>` after deploying**, never
  against localhost. One fetch per new art family is enough.
- The assets repo's UI-art tree is **all lowercase** (`atlasscreen`, `breachleague`, `expedition`,
  `sanctum`, `ultimatum`), so lowercase the path in the RESOLVER and let the extractor derive its output
  from that field — then the two cannot drift. Item art is the exception: `base-items.json`'s
  `2DItems/...` casing is long established and already deployed that way.
- ⚠️ **A case-only rename needs the physical directory DELETED first.** Windows silently writes into the
  existing differently-cased directory, so re-extracting alone does nothing; and git (`core.ignorecase`)
  keeps recording the old name.
- A Pages redeploy after only a rename uploads **0 files** ("already uploaded") because Cloudflare dedupes
  by content hash — that is success, not a no-op. The new deployment maps the new paths to the same blobs.

Canonical doc: **`exiledata-assets/DEVELOPMENT.md`** (committed) + a binding summary in `AGENTS.md`. Read
those first. Deploy map: `exiledata-ui` → Cloudflare **Pages** (`exiledata.com`), `exiledata-worker` →
Worker (`exiledata.com/api/*`), `exiledata-assets` → Pages (`assets.exiledata.com`). Each deployable repo
has a gitignored `.env` with `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`; deploy via `npm run deploy`
(reads `.env` via `node --env-file-if-exists`). Token can edit Workers/D1/R2/Pages but NOT purge cache or
edit zone routes (route `exiledata.com/api/*` is bound by hand in the dashboard; `[[routes]]` stays
commented in wrangler.toml).
Update 2026-12-11: that deploy map is the pre-2026-07-06 split model. Now ONE Worker built from
`exiledata-ui` serves `exiledata.com` (site + `/api/*`, custom domain, no hand-made `/api/*` route; see the
CONSOLIDATION bullet below and `exiledata-ui/wrangler.toml`) and deploys by `git push`; `npm run deploy`
applies to `exiledata-assets` only (the UI's local fallback is `deploy:app`).

Local dev:
- **UI:** `npm --prefix /c/dev/exiledata-ui run start` (`ng serve`, :4200, dev SSR + live reload, HMR off).
  Dev API base is `localhost:8787`. What is picked up live vs what needs a restart (and `dev:status`, which
  says so) is in [exiledata-ui-dev-server](exiledata-ui-dev-server.md). The "watch + static server, never ng serve" advice that used
  to sit here was wrong.
- **Worker:** `npm --prefix /c/dev/exiledata-ui run db:migrate:local` then `run worker:dev` (:8787). Launch
  wrangler ONLY through these npm scripts — a different cwd or `--persist-to <abs>` makes Miniflare use a
  DIFFERENT local D1 file (data looks empty). Populate local data by triggering the scheduled handler:
  `curl -X POST http://localhost:8787/cdn-cgi/handler/scheduled` (runs the auth-free valuation harvest +
  currency-exchange ingest through the worker's own D1 binding; the ingest reads GGG's public CX feed
  since 2026-07-22, not poe2scout, see [currency-arbitrage-feature](currency-arbitrage-feature.md)).
- **UI eval shim (recommended):** a tiny Node server on :8787 that proxies `/api/*` to the live worker
  (cache-busting `/valuation/snapshot`) and can compute endpoints locally by importing the worker's pure TS
  (`await import(pathToFileURL('…/src/exchange.ts').href)` — Node 24 strips types). Lightest way to eval the
  UI on real data without a full local worker DB.

**ASSETS server (`:4201`) — two gotchas, both hit 2026-07-30:**

1. **`wrangler pages dev` with no `compatibility_date` defaults to TODAY, and the bundled `workerd` only
   supports dates up to its own build** → the runtime refuses to start the moment the calendar passes it:
   `This Worker requires compatibility date "2026-07-30", but the newest date supported by this server
   binary is "2026-07-29"`. It works one day and breaks the next with no code change. **Fixed by pinning
   `--compatibility-date=2026-07-01` in `exiledata-assets/package.json`'s `start` script.** The value is
   irrelevant (this project has no Functions) — it only has to be FIXED rather than floating. If `start`
   ever fails this way again after a wrangler bump, the pin is the answer, not the version.
2. **Reap zombies at the TREE ROOT, not the `workerd` children.** The port had EIGHT `workerd` processes
   across TWO `wrangler pages dev` supervisors (yesterday's working ones plus today's failed attempts).
   Killing `workerd` did nothing — each supervisor respawned it, and the port stayed bound through several
   passes. Find the roots and kill those with `/T`:
   `Get-CimInstance Win32_Process -Filter "Name='node.exe'"` → the entries whose `CommandLine` contains
   `npm-cli.js --prefix C:/dev/exiledata-assets run start` → `taskkill /PID <root> /T /F`. Then confirm
   `Get-Process workerd` is empty and the port is free before restarting. A zombie that ACCEPTS the
   connection but never responds (fetch hangs rather than refusing) is the signature.

**⭐ CORRECTED 2026-09-08 — D1 storage. REMOTE D1 *DOES* RECLAIM SPACE; the earlier note here said the
opposite and was wrong.** Measured on production: the item_prices prune took it **3839 MB → 1713 MB**, and
0013's whole-table `DROP TABLE` took it **→ 394 MB**. What was actually measured on 2026-09-06 was the
**LOCAL miniflare file** (`auto_vacuum` DISABLED, 71% of pages on the freelist, file byte-for-byte
identical) — a real measurement, generalised to production without checking. **Never restate the
no-shrink claim about remote D1.** Still true and still useful: `VACUUM`, `PRAGMA freelist_count` and
`PRAGMA auto_vacuum` all return SQLITE_AUTH (the local header had to be read by hand), so whatever
reclaims remote storage is Cloudflare's own mechanism and cannot be predicted from SQLite defaults —
measure it, don't extrapolate. Expect row-level DELETEs to recycle pages internally (growth stalls) while
a whole-table DROP visibly shrinks.

⚠️ **Two failure modes on heavy DDL, both hit on 2026-09-07/08, both to be handled the same way:**
- `ALTER TABLE … DROP COLUMN` rewrites every row and blows D1's statement limits on a big table
  (`internal error [code: 7500]`) — chunk it.
- A big `DROP TABLE` returns **`D1 DB storage operation exceeded timeout which caused object to be reset
  [code: 7429]`** *after having fully committed*. **The response is lost, not the work — so on 7429,
  verify `sqlite_master` and row counts BEFORE retrying.** A blind retry of a rebuild migration would drop
  the data the first attempt just created. Detail in [worker-review](worker-review.md) #5 and [pending-work](pending-work.md).

**GOTCHA (cost us a session):** never write the local D1 sqlite with Node's `node:sqlite` — Node 24's newer
SQLite bumps the file format and Miniflare/wrangler can no longer open it → every D1 endpoint 500s. Seed via
`wrangler d1 execute … --local --file`. Recover by deleting
`.wrangler/state/v3/d1/miniflare-D1DatabaseObject/*.sqlite` (keep `metadata.sqlite`) + re-migrate.

Remote D1: `run db:migrate:remote`; one-off seed via
`node --env-file-if-exists=C:/dev/exiledata-worker/.env C:/dev/exiledata-worker/node_modules/wrangler/bin/wrangler.js d1 execute exiledata --remote --config …/wrangler.toml --file <sql>` (chunk ~50 rows/INSERT to dodge SQLITE_TOOBIG). `/api/valuation/snapshot` is edge-cached (`caches.default`, keyed by URL) + browser-cached; `/api/currency/*` is not cached.
Update 2026-12-11: run that one-off from the UI repo instead (`C:/dev/exiledata-ui/.env` +
`C:/dev/exiledata-ui/node_modules/wrangler/bin/wrangler.js` + `--config C:/dev/exiledata-ui/wrangler.toml`, as in
DEVELOPMENT.md); the `exiledata-worker` paths are the retired repo. And `/api/currency/*` IS edge-cached now:
every currency route goes through `serveCachedJson` (`worker/src/index.ts`; that shared helper dates from ui
`4376210`), same policy as the snapshot.
- **CONSOLIDATION IS LIVE (verified 2026-07-06): `exiledata.com` is served by ONE Cloudflare Worker built from `exiledata-ui`** — `wrangler.toml` at the UI repo root: `name="exiledata-worker"`, `main="worker/src/index.ts"`, `[assets] directory="./dist/exiledata-ui/browser"`, `run_worker_first=["/api/*"]`. Non-/api → static assets (prerendered Angular); /api/* → the merged Hono worker (`exiledata-ui/worker/src`). **Deploys via GIT INTEGRATION (Workers Builds on push to `exiledata-ui` main)** — NOT `npm run deploy`.
- **⚠️ NEVER `npm run deploy` the standalone `c:/dev/exiledata-worker` — it is RETIRED.** It shares the worker name `exiledata-worker` but is API-ONLY (no `[assets]`), so a manual `wrangler deploy` of it **CLOBBERS the git-deployed consolidated worker → the whole site 404s** (root returns the Hono `{"error":"not_found"}`; `/api/*` still works). This caused an outage on 2026-07-06. Recover by pushing `exiledata-ui` (triggers a Workers Build that redeploys the consolidated worker w/ assets; ~2min). **Make worker changes in `exiledata-ui/worker/` and push.**
- **Stale-cache gotcha (fixed 2026-07-06):** users had to clear browser cache to see new harvests. Two layers: (1) the snapshot route set `max-age=3600` → browsers held it 1h — FIXED in `exiledata-ui/worker/src` (commit `0f8f187`) to `max-age=0, s-maxage=SNAPSHOT_EDGE_TTL(300), swr=6h` + a weak-ETag-tolerant 304 (Cloudflare weakens ETags to `W/"…"`); verified a fresh worker serves `max-age=0`. (2) **the exiledata.com zone's Cloudflare Browser Cache TTL (default 4h=14400) OVERRODE the origin `max-age` on CACHED (`cf-cache-status: HIT`) responses** → browsers got `max-age=14400` regardless. FIXED by a **zone Cache Rule scoped to the `/api` route → Browser Cache TTL "Respect origin"** (user added it in the dashboard; deploy token can't manage zone cache rules). Scoped to /api so static-asset browser caching is untouched. On a MISS (`?cachebust`) CF shows the true origin. Old cached copies drain within ~1h. Worker version propagation across colos takes ~20-30s.

- **⚠️ New RenderMode.Client route → MUST add a `exiledata-ui/public/_redirects` line** (`/route /index.csr 200`),
  not just the `RenderMode.Client` entry in `app.routes.server.ts`. Static output has no per-route HTML for client
  routes; the CF worker serves them only via that rewrite to the CSR shell. Miss it → the route 404s in prod even
  though prerendered routes work. (Confirmed 2026-07-12: `/passives/tree` 404'd until the `_redirects` line was added;
  `/valuation*`, `/filter` were already listed.) `deploy:app` deploys the working tree directly (fast verify), but a
  later git-push to `exiledata-ui` main re-deploys from committed state — so commit or the local deploy is reverted.

Related: [currency-arbitrage-feature](currency-arbitrage-feature.md), [backend-hosting-direction](backend-hosting-direction.md), [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [skilltree-feature](skilltree-feature.md).

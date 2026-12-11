---
description: "2026-09-05 full read of exiledata-ui/worker (Hono + D1 + R2 + Workflow + Cron, ~4100 lines, 64 tests): 13 ranked, verified findings. BUILT: #1-#3, #5, #6, #10, #12, #13 and most of #11; #4 probed NOT live; #7 DECIDED (migrations stay manual). Still open: #8 (no test touches a route, SQL or a Workflow), #9 (no status surface for 3 of 4 cron jobs), two #11 leftovers."
type: project
updated: 2026-12-11
---

# Worker review

Review by a subagent that read all of `worker/src`, the 11 migrations, 6 test files, 6 scripts, `wrangler.toml` and the
UI callers; my spot-checks confirmed #1, #2 and #5 by reading the lines and grepping. `npm run test:worker` 64/64 in
2.4 s, `typecheck:worker` clean. **The UI calls exactly four routes:** `/currency/flips`, `/valuation/snapshot`,
`/patch`, `/news` (exchange/valuation/feeds services). Line numbers as of ui `95aca31` + two unpushed commits.

**Why:** the worker is the only code running against live D1 and a cron, and it had no pass since the consolidation.
**How to apply:** #1, #2, #3 are small and protect production; the cost items (#5, #6, #11) are the bulk of D1 work.

## ✅ #1, #2, #3 BUILT 2026-09-05 (ui `9b5084f`, committed not pushed) — #4 onward still open

Update 2026-12-11: status per finding is now marked in the list below. Open: #8, #9, and from #11 only `latestHour`
(`exchange.ts:346`, used by tests only) plus the orphan `worker/scripts/deploy.mjs`. No `@cloudflare/vitest-pool-workers`
and no route test exists yet (`worker/test/` holds pure-module tests only).

All three shipped in one commit (they overlap in `index.ts`, so a per-finding split would have needed
interactive staging). Verified live against `wrangler dev`, not just by reading: all five realm sites,
the four public routes, two scheduled ticks. Gate green (50 + 74 + 7 tests; the worker suite went 64 → 74).
New pure module `worker/src/params.ts` holds `resolveRealm` + `cacheKeyFor` **because index.ts imports
`cloudflare:workers` and therefore cannot be imported by the node-environment test project** — that is the
shape to reuse for finding #8, since the same wall blocks any route test written this way.

⚠️ **Two things the live run taught, neither visible in review:**
- **A duplicate Workflow instance id is rejected DIFFERENTLY by the two runtimes.** Production throws;
  miniflare resolves to the EXISTING instance and returns it happily. Two scheduled ticks both logged
  "workflow started" while the workflows explorer showed ONE instance. The lock holds either way, but code
  that only catches the throw will silently mis-log locally. Both paths are handled now.
- **A source-scan regression test could not be written**: `worker/tsconfig.json` pins
  `types: ["@cloudflare/workers-types"]` deliberately (so worker src cannot reach for node APIs), which
  also denies `node:fs` to the tests in the same project. The guard against a fourth `find(IsCurrent)`
  copy is therefore a comment on `pickCurrentLeague`, not a test.

Also corrected in passing (finding #13 + half of #11): the harvest cadence is **~55 min**, not the "~6h"
the README and `wrangler.toml` both claimed, and the endpoint table documented a `/currency/arbitrage`
that does not exist while omitting `/currency/flips`.

## Ranked findings

1. ✅ DONE — **Currency-exchange harvest still picks the league with `find(IsCurrent) ?? leagues[0]`**
   (`currencyExchange.ts:214`; also `scripts/valuation-coverage.mjs:46`). CONFIRMED. `poe2scout.ts:331-341` replaced
   exactly this with `pickCurrentLeague` (softcore-first, tested) after 0.5.5 flagged FOUR leagues current; the cx path
   was not updated, so a poe2scout reorder moves the flips board, `currency_snapshots` and the R2 "current league"
   projection to the HC economy. One line + one test.
2. ✅ DONE — **`?realm=` and `?league=` are unvalidated and reach D1 writes** (`index.ts:471-482`, `535-557`). CONFIRMED.
   `serveBoard` takes `realm` verbatim; a cache miss runs `buildFlipsBoard` (4 D1 queries) then
   `waitUntil(upsertBoardCache(...realm...))`, one `board_cache` row per distinct junk string, unauthenticated. The edge
   cache is keyed on the full URL (342), so any unknown param is a guaranteed miss. Fix: 400 unless
   `realm === env.VALUATION_REALM`; build the cache key from the two known params only.
3. ✅ DONE — **The valuation Workflow has no concurrency lock; discovery runs outside the try** (`index.ts:650-654`,
   `harvestWorkflow.ts:26-30, 48`). CONFIRMED. The gate is `poller_state`, advanced only in `finalizeHarvest`; a run over
   55 min (30+ categories × up to 4 `Retry-After` retries) lets the next hourly tick `create()` a second instance, two
   finalizes racing on `latest.json`. `discoverHarvest` has no shape check (`poe2scout.ts:363`) and fails the instance
   with no `harvest_state` row, so `/valuation/status` shows a stale success. Fix: `create({ id: 'harvest-<floorHour>' })`
   (duplicate ids rejected = free lock); move discovery inside the try. The inline `runValuationHarvest`
   (`poe2scout.ts:507-564`) does wrap it, so the two orchestrations have already drifted.
4. ⚖️ **PROBED 2026-09-24: NOT LIVE.** Remote `valuations` GROUP BY league, as_of: all 829 Forbidden Rites rows share
   the latest harvest's as_of (635 currency + 194 unique); the old league's 1092 rows sit at its last harvest and are
   never published. The code shape stands (fix = `WHERE as_of = <max>` in the finalize read), but nothing stale
   ships today; revisit only if the per-as_of query ever shows mixed timestamps within the current league.
   ORIGINAL: **Delisted items never leave the snapshot** (PLAUSIBLE). `upsertValuations` (`db.ts:493-506`) only upserts; nothing
   deletes for the league; `finalizeHarvest` publishes `getValuations` unfiltered (`poe2scout.ts:434`, `db.ts:614-619`)
   under one top-level `asOf`. Fix: `WHERE as_of = ?` in the finalize read, or a `DELETE ... WHERE as_of < ?`.
5. ✅ CODE DONE 2026-09-06 (ui `7f330bc`), remote prune RAN 2026-09-07 (below) — **`item_prices` is write-only; no table has retention.**
   Rescoped by measurement: the filing said "drop the table", the live numbers said keep the series and drop what is
   inside it. `raw` was **1,674 MB of a 3.98 GB database (42%)** with zero readers; 56,670 of the rows were midnight
   points and **all 56,670 had a matching `price_daily` row** (verified by join, not assumed). What stays is the hourly
   current-price series, which is unrecoverable later — poe2scout publishes DAILY history, so intra-day movement exists
   only in our samples, and it is the substrate for [currency-analytics-rollup](currency-analytics-rollup.md).
   ✅ **RAN ON PRODUCTION 2026-09-07:** 1,648,272 → **1,591,602 rows**, all 56,670 midnight rows gone (0 uncovered),
   `raw` dropped, `3839 MB → 1713 MB`. It returned `7429 … object was reset` on the final swap batch **after
   committing** — see the DDL warning in [local-dev-and-deploy](local-dev-and-deploy.md) — and the script's early-exit path then made its
   own migration bookkeeping unrepairable, fixed in ui `3e7b075`.
   ⭐⭐ **THE CORRECTION WORTH CARRYING: remote D1 DOES reclaim space, and this entry used to claim the opposite.**
   The no-shrink measurement was real but was taken on the **LOCAL miniflare file** (`auto_vacuum` DISABLED, 7,256 of
   10,180 pages on the freelist, file byte-for-byte identical) and generalised to production unchecked. Production
   shrank on both the prune and 0013's `DROP TABLE` (→ 394 MB). **I told the user twice to expect no shrink.** The
   SQLITE_AUTH facts still hold (`VACUUM`, `PRAGMA freelist_count`, `PRAGMA auto_vacuum` all blocked; the local header
   had to be read by hand) — which is precisely why the remote behaviour had to be MEASURED, not derived from
   SQLite defaults. **Local storage internals are not evidence about D1.**
   Also learned: `ALTER TABLE … DROP COLUMN` rewrites every row, so it cannot run on the production table (a bare
   `SUM(LENGTH(raw))` over it already returns D1 `internal error [code: 7500]`) — hence
   `worker/scripts/prune-item-prices.mjs`, chunked and dry-run by default. Deploy order is free: `raw` is nullable, so
   the new INSERT just leaves it NULL on the old schema.
   ORIGINAL FINDING: **`item_prices` is write-only; no table has retention.** CONFIRMED (grep: one INSERT at `db.ts:455`, migrations
   0002/0003, README; zero readers). ~1100 hourly rows + daily logs with a `raw` blob each; `currency_snapshots` gains
   ~1240 rows/hour with `raw`, never pruned; `/currency/:currency/history?window=all` (`index.ts:313, 509-523`) is an
   unbounded scan. Row writes are the metered D1 unit. Fix: stop the `sampledAt: now` sample (`poe2scout.ts:271-278`) or
   drop the table; hourly `DELETE FROM currency_snapshots WHERE hour_ts < ?` at ~90 days.
6. ✅ DONE 2026-09-07 (ui `d2195ef`) — and it was WORSE live than filed. Probed production first:
   `/currency/<metadata-id>` returned **200 with 603 relations, ALL 603 `refValue: null` and `best: null`** — 78 KB of
   nulls — while `/currency/exalted` **404s**, because the rows are metadata-keyed and a slug matches nothing. Fixed by
   passing `EXCHANGE_REF` (verified after: 527 relations, 0 nulls, best set); pairs dropped from the cron (route kept,
   now lazily built on a cold edge cache); both detail routes edge-cached; a slug 404 now carries a hint naming the key
   shape. `serveCachedJson` gained an optional `status` so cached 404s stay 404s.
   ⚠️ **The trap I nearly shipped: an ETag must cover every param the body varies on.** The history route's
   `hourETag(latest)` would have let a conditional request for `window=24h` be answered **304 against `window=7d`** —
   same data hour, different body. It is `"h<hour>:<windowSec>:<counter>"` now, and the different-window case is a
   verified 200-not-304.
7. ⚖️ **DECIDED 2026-09-07: migrations stay MANUAL — do not re-propose folding them into the deploy.** The user's call
   (*"continue doing #7 manually. let's document it somewhere so that we're less likely to forget"*), on the reasoning
   that schema changes should not run unattended. What shipped instead (ui `83f0ebb`, assets `56a0cba`):
   `npm run db:migrate:status [-- --remote]` diffs `worker/migrations/*.sql` against the target's `d1_migrations` and
   **exits non-zero while anything is pending**, plus the ordering rule in DEVELOPMENT.md + worker/README.md +
   CLAUDE.md. ⭐ **The rule worth remembering: the ORDER depends on the DIRECTION.** An *additive* migration is applied
   BEFORE the code that reads it is pushed (else every affected query 500s); a *removal-only* one is applied AFTER, so
   the running code has already stopped using what is being dropped.
   ORIGINAL FINDING: **`/currency/pairs` is precomputed hourly for no reader; `/currency/:currency` returns wrong data.** CONFIRMED.
   `index.ts:681-683` builds both boards each tick; `buildPairsBoard` (380-425) is the heaviest cron compute
   (`loadSnapshotsSince` 24 h ≈ 30k rows, `computeOpportunities` ×26); the UI fetches only flips. `/currency/:currency`
   (499-501) passes `reference: VALUATION_REF_CURRENCY` (`'exalted'`, a poe2scout slug) to metadata-keyed rows, so
   `yToReference` never matches and every `refValue` is null; 383 fixed this for the board only. Both detail routes are
   uncached and hit D1 per request. Delete the pairs precompute; fix the reference to `EXCHANGE_REF` or drop the route.
7. **Schema migrations are not part of the deploy.** CONFIRMED (`wrangler.toml:5-7`, `package.json:11,20`,
   DEVELOPMENT.md 210-231). Workers Builds runs build + `wrangler deploy`; `db:migrate:remote` is manual, so a column
   added in 0007/0010/0011 goes live before it exists and every insert 500s until someone migrates. `README.md:136` still
   says "0001–0009" (there are 11). Fix: migrate in the deploy command, or make `deploy:app` run it first.
8. **The 64 tests never touch a route, a SQL string, or either Workflow.** CONFIRMED. Pure functions only. Untested: all
   of `index.ts` (ETag/304 at 343-356, `windowSecFor`, every handler, `scheduled`), all of `db.ts` (five 11-to-14-arg
   positional `bind` lists), `tokens.ts`, both workflows, `poe2scoutClient.ts`. Fix: `@cloudflare/vitest-pool-workers`
   with real migrations on Miniflare D1; one round-trip per `db.ts` writer, one request per public route.
9. **Cron failure visible only in logs for 3 of 4 jobs.** `scheduled()` (`index.ts:642-700`) `console.error`s;
   `/valuation/status` (570-577) covers only the poe2scout harvest; cx cursor, `board_cache` age and news ingest have
   no status surface. `getHarvestState` is `SELECT *` (`db.ts:777`) and `last_error` carries 200 chars of upstream body.
10. ✅ DONE 2026-09-23 (ui `15973a8`, `batchInChunks` in db.ts). **Duplication:** four identical `CHUNK = 50` batch loops (`db.ts:220-241, 464-489, 507-531, 564-585`);
    `currencyExchange.ts:260-262` re-chunks at 200 before a function that chunks at 50; `sleep`/`delay` twins;
    `backfill-history.mjs:51-64` and `valuation-coverage.mjs:24-37` re-implement the fetch + league pick.
    `exchange.ts` (pure market math) vs `currencyExchange.ts` (GGG CDN ingest) are NOT duplicates, just confusingly
    named; no rename.
11. ✅ MOSTLY DONE (ui `33cdc5f` + migration 0014 on 2026-09-13; `idx_item_prices_lookup` dropped by 0012;
    `idx_sessions_expiry` kept on purpose; inline `runValuationHarvest` is the live fallback when no Workflow binding
    exists, `env.ts:14`; README no longer names `/currency/arbitrage`). Left: `latestHour`, `worker/scripts/deploy.mjs`.
    **Dead code and dead indexes:** the GGG cxapi OAuth path (`tokens.ts:97-113`, `oauth.ts:15,106`, `db.ts:149-186`,
    `service_tokens` table) superseded by the public CDN feed; `POLLER_ID_EXPORT` (`poe2scout.ts:347`); `latestHour`
    (`exchange.ts:318`, tests only); `idx_valuations_category` (0007:6, no query filters on category) and
    `idx_item_prices_lookup` (0002:29) are pure write amplification; `idx_sessions_expiry` with no GC job; the inline
    `runValuationHarvest` (PLAUSIBLE dead); `scripts/deploy.mjs` self-declared orphan; README documents a nonexistent
    `/currency/arbitrage`.
12. ✅ FIXED 2026-11-13 (ui `b2075f2`; verified on worker:dev: cold+INM 304 then a 29 ms hit vs ~160 ms cold build).
    **`serveCachedJson` cold conditional request returns 304 without warming the cache** (`index.ts:353-356`): the
    `cache.put` at 368 is skipped and the 304 omits `ETag`. Build, `waitUntil(put)`, then decide 304.
13. ✅ DONE 2026-09-05 with #1-#3 (ui `9b5084f`; `wrangler.toml` now says "gated ~55m"). **Doc contradicts constant:** `VALUATION_HARVEST_INTERVAL = 55 * 60` (`index.ts:627`) while `wrangler.toml:64`,
    README 25/51 and the comment at 646 say "~6h"; the README cost estimate is ~6x low.

**Checked and fine:** parameterised SQL throughout; `encodeURIComponent` on proxied params; CORS `*` only on
cookie-free routes; `SameSite=Lax` blocks cross-site `POST /filters`; time arithmetic tested and correct; every upsert
idempotent so step retries cannot duplicate rows; snapshot cache headers match the 55-minute cadence.

See [pending-work](pending-work.md), [copy-catalog-review](copy-catalog-review.md), [league-rollover](league-rollover.md), [local-dev-and-deploy](local-dev-and-deploy.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md).

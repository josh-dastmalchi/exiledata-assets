---
description: "shipped currency best-value/arbitrage, now the Cross-Currency Flips board on /market (GGG CX feed since 2026-07-22); backbone-only due to data noise"
type: project
updated: 2026-12-11
---

# Currency arbitrage feature

> Update 2026-12-11, what this history no longer describes: the route is **`/market`** (renamed from
> `/valuation` 2026-07-14) and the panel is `features/valuation/flips-board.ts` (`arbitrage-panel.ts` went in
> ui `bd15379`; `features/exchange/` folded into `features/valuation/`). Since 0013 D1 stores **every public
> league**, labelled, and `idx_cx_realm_time` (0008) was dropped in favour of the league-first PK, see
> [currency-analytics-rollup](currency-analytics-rollup.md). Only `flips` is still precomputed into
> `board_cache`; `pairs` builds live (ui `aa57caf`) and the UI does not call it. Every `/currency/*` route is
> edge-cached via `serveCachedJson`.

Shipped (2026-07-05): currency arbitrage / best-value on the **valuation index** page (`/valuation`), NOT a
separate page. The index now has the category sidebar (like the section pages) + an `<app-arbitrage-panel>`
(exiledata-ui `features/exchange/arbitrage-panel.ts`) + the top-valuations table. The old `/exchange` route,
nav link, and `arbitrage-overview.ts` were removed.

**Data source (SHIPPED 2026-07-22, commit ccb5431, deployed to prod):** GGG's **public** Currency Exchange CDN feed
`https://web.poecdn.com/api/currency-exchange/poe2[/<hourId>]` (made public in PoE 3.29.0 — no OAuth),
replacing poe2scout `SnapshotPairs`. `exiledata-ui/worker/src/currencyExchange.ts` now walks the hourly
`next_change_id` cursor (poller_state id `cxapi`), archives each hour's raw native payload (PUBLIC leagues
only — private `(PL\d+)`-suffixed leagues dropped, allowlist = poe2scout `getLeagues`) **gzipped, immutably**
to R2 `VALUATION_BUCKET` key `currency-exchange/poe2/<hour>.json`, and derives the current league's directed
rows into `currency_snapshots`. **Currencies are now keyed by base-item METADATA id** (GGG's `market_pair`
== our `base-items.json` id), not poe2scout ApiId slugs — so `BACKBONE_HUBS`/`EXCHANGE_REF` are metadata ids
(Exalted=CurrencyAddModToRare, Chaos=CurrencyRerollRare, Divine=CurrencyModValues) and `loadCurrencyCanonical`
re-keyed `item_key`→`catalog_id`. `ratio` stays the realized VWAP `volume[want]/volume[have]`; migration
0010 adds `ratio_low`/`ratio_high` (real quoted-rate band) and `stock_low` is finally populated (was always
null). Retired the dormant OAuth `poller.ts`. UI (`flips-board.ts`/`currency-meta.ts`) resolves currencies
from our catalog by metadata id (valuation snapshot `catalogId` + `ValuationArtService.byId`). poe2scout
STAYS for item/unique valuation prices + the independent canonical dust-anchor. Verified on live data:
2754/2754 Runes-of-Aldur rows metadata-keyed + VWAP-in-band; 74 private markets dropped. Local worker tick
proven end-to-end (8216 rows D1, 3 R2 objects, cursor resume, boards served metadata-keyed). Design doc: plan
`according-to-these-docs-glistening-rainbow.md`. Old note (still true for the math): directed ratio semantics
= units of `want` per 1 `have`.

**Full-history backfill (SHIPPED 2026-07-22, ran once post-deploy):** the ongoing harvest only walks forward from deploy. To own the
COMPLETE archive (any past league's economy → analyzable later from R2), `CurrencyBackfillWorkflow`
(`worker/src/currencyBackfillWorkflow.ts` + `backfillBatch` in currencyExchange.ts) walks the stream from
genesis `CX_GENESIS=1733515200` (2024-12-06 EA launch; genesis hour empty, data begins ~Jan 2025) to now —
**~14,239 hourly digests** across 4 successive challenge leagues (Dawn of the Hunt→Rise of the Abyssal→Fate of
the Vaal→Runes of Aldur) + Standard/HC. **R2-archive only, no D1** (history lives in R2; D1 stays current-league).
Durable + self-pacing: 60-hour batches as steps, `step.sleep('2s')` between (2-min cooldown on a persistent
429; fetchHour honors Retry-After), resumes from `poller_state` id `cxapi-backfill` (stores next hour to
fetch), every put skip-if-exists so re-runnable. Wrangler binding `CURRENCY_BACKFILL_WORKFLOW` (workflow name
`currency-backfill`). **Trigger once after deploy:** `wrangler workflows trigger currency-backfill` (optional
params `{startId,endId,batchHours}`). Not runnable in local `wrangler dev` (no trigger route); covered by unit
tests + dry-run deploy (both workflow classes register).

**Key hard-won decision — backbone only.** Feeding the full ~620-currency graph to `computeOpportunities`
produces garbage (+10000% "arbitrage"): cross-currency rates are unreliable for cheap/thin currencies (trade
granularity), and no volume floor fixes it — verified against poe2scout's canonical ByCategory prices. So the
shipped view is `computeBackboneArbitrage` (exchange.ts): a curated liquid core (`BACKBONE_HUBS` =
exalted/chaos/divine/annul; `BACKBONE_SUBJECTS` = those + perfect/greater orbs), routed only through the hubs,
value via hub H = `rate(X→H)·canonical(H)`, arbitrage = `best/canonical(X) − 1`, gated by
`BACKBONE_VOLUME_FLOOR`/`BACKBONE_MIN_CANONICAL`. Endpoint `/api/currency/arbitrage`. Result: ~7 rows, sane
single-digit arbitrage. Per-row arbitrage across the whole valuation table is NOT feasible for this reason.

Valuation rows also gained item icons + name deep-links via a new `SearchService.lookup(...names)` exact join
over `search.json` (name → {art, route}); ~92% of items resolve, rest degrade to plain text. See
[exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [backend-hosting-direction](backend-hosting-direction.md), [uniques-feature](uniques-feature.md).

**Perf (2026-07-08): the board endpoints are edge-cached.** `/api/currency/flips` + `/api/currency/pairs`
(worker/src/index.ts) each ran 3–4 D1 queries + the arbitrage/opportunity compute on EVERY request with no
cache headers → 200–500ms per hit. The board is GLOBAL + hourly (poller cadence), so they now go through
`serveCachedBoard()` — the same edge Cache API pattern as `/valuation/snapshot`: one entry per URL, a HIT
skips the handler and all of D1, latest hour = ETag for cheap 304s, `s-maxage=SNAPSHOT_EDGE_TTL` (300s) +
SWR. Verified: 2nd hit `cf-cache-status: HIT`. If you add another global/hourly currency read, wrap it the
same way. (Endpoint naming: current routes are `/currency/pairs` + `/currency/flips`, not the older
`/currency/arbitrage`.)

**Query layer (same day): index the cache-miss path.** `getLatestHour` (`MAX(hour_ts) WHERE realm=?`) runs on
EVERY currency endpoint but the existing indexes (PK (hour_ts,realm,…), idx_cx_pair_time (realm,have,want,
hour_ts)) never put hour_ts right after realm, so SQLite's MIN/MAX opt couldn't fire → it SCANNED the whole
realm partition (grows ~620 rows/hour); loadSnapshotsSince also built a temp B-tree for ORDER BY. Migration
`0008_cx_realm_time_index.sql` adds `idx_cx_realm_time (realm, hour_ts)` → MAX = one-row seek, getHourAtOrBefore
= range seek, loadSnapshotsSince = ordered range scan (no temp b-tree). Proven via EXPLAIN QUERY PLAN (used
Node 24 `node:sqlite` in-memory for the analysis — fine, that's NOT seeding the miniflare file). Also added
`loadCurrencyCanonical` (db.ts): flips' per-leg anchor now a 2-col currency-only projection instead of the full
12-col both-bucket getValuations. Valuations side was already optimal (idx_valuations_snapshot). Deploy = code
push + `npm run db:migrate:remote` (migrations are manual, NOT auto-applied by Workers Builds).

**Precomputed boards (2026-07-08 — the real fix for "still slow"):** edge caching alone didn't help on a
low-traffic site — the 5-min TTL is usually cold when a visitor arrives, so most hits took the ~200ms MISS
path (currency_snapshots scan + arbitrage compute + ~88KB serialize; measured prod warm=40ms, miss=200ms).
Fix: **materialize both boards hourly** into a `board_cache` D1 table (migration 0009: PK realm+kind,
hour_ts, json, updated_at). `scheduled()` runs `buildFlipsBoard`/`buildPairsBoard` right after the cx ingest
and upserts the finished JSON; the routes (`serveBoard` → `serveCachedBoard`) serve that single row as a raw
string (no compute, no re-encode), ETag = data hour. Cold cache self-heals: the first live build after deploy
writes board_cache via `waitUntil`. Verified locally: flips (197 rows) ~40ms, pairs (603) ~10ms straight from
board_cache. If you add another global/hourly board, add a `buildXBoard` + a board_cache kind + a `scheduled()`
upsert. Also: lint-staged prettier was reflowing the huge vendored `data-src/*.json` into giant diffs — now in
`.prettierignore` (data-src/, public/data/, dist/); keep it there.

**Local-dev gotcha:** do NOT seed the worker's local D1 with Node's `node:sqlite` — it bumps the file format
and miniflare/`wrangler dev` can no longer open it (every D1 endpoint 500s). Seed via `wrangler d1 execute
--local --file` instead. Remote was seeded once via `wrangler d1 execute --remote --file` to bootstrap before
the first cron tick.

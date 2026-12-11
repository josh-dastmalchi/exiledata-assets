---
description: "Currency history + outlook, all SHIPPED: currency_snapshots per league (0013, rolled out 2026-09-08), the cx_daily rollup back to 0.1 (0015), /market/history charts, and the /market outlook gated per currency by a leave-one-out backtest. Read the fix section for the schema, retention window, and gzip/timeout traps. R2 is the system of record; D1 is a 90-day hourly serving index + the daily rollup."
type: project
updated: 2026-12-11
---

# Currency analytics rollup

**The user's goal, in their words (2026-09-05):** *"we'd like to use this data for analytics, particularly
the currency snapshots, to help make suggestions on what moves to make in the currency market based on
historic data, so I suspect we'd like to keep that forever"*.

**Why:** it is the first feature that treats the market data as a time series rather than a snapshot, and it
changes what the storage layer is FOR. **How to apply:** read the two structural facts below before
proposing any retention, pruning or schema change to `currency_snapshots` - both were measured, and both
contradict the obvious plan.

## ⭐ The two facts that decide the design (measured 2026-09-05, not assumed)

1. **R2 is already the forever archive, and it is RICHER than D1.** `archiveHour` in
   `worker/src/currencyExchange.ts` writes every hour's raw native payload to
   `currency-exchange/<realm>/<hourTs>.json` (gzipped, immutable, skipped if present) BEFORE deriving D1
   rows. Probed the oldest hour D1 knows (2026-07-05T17:00Z), two midpoints and the newest - all present,
   1.5-2.7 MB each. **One hour = 2,795 markets across SIX leagues** (Forbidden Rites 1369, Runes of Aldur
   917, Standard 253, HC Forbidden Rites 215, HC Runes of Aldur 40, Hardcore 1), each with the full
   quoted-rate band and real stock. D1's `marketsToRows` keeps only the CURRENT league's directed rows.
   → **"Keep the history forever" needs no D1 decision at all.** R2 has no 10 GB ceiling and no per-row
   write billing. Never propose "prune D1 and lose history" - the history is not in D1.
2. **D1's `currency_snapshots` is a serving index for the flips board and the 24h/7d/30d windows**, not the
   system of record. 3,721,630 rows as of 2026-09-05 (~60k/day), `raw` averages only 28 B so the cost is
   row count + `idx_cx_realm_time`, not blobs.

## ✅ THE BLOCKER IS FIXED IN CODE 2026-09-07 (ui `ed65503`, committed, NOT pushed — production steps pending)

Migration **`0013_cx_league.sql`** + a per-league derivation + a `currency-rederive` Workflow. What to know:

- **`league TEXT NOT NULL` is IN the primary key**, reordered to `(realm, league, hour_ts, have, want)` so
  ONE btree serves both `MAX(hour_ts)` and the per-hour range scan — that retired `idx_cx_realm_time`
  (0008), so the table now has 2 btrees where it had 3. `WITHOUT ROWID` (probed against production D1
  first: accepted) puts the row IN the PK btree instead of beside it. `raw` dropped (0010's ratio_low/high
  superseded it; R2 has the untransformed payload).
- **`marketsToRows` labels every public league from `m.league`** instead of filtering to one. Both defects
  die at once. Callers needing ONE league select it out of D1.
- **`pickCurrentLeague` survives but only decides what an UNQUALIFIED read means**, recorded in a new
  `cx_leagues` table so no response path ever calls poe2scout. Reads take `?league=`;
  `GET /currency/leagues` lists them. `board_cache` is (realm, kind), so only the primary league is
  precomputed — other leagues build live.
- ⚠️ **`/currency/flips?league=<non-primary>` returns `count: 0` + a `note`, deliberately.** Its per-leg
  sanity band needs canonical ByCategory prices and the valuation harvest prices ONE league; with an empty
  canonical map `computeBackboneArbitrage` skips every subject, so the honest options were "explain" or
  "drop the band and let a coarse ratio fabricate a 5000% flip".
- **`CX_RETAIN_DAYS = 90`**, trimmed one hour per league per tick. Inert today (63 days held). It exists
  because storing every league took a tick from ~2,535 to ~4,888 rows and D1 never returns space.
- ⚠️ **`readArchivedHour` SNIFFS the gzip magic** rather than assuming. `wrangler r2 object get` returned
  plain JSON for an archived hour (its HTTP client honours the `contentEncoding: gzip` stamp) while the
  binding is documented to return stored bytes — not worth betting a 1,500-hour unattended rebuild on.
- ⚠️⚠️ **THE REBUILD'S REAL CONSTRAINT IS THE PER-INVOCATION SUBREQUEST CAP, NOT THE PER-STEP ONE.** The
  first production run died 156 of 2,160 hours in with `Too many API requests by single Worker
  invocation`, because Workflow steps SHARE an invocation until the instance hibernates. `db.batch()` is
  ONE subrequest, so the fix was `upsertCurrencySnapshots(db, rows, statementsPerBatch)` — the rebuild
  passes **500** (≈10 subrequests per rebuilt hour instead of ~98), `DEFAULT_HOURS_PER_STEP` is 3, and
  `PACE` is 10 s so the instance hibernates between batches. The hourly harvest keeps the proven 50.
  Fixed in ui `d3e57de`, with a regression test on batch SIZES. **Resume is free** — the workflow reads
  its `cxapi-rederive` cursor, so a re-trigger continues rather than redoing hours.
- ⚠️ **The rebuild's `flags` step is time-bounded and non-fatal.** poe2scout was *hanging* (not erroring)
  while this was written, and `poe2scoutFetchJson` had NO request timeout, so the step would have parked
  the whole rebuild on an API the rebuild does not need. ✅ **FIXED 2026-09-08 (ui `77ac86e`):** every
  upstream GET now carries `AbortSignal.timeout(UPSTREAM_TIMEOUT_MS)` (10 s), transport failures retry on
  the same backoff as a 429/5xx, and the hourly cx harvest no longer depends on poe2scout at all — it
  falls back to `cx_leagues` + the `(PL…)` filter. See [league-rollover](league-rollover.md) §1b for the reasoning.

**Verified before commit:** a real 6-hour harvest wrote 29,330 rows over 5 leagues; the R2 replay produced
**identical per-league counts**; the two leagues' `divine→exalted` series differ as seeded (213.9 vs 291.2),
so the label really selects; ETags carry the league; 404s intact.

✅ **ROLLED OUT AND COMPLETE ON PRODUCTION 2026-09-08** (detail + the runbook in [pending-work](pending-work.md)):
**7,867,124 rows over 2,162 hours** (the full 90-day window, 2026-06-10 → 2026-09-08), six leagues, 3423 MB.
The 02:00 UTC tick confirmed the first clean harvest on the new schema (cursor advanced, flips board
re-precomputed). **Runes of Aldur now has a full month of hourly history where it had zero rows**, and
Forbidden Rites' series starts at its actual launch hour (2026-09-04 22:00) — which is the strongest
correctness signal available, since only genuine per-market labels reproduce a league's launch timestamp.
⚠️ **A plain `COUNT(*)` over the table takes 92 s now.** So the rollup's job is no longer "make history
exist" but "make it queryable": full scans are already impractical, and `?window=all` on the history route
is the worst case.

## ⛔ The BLOCKER as found 2026-09-07 (user asked "are we actually getting data from both leagues?") — NO

The user was right. Two leagues are current (Runes of Aldur + Forbidden Rites/0.5.5) and **D1 captures one**:

- **`currency_snapshots` has NO `league` COLUMN AT ALL.** PK is `(hour_ts, realm, have_currency,
  want_currency)`. `marketsToRows` takes a league only to FILTER (`if (m.league !== league) continue`) and
  the emitted row drops it. So 3.7M rows are an **unlabelled splice of two different economies**, switching
  when the league pick flipped around 2026-09-04. Visible in rows/day: ~49-54k through 09-03, then 35,452
  (09-04) → 30,526 (09-05) → 56,824 (09-06). Any long-horizon query silently crosses that seam.
- ⚠️⚠️ **Worse: a historical hour is filtered by the league current WHEN THE HARVEST RUNS, not the league
  live during that hour.** The cursor walks up to `MAX_HOURS_PER_TICK` (6) hours per tick, so after a flip a
  catch-up derives old hours against the NEW league and yields **zero rows** for them — observed directly:
  `[cx] {"league":"Forbidden Rites","hoursProcessed":6,"rows":0}`. Rows are silently dropped, not mislabelled.
- **`item_prices` / `valuations` are single-league by design too:** `discoverHarvest` picks ONE league.
  item_prices has ONLY Forbidden Rites (17,059 recent rows, zero Runes of Aldur); `valuations` still holds
  1,092 Runes of Aldur rows **frozen at 2026-09-04** next to 635 live Forbidden Rites ones (that stale
  residue is [worker-review](worker-review.md) #4's shape).

✅ **Nothing is lost, because R2 has it all** — one archived hour = 2,795 markets across 6 leagues
(Forbidden Rites 1369, Runes of Aldur 917, Standard 253, HC variants, Hardcore). So the ARCHIVE is complete
and the DERIVATION is what's lossy, which means the history is **re-derivable** once the schema can hold it.

**So the rollup work started with a schema fix, not a query** — done, see the section above. ⚠️ The lesson
worth keeping: `pickCurrentLeague` is still right for the things that must name ONE league (the flips
board, the valuation snapshot); it is the wrong QUESTION for a per-hour derivation, where the payload
already names the league per market.

## ⭐⭐ 2026-10-05: GGG's feed serves history back to 0.1 — R2 is NOT "everything"

I told the user league-cycle data was thin ("~2 leagues since June"); they said "I thought we had API access
to all the leagues since 0.1". **They were right.** `web.poecdn.com/api/currency-exchange/poe2/<unixHour>`
serves ANY past hour: first non-empty hour is **2024-12-06T23:00Z** (0.1 launch). Probed: 0.1 Standard/HC,
Dawn of the Hunt (2025-04), Rise of the Abyssal (2025-09), Fate of the Vaal (2026-01), Runes of Aldur, all
present with full market counts; ~1.8 MB/hour uncompressed, ~57 KB gzipped.
⚠️ I then claimed R2 "only starts ~2026-06" and planned a backfill — ALSO WRONG: `currency-backfill`
(CurrencyBackfillWorkflow, CX_GENESIS) had already archived genesis → 2026-07-23 (cursor `cxapi-backfill`),
and the harvest covers since. R2 is complete. Check `poller_state` before planning any archive work.
Same failure twice as [dont-declare-data-absent](dont-declare-data-absent.md): bounded by what I assumed we stored.
User decision 2026-10-05: **history CHARTS only for now** (no suggestions yet).

## ✅ SHIPPED 2026-10-05 ~03:20 UTC (10-06): ui `eadc0d7` pushed; 0015 applied remote FIRST (verified in
sqlite_master); deploy registered `currency-daily` after ~5.5 min; backfill instance
`5190ad2a-8617-4023-a698-d32b2530e74c` triggered, ~16 s/day (6-7 s step + 10 s pace) → ~3 h for ~670 days.
First days verified in prod cx_daily (0.1 Standard from 2024-12-07). If it died, re-trigger: it resumes
from `cx-daily-backfill`. The same deploy carried the stuck 09-25 tree/poster commits (arsonist-2 → 301 live).

✅ Backfill COMPLETED overnight: 12 leagues, 2024-12-07 → 2026-10-05, D1 +~270 MB (3.67 GB); cron rolled
10-05 itself.

## ✅ UI chart page SHIPPED 2026-10-06 (ui `5bfea50` pushed; deploy not watched)
`/market/history` (`currency-history-page.ts`, `price-chart.ts`, pure `price-chart.geometry.ts` + spec),
query params `c` (snapshot key, e.g. divine) / `in` (exalted|chaos|divine) / `league` / `range`
(7d|30d|90d|all). Plain SVG at measured width, `--color-series` token (cyan, validated with the dataviz
script vs ground #070a12), `fmtRate` for sub-1 rates, "Price history" atop the market rail (26 pages link
it). Real build 7250 routes; sitemap vs LIVE = exactly +1 `/market/history`.
Verified by screenshots against PRODUCTION data via a scratchpad proxy on :8787 (`api-proxy.mjs`) under
ng serve, since local D1 has no history. ⚠️ Two bugs only the screenshots/measurement found:
(1) Standard's thin market has single hours at 10-30x the day's price, so a y-scale fitted to the BAND
flattened the line; the scale now fits the line and the band is clamped. (2) An SVG with a pixel `width`
attribute props its container open, so the chart never shrank after a resize; fixed with
`contain: inline-size` on the host. Measure by RESIZING a loaded page, not only by loading at each width.
Ideas not built: per-row "history" links from the flips board and category tables. (✅ Built 2026-10-14,
ui `6658c28`: `history-link.ts`, used by the flips board, category tables and outlook.)

## Suggestions layer: DESIGN TALK 2026-10-06 (nothing built)
⭐ Measured: Exalted DEFLATES hard every league (Divine in Exalted day1→day30: DotH 28→165, RotA 62→402,
FotV 35→387, RoA 17→390, FR 30→665; Chaos 1→6..70 Ex). So "cheap vs its average" in Exalted terms is just
Exalted inflation: signals must be in Divine or vs a basket. Direction repeats across leagues, magnitude and
timing do not (FR fast, FotV peaked ~day 14). 5 leagues = "rose in 4 of 5", never a price forecast.
Principle agreed in the pitch: every signal backtested on past leagues NET OF SPREAD, shown with its record.
User's answers: horizon = **hold for days/weeks** + **what to hold wealth in**; history = **softcore
challenge leagues only**; the user has a **rule of thumb they want tested first** (ask for it / see the
conversation). Not chosen: same-day swings, when-to-sell-drops.

### Rule-of-thumb backtest 2026-10-06 (scratchpad rules.mjs, against the live API, Divine terms)
User's rule: Ex → Chaos ~day 3-4, then → Divine. Staying in Exalted lost 25-76% by day 14 and 71-83% by
day 30 in 5/5 leagues (vs Divine on day 4); the Chaos detour beat straight-to-Divine in 3/5 (DotH, RoA,
FR; RoA +500% because Chaos ~1 Ex early), a coin flip in RotA/FotV (-45%..+26% by switch day); gains
land by day 14-21. ⚠️ Unique rule NOT answerable: past leagues' price_daily holds only the top-100 items
picked AFTER the fact (selection bias: cheap-on-day-7 uniques in it all "appreciated", e.g. Atziri's
Splendour 40 → 20,519 Ex). Fix would be backfill-history.mjs with all uniques; **user declined: "the
unique thing isn't worth it for now, just currency is a good start"** (2026-10-06).
✅ SHIPPED 2026-10-06 (ui `202008d` pushed; deploy not watched): `worker/src/outlook.ts` (pure, tested) +
`GET /currency/outlook` + `hold-outlook.ts` panel on **/market** above the flips board (moved off
/market/history: that page's h1 names the selected currency). Ex & Chaos vs holding Divine, next 7/14 days
from today's league day, per past softcore league; divergence flags = outside EVERY past league's range
(since day 3; last week, only once that window differs). User REJECTED featuring their own rule
([suggestions-evidence-only](suggestions-evidence-only.md)). Live at day 32: Chaos -23% last week vs past -12..+7% → flagged.
Replay day 10: Exalted -74% vs past -50..+26% → flagged. No migration; one push ships worker + UI.
✅ 2026-10-06 review fixes SHIPPED with v2 (ui `d684068` + `a52e333`, pushed): ⭐ league DAY 1 = first day
with ≥12 h of Divine/Exalted trading (`leagueAnchor`): FotV/RoA/FR launched ~23:00 UTC so their first UTC
day had ONE hour, their days ran one ahead of DotH/RotA; divergence needs a 5-point margin
(`DIVERGENCE_MARGIN`); launch day → 200 `pending`; outlook loads via `loadDailyMarketHistories` (one
db.batch per league); chart aria-live; history "Change over range" from first ≥12 h day. Noted NOT fixed:
past-league tails after a successor launches (matters from ~day 90); history picker only lists the current
snapshot's currencies.
⭐ 2026-11-13 RE-MEASURED (user: "I bet they diverge a lot earlier", then "maybe the feature isn't useful"):
"day 90" was WRONG as the problem. Trading (Divine volume in Div/Ex, 7d mean) halves by day 28-50 and is <25%
by day 35-72; successors launched days 99-169. Leave-one-out backtest IN THE PANEL'S MEASURE (vs basket): other
leagues' median direction calls the held-out one >=80% only early; after ~day 40 coin flip or worse for every
currency. ⚠️ vs-Divine and vs-basket give DIFFERENT windows (Exalted 28 vs 9; Chaos 14 vs 35); always test in the
metric the panel shows. USER DECISIONS: per-currency windows from the backtest; REMOVE the intro paragraph, the
divergence ⚠ flags and row markers, and add NO disclaimers. SHIPPED ui `163ecbd` (2026-11-13): outlook.ts
`isReliable` (leave-one-out over PAST leagues, ±7 days pooled, >=80% at both 7d and 14d, >=16 calls, inside a
run of >=7 passing days; the run rule kills late 3-6 day luck windows), divergence code deleted, panel renders
NOTHING when no hub qualifies (also pending/error/loading). Windows at FR: Divine 1-11, Ex 1-9, Greater Ex 1-19,
Chaos 1-35, Greater Chaos 1-15+30-39, Chance 16-29; Perfect Ex/Chaos + Alchemy never. FR day 70 = hidden.
⚠️ A D1 query with `league IN (...)` + OR'd pairs read 1.09M rows; per (league,pair) equality = ~1 read/row.
v2 (ui `d684068`), user asked for chance, alchemy, divine + greater/perfect
ex/chaos: 9 currencies, priced in Exalted, measured vs an equal-weight GEOMETRIC-MEAN BASKET of the 5 that
traded in every league (Divine, Ex, Chaos, Chance, Alch) — vs Divine, Divine was always 0%. Greater/Perfect
did NOT exist in Dawn of the Hunt → outside the basket, n=3. Panel = ranked table by 14-day median.
Day 32 result: Chaos family beat the mix in every past league (14d +55..+107%), Divine +26%, Chance/Alch
lost. ⚠️ Phone overflow trap: a `<details>` / custom-element grid item sizes to its content's min width,
so a wide inner table props the page open; the page CLIPS horizontal overflow, so
`scrollWidth - innerWidth` reads 0 — measure element rects instead.

## (build notes)
`migrations/0015_cx_daily.sql` (cx_daily + cx_leagues.first_day_ts/last_day_ts), `worker/src/cxDaily.ts`
(createDayRollup / orientDaily / rollupDayFromArchive / runDailyRollup), `cxDailyWorkflow.ts`
(`currency-daily`, 1 day/step, 10 s pace), cron hook in index.ts, history route grain switch (≤30d hourly,
90d/all/past league daily), `getCxLeague`, README section + rollout. One row per MARKET (canonical a<b),
not per direction: reciprocals are exact. 13 new tests; `npm run check` green.
Verified end to end on worker:dev: seeded local R2 with real 2026-01-15 hours, cron rolled it (3,306 rows,
4 leagues), API Divine→Exalted Fate of the Vaal = 343.3438420831317 = independent calc from raw feed.
Measured: a day = ~130-300 ms CPU, ~3.3k rows/day all leagues → no `cpu_ms` change needed.
**Rollout order (additive, the harvest writes the new columns): apply 0015 remote → push → trigger
`currency-daily`.** Next: the UI chart page (plain SVG, league picker, 30d/90d/all).

## What is actually missing

✅ Update 2026-12-11: this section predates the build above. The rollup is `cx_daily` (0015, D1, daily grain,
every league back to 0.1), and `/currency/:currency/history` now serves `90d`/`all` from it (the hourly table
only up to 30d, `HOURLY_MAX_WINDOW` in `worker/src/index.ts`), edge-cached, so the unbounded scan below is gone.
Kept for the reasoning.

A **queryable rollup**. ~1,500 gzipped JSON blobs in R2 is the wrong shape for "which move should I make":
every question means a full scan. The build is a compaction pass - R2 stays the system of record, and a
compact per-pair aggregate (per hour, and/or per day) becomes the analytics surface. Open choices, none
decided: rollup in D1 vs Parquet-in-R2; hourly vs daily grain; whether to cover all six leagues (R2 has
them; D1 has never stored them) or only softcore trade.

⚠️ `/currency/:currency/history?window=all` is an unbounded scan over the whole table today
(`index.ts` history route) - whatever rollup lands should give that route a bounded source.

Related, and NOT the same task: [worker-review](worker-review.md) #5/#6 (the `item_prices` blob reclaim and the dead
`/currency/pairs` precompute) are storage hygiene, not this feature. See [currency-arbitrage-feature](currency-arbitrage-feature.md) for
the shipped flips board this would extend, [pending-work](pending-work.md), [local-dev-and-deploy](local-dev-and-deploy.md).

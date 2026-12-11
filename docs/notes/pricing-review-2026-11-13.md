---
description: "2026-11-13 review of the pricing tooling (snapshot, flips, filter). ALL THREE FIXED AND PUSHED: missed deploy (empty-commit retrigger f658f9f), /filter multi-base + INCOMPLETE (f84d089), flips at worst-case quotes (38c7116, build started 16:40 UTC)."
type: project
updated: 2026-12-11
---

# Pricing review 2026-11-13

Findings from the user's "look at our pricing tooling for bugs/improvements" (2026-11-13); all three were fixed the
same day (marked below):

1. **ui `aa57caf` (exchange valuation + pairs fix) pushed 15:38 UTC but NEVER DEPLOYED.** `wrangler deployments
   list` newest = 2026-11-12 23:28; 16:00 snapshot still 638/638 `observed`. Local `npm run build` is green (7345
   routes), so not a code break. The account token gets 401 on the Workers Builds API, so build logs need the
   dashboard. ⭐ DIAGNOSED: `gh api repos/josh-dastmalchi/exiledata-ui/commits/<sha>/check-runs` showed NO
   "Workers Builds: exiledata-worker" run at all on aa57caf (yesterday's 4dcbd7d had one) = the push webhook
   never fired a build, not a failed build. FIXED by an empty commit `f658f9f` (user prefers git push over
   wrangler; "no, git push is right"): build started 16:14:59 within 16 s.
2. ✅ SHIPPED (ui `f84d089`). ⭐ USER: INCOMPLETE uniques DO drop and people buy them
   "for fun", so the /market row is REAL, keep it. Fix was in /filter only: `uniques.byName` is now
   `{ bases: [{baseType, ambiguous}], cells }` (all drop bases per name; Grand Spectrum x3 jewels, and 4 uniques
   on a base + its Cruel/Endgame tier: Seeing Stars, The Surrender, Voll's Protector, Hand of Wisdom and
   Action), and `isPlaceholderUnique` names get NO entry (user's call: one merged poe2scout price must not
   light 30 bases). ORIGINAL: **`INCOMPLETE` placeholder unique leaks into pricing.** 30 dat placeholder uniques named `INCOMPLETE`; copy-catalog
   skips them for pages but `filter-catalog.json` keeps `byName.INCOMPLETE` (War Spear, ambiguous) and the worker
   catalog map resolves it. poe2scout lists an "INCOMPLETE" unique at ~409k ex (11 listings) → a /market weapon row,
   AND /filter's best-value-per-base sets War Spear (Daevata's Wind's base) to top tier for everyone.
3. ✅ SHIPPED (ui `38c7116`; user chose "option 1"; user has no character in the
   live league, so it was settled from DATA). Measured with the hour's quoted band: only 19 of 92 board
   flips survived worst-case quotes; median leg quote spread 2x/hour, up to 27x. `computeBackboneArbitrage` now
   prices each leg (and the hub conversions) at the WORST quote of the hour (`ratioLow`/`ratioHigh`, loaded by
   `loadSnapshotsForHour`), picks hubs on that, `arbitragePct` = worst case, new `bestPct` + `ArbitrageSide.best`
   = upside; rows without a band fall back to VWAP. Live hour → 16 flips >= 5% (was 92). UI: "up to +X%" under
   Profit, presets 5/10/25/50, default 10%, footnote rewritten. ORIGINAL: **Flips board "Profit" is not a buy/sell spread.** `marketToRows` writes exact reciprocals, so per hub
   buy cost == sell proceeds (165/165 live). Every flip is a gap BETWEEN hubs' realized VWAPs; 92% go
   cheap-hub → dear-hub, and 51 of 92 still show >= +25% over a full 24h on liquid items (Greater Exalted,
   Scrap), i.e. structural, not an arbitrage that closes. Same coarse-ratio effect as [poe2scout-upstream](poe2scout-upstream.md).
   UI says "Do this" / "Profit". Unused data that could make it honest: `ratio_low`/`ratio_high` quoted band.
   Needs the user's in-game knowledge on whether such trades fill.

Still-open older items touching pricing: [worker-review](worker-review.md) #8 (no route/SQL tests; new `loadHubVwaps` SQL
untested against D1), #9 (no status surface for cx ingest / deploy drift). (#12, the cold 304, was FIXED the same day in
ui `b2075f2`.)

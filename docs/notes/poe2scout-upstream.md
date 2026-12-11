---
description: "poe2scout API after its .NET migration (checked 2026-11-12): shape unchanged for everything the worker reads; its currency CurrentPrice is noisy (±20-25%) vs GGG's first-party CX rate, long-standing, not a migration bug"
type: reference
updated: 2026-12-11
---

# poe2scout upstream

Sibling clone `C:\dev\poe2scout` (fetch only). The worker reads 4 endpoints via `worker/src/poe2scout.ts`:
`/poe2/Leagues`, `/Leagues/<L>/Items/Categories`, `/Currencies/ByCategory`, `/Uniques/ByCategory`.

**2026-11-12 check (scratchpad probe, generic UA):** after poe2scout's Python→.NET port (on their
`release` branch Aug–Sep 2026, last change 2026-10-24) every field we parse is present, PascalCase,
prices numeric. Only visible change: `PriceLogs[].Time` is now .NET-style `2026-11-13T00:00:00.0000000Z`;
`priceLogTimeToUnix` parses it correctly and `.slice(0,10)` still yields the day. Production harvest
healthy (`/api/valuation/status`). Responses now carry extra fields (IconUrl, *ItemId, IsChanceable,
ItemMetadata mods); harmless.

**Data-quality finding, NOT a break:** poe2scout's currency `CurrentPrice` swings hard hour to hour —
divine 478–749 ex over 4 days in our `item_prices` samples, while GGG's own CX hourly median (our
`/api/currency/<id>/history`) held 620–680. Their in-progress-day PriceLog point can be ~30% off (divine
458 vs GGG 640 at 00:00 UTC 2026-11-13). The noise predates the migration.

**What is poe2scout-priced TODAY (user assumed it was all CX; it isn't; as of 2026-11-12, before the change below):** the valuation snapshot
(`valuations` table → R2 `latest.json`) is 100% poe2scout, so the /market currency TABLES, /market index,
/filter tiers AND the flips board's canonical band (`loadCurrencyCanonical`) all use poe2scout. Only
flips legs, outlook and /market/history charts are CX. Bridge already exists: `valuations.catalog_id` =
GGG metadata id.

**SHIPPED 2026-11-13 (ui `aa57caf`, deployed via retrigger `f658f9f`; LIVE from the 17:00 UTC harvest: 457 exchange / 181 poe2scout currency rows):** `worker/src/exchangeValuation.ts`
prices snapshot currencies from a 24h CX VWAP in the NEAREST market (Exalted below 1 div, Divine above,
Chaos last); computed once in the Workflow `discover` step, applied in `itemToRecords` →
`provenance: 'exchange'`, the `listings` COLUMN carries traded volume for those rows and the snapshot splits
it to `traded24h`. Skipped entirely if refUnit != exalted or the CX ingest is >6h stale. UI: "Traded (24h)"
column + `est` badge on poe2scout fallback rows in exchange sections. item_prices/price_daily stay pure poe2scout.
⚠️ Never average across hubs: coarse integer ratios fake cheap items' prices (Regal 1.24 ex direct vs
10.5 ex via divine). Coverage 469/638 currency rows at hub vol >= 20; keep poe2scout as fallback for the
rest (reliquary keys, thin runes/essences). Values move a lot: median |Δ| 30-45% even on well-listed
rows; poe2scout's worst rows are 1-listing round numbers (1.00, 3.00).

**Separate bug, FIXED in the same change:** `/api/currency/pairs` served a `board_cache` row from
2026-09-07 forever (pairs stopped being precomputed but `serveBoard` still read the cache row); now only
`flips` uses board_cache. UI doesn't call pairs. See [worker-review](worker-review.md).

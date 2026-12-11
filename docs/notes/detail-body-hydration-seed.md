---
description: "Why the item/augment/gem/support detail bodies hydrate from a TransferState seed (util/hydration-seed.ts), and the lost-first-tap bug that happened without it. Read before touching those @defer blocks or their loaders."
type: project
updated: 2026-09-25
---

# Detail body hydration seed

Found 2026-09-25 (live): on /items/:view/:slug, /augments/:slug, /items/gem/:slug and /supports/:slug the FIRST
click or tap on any link inside the detail body did nothing: 0/4 click, 0/4 tap, 4/4 hover-then-click on
exiledata.com. On a phone (no hover) every first tap was lost.

**Cause:** the body sits in `@defer (hydrate on hover; hydrate on interaction)` and loads its slice in an effect.
Hydration therefore rendered "Loading…" for a frame, which REPLACED the server DOM; event replay then delivered
the click to a detached node. Proven by tagging the anchor: `isConnected` false after one click.

**Rejected fixes, with the evidence:**
- Prefetch on load + `hydrate when dataReady()`: works (3/3), but costs a slice fetch on every deep link.
- Fetch on first touch/pointer (the user's suggestion): does NOT work. A replayed click hydrates its block AT ONCE,
  ignoring `hydrate when`, so an early tap still hydrated with no data (traced: tap at 207 ms, app hydrated 261 ms,
  a second slice request at 301 ms = the premature hydration).

**Fix SHIPPED 2026-09-25 (ui `7a2d2a6`):** `util/hydration-seed.ts` `hydrationSeed(name, key, serverValue)`.
The server writes the ONE entity into TransferState; the hydrating body renders `loaded ?? seed` and skips its
loaders when seeded. Result: first click/tap 3/3 on every host, the server link node survives hydration, and a
deep link now makes NO slice request even on hover (augments used to fetch the whole file then). Cost ~1-2 KB
brotli per detail page (4,268 pages carry a seed). Templates gate "Loading…" on `!item() && !slice()`.

**How to apply:** any new lazily hydrated body must render at hydration exactly what the server rendered. Test
with a tagged node + one click, not by reading. Playwright: scope link locators to the body and `:visible` (the
always-rendered nav hides duplicate links). See [nav-seo-crawlability](nav-seo-crawlability.md).

---
description: "Local sibling repo C:\\dev\\exile2exile — competitor PoE2 build site (Laravel/React); learnings + missing features"
type: reference
updated: 2026-12-14
---

# exile2exile reference

`C:\dev\exile2exile` — a competitor PoE2 build companion site (live `poe.rajtik.com`), by the SAME
author (rajtik76) as [poe2-toolkit-reference](poe2-toolkit-reference.md). Surveyed 2026-07-16. Stack: Laravel 13 + Inertia +
React 19 + Tailwind v4 + PixiJS 8; **no SSR** (client-rendered SPA) — we're ahead there (we prerender).
Deployed via Nixpacks→Coolify with a symlink-swap release + a GitHub Actions "Contract" test gate.

**Data:** consumes the author's own `@poe2-toolkit/*` packages (tree-core + tree-react for the tree),
extracts via the toolkit extractors, and pulls unique MODS from PathOfBuilding-PoE2 daily
(`poe2:sync-pob-uniques`) — validating that PoB is a viable unique→mods source (see
[pathofbuilding-poe2-reference](pathofbuilding-poe2-reference.md)). Economy from poe2scout, 6h sync (same source as our /valuation).
Update 2026-12-11: no longer the same source. Our page is `/market` now, and it prices currencies from our
own Currency Exchange data (ui `aa57caf`); poe2scout is the fallback for rows the exchange cannot price
(`worker/src/exchangeValuation.ts` header).

**Features it has that we LACK** (product-scope, not built): full **build planner** (passive tree +
skill/support gems + equipment paper-doll with editable per-mod rolls + markdown notes + PoB/pobb.in
import), an **interactive tree allocator** with weapon-set painting + PoB import, and a NeverSink-base
**overlay economy filter**. Roadmap headline = character-vs-guide **diff** (GGG account API). If we ever
build a planner, exile2exile is the design template (`resources/js/components/passive-tree/`, `app/Pob/`,
`resources/js/pages/planner/`).

**The one idea we flagged to borrow:** their patch detector speaks GGG's **binary TCP patch-server
protocol** — connect `patch.pathofexile2.com:13060`, send handshake `\x01\x07`, parse the CDN base URL
out of the UTF-16LE reply, regex the build string. Authoritative + cleaner than our current
GitHub-commit + CDN-`HEAD` discovery. Basis for the parked Part-3 poller (the user SKIPPED it; see
[pipeline-upgrades-status](pipeline-upgrades-status.md)). Their symlink-swap deploy doesn't transfer (we're git-push→Cloudflare);
only the **contract-test-gate** idea does.

## How they use tree-core (surveyed 2026-12-14, their HEAD `bebec39`, tree-core ^3.6.0)

- **Source:** `tree-extractor` ONLY (game files, `tools/poe-data-extract/tree/publish.mjs`), never GGG's web export,
  so `normalizeGggTree(raw)` runs with ZERO app-side fixes (see [app-side-upstream-fixes](app-side-upstream-fixes.md)
  for why). The price (the user, 2026-12-14): GGG's export ships BEFORE the game data, so their tree lags a patch;
  they also have no ascendancy flavour banners and no Lessons in War placeholder handling.
- **Per-patch tree snapshots** (`/tree/patches/<patch>`, `app/Services/TreeSnapshots.php`) and a **build migration**
  (`resources/js/lib/treeMigration.ts`): nodes matched by skill id, re-pathed with `pruneAllocation`, and a report of
  changed / removed / disconnected nodes; 1.0's folded choice nodes become variant picks by effect id. Builds store
  the class by NAME and picks by effect id.
- Tooltips: `shownNode` (override + attribute/variant pick in one call), drawn by `tooltip-core` (framework-free)
  + `tooltip-react`, with keyword links from `statsMarkup`. Attribute picks (Str/Dex/Int) on generic nodes supported.
- Contract test (`tests/Contract/GameDataContractTest.php`) gates a release on every class + ascendancy portrait
  and both hub rings existing on disk.
- Ours (2026-12-14): was share link `c=<class index>`, `v=<skill>.<option index>`, no prune on load, no attribute picks.
  The same day we took the link fixes (class by name, picks by effect id, prune on load) and attribute picks; see
  [skilltree-feature](skilltree-feature.md). Not taken: per-patch tree snapshots + a tree-version stamp. `TREE_VERSION =
  '0_5'` is still stale (a tag only).

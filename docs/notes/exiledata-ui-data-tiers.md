---
description: "How exiledata-ui loads the catalog (index / per-route slices; the old full tier is GONE, search.json replaced it), TransferState hydration via loadOnce, and that routes are hand-maintained"
type: project
updated: 2027-01-01
---

# Exiledata UI data tiers

The exiledata-ui Item/Mod browser loads the version-pinned catalog in **tiers**, built by
`scripts/copy-catalog.mjs` into `public/data/` (gitignored) and loaded by the thin `CatalogService`.
`FRONTEND.md` in exiledata-ui carries the current detail; this note is the why.

1. **`index.json`** — top-level nav + provenance. Tiny; loaded once via `loadIndex()`. Shape is
   `sections[]`: **Items**, **Modifiers**, **Skills** (`SectionId` = `items | skills | modifiers`), with
   an `itemsNav` entry per class. A class's mod pools hang off its nav entry as
   `mods: [{slug,label,count}]` (1:1 classes share their slug; armour/jewel/tablet split into several).
   Routed switchers are `<a>` links with `aria-current`; in-page state toggles (grouping, rarity) use
   the `ToggleGroup` primitive (`ui/toggle-group`, on `@angular/aria` listbox). Shared styles are
   `@utility`s in `styles.css` (`section-head`, `panel`, `seg-active`/`seg-idle`).
2. **Per-route slices** `items/<slug>.json`, `mods/<slug>.json` — the fast path; each page loads
   only its own few-KB slice (e.g. the buckler mod page = ~118 KB vs the 5.7 MB full affix file).
   `loadItemSlice()` / `loadModSlice()`, cached. All view logic (gem/currency splits, mod-pool
   matching by domain+tag) is precomputed in the build script, not the runtime service.
3. **Cross-cutting files**: the slim `search.json` (plus `tips/` and `keyword-tips.json`). There is no
   full tier: `loadFull()` went in ui `8dd27e3` (2026-06-30) and the copy of `base-items.json` +
   `affixes.json` into `public/data` in ui `b321157` (2026-07-23), because nothing fetched them. Both
   stay in `data-src/`, where the build scripts read them.

**Slicing is additive:** never reconstruct a global view from many slices. A cross-cutting feature gets
its own compact file, as search did.

**Routes are HAND-MAINTAINED** explicit `itemRoute('<slug>')` / `modRoute('<slug>')` calls in
`src/app/app.routes.ts` (slug carried in route `data`, component reads `route.data`; URLs are
`/items/<slug>` & `/modifiers/<slug>`, though the `/data/mods/*` slice path kept its name — the section
is derived from nav membership, not the URL). Slices +
`index.json` regenerate per patch automatically; the routes do **not** — reconcile when a patch
adds/removes a class, mechanic, or split view (see the catalog-extraction skill, Step 5, and
`FRONTEND.md`).

**Detail pages.** Gems: `/items/gem/:slug` (own component, per-gem slice `gems/<slug>.json`). All
other bases: a generic `ItemDetailPage` at `/items/:view/:slug` that **reuses the view's class
slice** (no per-item file) — loads `items/<view>.json`, finds the base by its `detailSlug`
(copy-catalog assigns one per-slice-unique to every non-gem base). Both are prerendered per base via
`getPrerenderParams` in `app.routes.server.ts` (enumerated from the slices on disk, not hand-listed).
Item cards link through. As of this work the build is ~2904 static routes (755 gems + 2039 item
details + ~110 views). The generic route is 3-segment so it never shadows the 2-segment view routes.

**This is true SSG (static, no server).** `angular.json` `outputMode: "static"`, every route
`RenderMode.Prerender` except the three WebGL trees, which are `RenderMode.Client` (`app.routes.server.ts`). At build, a **server-only** `ServerDataInterceptor`
(`interceptors/server-data.interceptor.ts`, provided only in `app.config.server.ts` via
`HTTP_INTERCEPTORS` + `withInterceptorsFromDi()`) feeds `/data/*` from disk so each route prerenders
and stashes its index+slice into `TransferState`. On the client `CatalogService` reads those **straight
from TransferState synchronously** (`readTransferData()` / `loadOnce()` in
`interceptors/data-transfer.ts`), not via async HttpClient — required because the
nav chrome is data-driven, so an async read flashed empty before hydrating. The browser fetches no
`/data` on initial load. `npm run build` prerenders every route (~7,900 now) into the static `browser/`
folder, which the Cloudflare Worker serves as assets: no Node server. Prod first load ≈ 98 KB gz (88 KB
cached framework) when measured at launch; static TTFB ~2 ms.
The framework JS is Angular's hydration runtime — the floor for keeping search interactive; truly
near-zero-JS would mean dropping hydration / islands. Dev (`ng serve`) renders per request with live
reload, so the SSG win is only in the built output. See [exiledata-extraction-tooling](exiledata-extraction-tooling.md),
[ui-container-grid-preference](ui-container-grid-preference.md).

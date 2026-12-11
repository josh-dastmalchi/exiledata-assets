---
description: "recipe for adding a new self-contained, dataset-backed feature page to exiledata-ui — bestiary is the canonical template; 5 touchpoints across the two repos"
type: reference
updated: 2026-12-11
---

# Dataset-backed page recipe

To add a new feature page in `exiledata-ui` backed by its OWN dataset (not the shared item catalog),
mirror the **bestiary** feature — the canonical template (guide/glossary followed it too). Five
touchpoints, extraction repo → UI repo:

1. **Resolver** (`exiledata-extraction/dat-export/resolve-<x>.ts`, `npm run resolve:<x>`): read the
   extracted `tables/English/*.json`, emit `../data/<x>.json` with a `provenance` block + `$schema`
   (+ a `<x>.schema.json`). Model on `resolve-monsters.ts` / `resolve-stat-descriptions.ts`.
2. **Vendor** into the UI: add the file to `FILES` in `dat-export/sync-ui-data.ts`, run
   `npm run sync:ui` → copies to `exiledata-ui/data-src/` (committed; CI checks out only the UI repo).
   (Update 2026-12-11: `FILES` is no longer hand-edited; `catalog-inputs.ts` scans copy-catalog.mjs's own
   reads, so step 3's read IS the registration. `sync:ui` also re-stages `public/data`.)
3. **Emit** the served tier: add a block in `exiledata-ui/scripts/copy-catalog.mjs` (near the
   bestiary block) reading `data-src/<x>.json` → write `public/data/<x>.json` (or a subtree). Degrade
   gracefully if the input is missing (optional input pattern). `public/data/` is gitignored/served
   at `/data/*`; `prebuild`/`prestart` run copy-catalog.
4. **Thin loader service**: `fromTransfer<T>('/data/<x>.json')` first, `http.get` fallback (mirror
   `bestiary.service.ts` / `catalog.service.ts`) so prerendered pages hydrate without a refetch
   (`ServerDataInterceptor` inlines any `/data/*` into TransferState during prerender).
   (Update 2026-12-11: that is now one helper, `loadOnce<T>(url, { apply, fail, label })` as a field
   initialiser, or `readTransferData` for per-key loaders, both in `interceptors/data-transfer.ts`.)
5. **Route + nav**: add the lazy route in `app.routes.ts`; a single static page needs NO
   `app.routes.server.ts` entry (the `**` Prerender catch-all covers it — only per-slug detail pages
   need a `getPrerenderParams`). Add a static `<a routerLink>` in `browse-shell.html`'s `#sectionNav`
   (covers desktop header + mobile drawer). (Update 2026-12-11: the nav is now data, add an entry to
   `NAV_MENUS` in `ui/site-nav.ts`, which feeds the header, mobile panel and footer.)

Verify with a real build: `npm --prefix /c/dev/exiledata-ui run watch` (or one-shot `run build`),
then inspect `dist/.../<route>/index.html` for rendered content + TransferState inlining. (`watch` now
writes `dist/watch`; for iteration `ng serve` is the loop, see [exiledata-ui-dev-server](exiledata-ui-dev-server.md).) Restart the
watch after adding a new lazy component (esbuild caches module resolution).

Everything else (routing, prerender, `/data/*`, TransferState, item-frame chrome, extraction tooling)
is already covered by AGENTS.md + [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [exiledata-extraction-tooling](exiledata-extraction-tooling.md),
[ingame-item-frame](ingame-item-frame.md), [local-dev-and-deploy](local-dev-and-deploy.md). Example that used this recipe: [keyword-popups-glossary](keyword-popups-glossary.md).

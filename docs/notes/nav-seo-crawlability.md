---
description: "The top-nav dropdown panels must be ALWAYS RENDERED and hidden with CSS, never behind @if — an @if keeps the site's only page-to-page links out of the DOM, and Googlebot renders but never hovers. Fixed with [class.hidden]; SHIPPED 2026-07-31 in ui 23029b9. Discovery was never broken (sitemap.xml covers all 6190 URLs); internal linking was."
type: project
updated: 2026-12-11
---

# Nav SEO / crawlability

Found 2026-07-31 while checking why the user couldn't see the new `/atlas` link. The link was correctly
wired into `browse-shell.ts`'s Endgame nav group, but **grepping the prerendered HTML for `/atlas` found
nothing on any page** — which is what surfaced the real problem. (The user's immediate issue was a
separate thing: a stale `ng serve` predating the `app.routes.ts` edit — see [exiledata-ui-dev-server](exiledata-ui-dev-server.md).)

## ⚠️ THE RULE

**A nav dropdown panel must be in the DOM at all times and hidden with CSS. Never `@if`.**

`browse-shell.html` had the panel behind `@if (openMenu() === m.label)`. Consequences:
- The prerendered HTML contained **no internal page-to-page links at all** — every section link on the
  site lives in those panels.
- **A JS-rendering crawler was no better off. Googlebot renders but never hovers**, so the condition is
  never true for it either. This is the part that's easy to get wrong: "Google executes JS" does not
  rescue content gated on a pointer event.

Fix: drop the `@if`, add `[class.hidden]="openMenu() !== m.label"`. Measured per page, before → after:
homepage 85 links → 85 + all 11 sections; `/atlas` 3 → 28; a monster page ~5 → 30. All 7 panels render
with `hidden` present, so nothing is visible until hover — behaviour unchanged.

**Why `hidden` (display:none) and not `invisible`/`opacity-0`:**
- Google still finds and follows `<a href>` inside a `display:none` container. It discounts hidden
  *text* for ranking; links are crawled either way.
- It is also the more correct a11y choice — screen readers skip `display:none`, which matches what
  `aria-expanded="false"` on the toggle button already claims. `invisible` would leave the links
  exposed to AT while the menu reads as closed.

The mobile hamburger nav is still `@if`-gated and that's fine: the desktop panels already put every link
in the DOM once, and a second copy would just be duplicate anchors.

**SHIPPED 2026-07-31** in ui `23029b9`, alongside [atlas-feature](atlas-feature.md) (same ship: the missing `/atlas` link
is what surfaced this). Re-confirmed in the built artifact — the prerendered homepage carries 87 `href="/`
links with the panels present, and `/atlas/maps` 212.

## ⚠️ I OVERSTATED THIS AT FIRST — discovery was never broken

My first framing was "no nav entry is discoverable to a crawler". Wrong: `sitemap.xml` lists all 6190
URLs and `robots.txt` points at it, so every page was findable. What was actually missing was **internal
linking** — hierarchy signals, anchor-text context, and resilience for anything that reads HTML without
following a sitemap. Worth stating precisely, because the two problems have different fixes.
**Check for a sitemap before calling a link problem a discovery problem.**

## ✅ Both follow-ups are now CLOSED

- Footer section links — SHIPPED 2026-07-31 (ui `a8eb0c0`); the footer renders the whole `NAV_MENUS` model.
- **The CSR-shell hole — CLOSED 2026-08-04 (ui `19e2e5c`), 6180 → 6214 prerendered routes.**
  `index.csr.html` was **13 KB with 0 `<h1>`, 0 `<a>` and one generic `<title>`**, and `_redirects` pointed
  **nine** URLs at that one file — so a non-rendering crawler got no title, no canonical and **no link
  onward** to the ~1000 prerendered detail pages. Two causes, two fixes:
  - The five LIST pages (`/skills`, `/spirit`, `/supports`, `/uniques/:section`) were `RenderMode.Client` on
    a **size** argument, not a capability one — their data is the same build-time slice on disk that
    `ServerDataInterceptor` already feeds every prerendered page, and `/items/body-armour` had been
    prerendering a BIGGER one (720 KB) all along. Deleting the Client entries was most of it. Raw HTML
    633–873 KB, **brotli 50–88 KB** (measure brotli, not raw).
  - `/market`, `/market/:category`, `/filter` fetch the worker at RUNTIME, so they prerender their **frame**
    only, guarding the fetch with `isPlatformBrowser`. Ungated, the failed request bakes "Failed to load
    market values" into the static HTML. `CANONICAL_CATEGORY_LINKS` (count `null`) gives the rail 24
    crawlable links before any snapshot exists.
  - ⚠️ **THE TRAP: an API call during prerender HANGS, it does not fail.** `/market` died with
    `AbortError … TimeoutError` after ~4400 other routes rendered, and the pool-kill cascade buried the real
    error under thousands of "Terminating worker thread" lines — **read the FIRST `[ERROR]` in the log, not
    the tail.** A relative `/api` request resolves against the prerenderer's own internal server, which
    answers app routes and nothing else, so it never settles. And the guard must go on **whatever component
    owns the fetch**: guarding the three pages wasn't enough because `FlipsBoard` (hosted by `/market`) makes
    its own `ExchangeService` call. House patterns for this are `afterNextRender` (`patch-widget`,
    `news-feed`) and `isPlatformBrowser` (`search.service`) — the latter pairs with `takeUntilDestroyed()`,
    which needs an injection context.
  - Also fixed: **`/valuation` was still in `CSR_ROUTES` and `_redirects` long after the route was renamed
    to `/market`**, so the sitemap advertised a URL resolving to a client-side 404. Keep those two lists in
    step with `app.routes.server.ts`.
    Update 2026-12-11: now ONE list. `gen-sitemap.mjs` has no `CSR_ROUTES`; it derives the client routes from
    the `/index.csr 200` lines in `_redirects` (`csrRoutesFromRedirects`, ui `e62c218`), so only `_redirects`
    must track `app.routes.server.ts`.
  - Only the three WebGL trees stay `RenderMode.Client` — a canvas has nothing to index (user's call).

Related: [pending-work](pending-work.md), [nav-restructure](nav-restructure.md), [verify-my-own-wiring-first](verify-my-own-wiring-first.md), [exiledata-ui-dev-server](exiledata-ui-dev-server.md).

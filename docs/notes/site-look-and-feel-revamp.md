---
description: "The 2026-07-11 look-and-feel pass. ⚠️ Its COLOUR rules are superseded — headings are stone now, not amber ([link-treatment-convention](link-treatment-convention.md), [theme-ground-and-chrome](theme-ground-and-chrome.md)). Homepage redesign is DONE and must not be re-proposed. Durable: the Inter subset, the footer, hand-inlined Lucide icons, and the two live feed routes."
type: project
updated: 2026-09-05
---

# Site look-and-feel revamp

A design/usability review of exiledata.com, shipped 2026-07-11/12. Mostly historical now — kept for the
decisions that still bind.

⚠️ **DO NOT trust this file's colour rules.** It recorded "every page-title h1 is `text-2xl font-semibold
text-amber-200`". That was replaced by the 2026-08-08 retone: **amber means INTERACTIVE and only that;
headings are stone.** See [link-treatment-convention](link-treatment-convention.md) and [theme-ground-and-chrome](theme-ground-and-chrome.md).

⛔ **The homepage redesign is DONE and is on the do-not-re-propose list.** The cards + centered layout +
live Patches/News feeds are the final homepage (user's call, restated 2026-08). See
[home-since-major-rollup](home-since-major-rollup.md).

Still true:

- **Inter** is the UI/chrome font — self-hosted variable woff2, **subset to Latin → 104 KB** by
  `scripts/subset-inter.mjs`; re-run it on an Inter bump with the full release woff2. Fontin is kept for
  in-game item tooltips (`.tt-body` / `font-mod`).
- **Icons are hand-inlined from Lucide (ISC)** into `ui/icon.ts` at 24×24/stroke-2, deliberately NOT a
  library. Revisit `lucide-angular` only if a design turns icon-heavy.
- **The site footer** carries game-data provenance (patch + extract date from the catalog index) and the GGG
  fan-content disclaimer. Market attribution lives on the valuation pages instead.
- **The two live feed routes are worker-side scrapes**, 15-min edge cache, with a graceful cold-failure
  fallback: **`/api/patch`** parses the PoE2 patch-notes subforum (`view-forum/2212` — HTML, there is no RSS)
  and **`/api/news`** the official YouTube Atom feed, PoE2-filtered. The homepage consumes them as
  browser-only islands via `afterNextRender`, because the page is statically prerendered. ⚠️ These parse the
  forum LISTING only — the thread BODY parser is a separate thing with its own failure mode,
  see [patch-notes-feature](patch-notes-feature.md).
- **Edge-fetch risk checked (2026-07-12):** GGG's Cloudflare did NOT bot-challenge the Worker fetch with an
  identifying `userAgent()`. If that ever regresses to a 403, switch to a browser-like UA.

Related: [local-dev-and-deploy](local-dev-and-deploy.md), [ui-shared-primitives](ui-shared-primitives.md).

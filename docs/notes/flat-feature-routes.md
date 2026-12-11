---
description: "Route convention (settled 2026-07-30): every FEATURE is a flat top-level segment; a second level is only a parameter or a sub-view of that same feature. DONE 2026-07-31: all four endgame mechanics moved to /temple /expedition /sekhemas /chaos; the /endgame/* redirects were then deleted. redirectTo needs a leading slash, and now a 301 line in _redirects."
type: project
updated: 2026-12-11
---

# Flat feature routes

The rule, read off `app.routes.ts` rather than assumed: **every feature is a flat top-level segment**, and
its second level is either a **parameter** (`/quests/:slug`, `/classes/:ascendancy`, `/market/:category`,
`/bestiary/monster/:slug`) or a **sub-view of that same feature** (`/passives/keystones`,
`/granted-skills/items`, `/items/skill-gems`).

`/endgame/*` used to be the ONLY place where the second level was a different FEATURE. Expedition,
Sekhemas, Chaos and the Temple are four separate mechanics, not sub-views of one endgame page — and there
never was an `/endgame` page, it only redirected. So `/endgame` was a **nav category masquerading as a
route parent**, and everywhere else categories live in the nav (the "Endgame" group in `browse-shell` +
each mechanic's own rail) while the URL stays flat. This is the direction [nav-restructure](nav-restructure.md) already took.

**Decision 2026-07-30 (user asked, I recommended):** Atziri's Temple ships at **`/temple`**. Depth was the
clincher — sub-pages made `/endgame/temple/rooms/garrison` the deepest URL on the site, whereas
`/temple/rooms/garrison` is the same three-segment shape as `/bestiary/monster/:slug`.

**DONE 2026-07-31:** the three siblings followed — `/expedition`, `/sekhemas`, `/chaos`, each with its own
rail and sub-pages. `/endgame/*` now holds five redirects (`endgame`, `endgame/expedition`,
`endgame/sekhemas`, `endgame/chaos`, `endgame/temple`), all prerendered as meta-refresh pages, all with a
LEADING SLASH. Those four sibling paths were **LIVE**, so the redirects are load-bearing, not tidiness.
`endgame-sidebar.ts` is DELETED — every mechanic has its own rail, so nothing rendered it any more.
Update 2026-12-11: those five `/endgame/*` redirects were deleted later the same day (ui `23029b9`, user's call:
no traffic to preserve); `app.routes.ts` has no `/endgame` route at all. The `redirectTo` routes left are the
section landings (`/items`, `/uniques`, `/campaign`, `/modifiers`), and since ui `bc8097e` (2026-12-10) their
meta-refresh stubs are deleted at postbuild (`scripts/drop-redirect-stubs.mjs`) in favour of real 301s in
`public/_redirects`, so a new `redirectTo` route needs a `_redirects` line or the build fails. Of the sub-view
examples above, `/granted-skills/items` and `/items/skill-gems` no longer exist; `/passives/keystones` does.

## ⚠️ Two routing traps found doing this

- **`provideRouter` does NOT enable `withComponentInputBinding()`.** A route-param signal `input()`
  therefore stays at its DEFAULT, silently — it prerendered 32 detail pages as empty shells with no
  TransferState and no error. Use the `ActivatedRoute.paramMap` + `map` + `takeUntilDestroyed()`
  subscription that quest/monster/area detail pages already use. (Now one helper: `onRouteParam` /
  `routeParam` in `util/route-param.ts`.)
- **A slashless `redirectTo` is resolved RELATIVE to the matched route's parent.** So
  `{ path: 'endgame/temple', redirectTo: 'temple' }` resolves to `/endgame/temple` — a redirect to itself,
  prerendered as an infinite meta-refresh loop. **Use a leading slash** (`'/temple'`) on every one of
  them. (A redirect that spells the full path out gets away without one, which is how the original
  `{ path: 'endgame', redirectTo: 'endgame/expedition' }` hid the trap for so long.)
- Editing the root routes array requires a **FULL `ng serve` restart** (see CLAUDE.md) — HMR won't
  register a new route. (Retired 2026-09-05: `app.routes.ts` is picked up live, `app.routes.server.ts` is
  the one that needs the restart; see the table in DEVELOPMENT.md.)

Related: [nav-restructure](nav-restructure.md), [atziris-temple-feature](atziris-temple-feature.md), [endgame-page-consistency](endgame-page-consistency.md).

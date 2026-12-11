---
description: "⚠️ The 8-pill nav this described is SUPERSEDED — the header is now SIX grouped dropdowns (Items · Skills · Character · Content · Reference · Tools) in ui/site-nav.ts. What survives: the flat-URL convention, the data-driven section mechanisms, and the /valuation→/market + /mods→/modifiers renames."
type: project
updated: 2026-12-11
---

# Nav restructure

Nav restructure shipped 2026-07-14 (`beb3a08`). ⚠️ **Its headline is now HISTORY:** the flat 8-pill row
(`Items · Modifiers · Skills · Passives · Bestiary · Guide · Market · Filter`) grew crowded and was replaced
by **six grouped dropdowns** — Items, Skills, Character, Mechanics, Reference, Tools — defined in
`ui/site-nav.ts`, with the footer rendering the same groups as plain columns. **Read `site-nav.ts` for the
current nav; do not trust any pill list written down here or elsewhere.** (Update 2026-12-11: the
"Mechanics" group is now **Content**, renamed 2026-12-09 in ui `d3448cb` so "Mechanics" could name the keyword
index under Reference.)

What still holds from the original restructure:

- **Sections** (`SectionId = 'items' | 'skills' | 'modifiers'`) are built in `scripts/copy-catalog.mjs` and
  drive the data-driven parts of the nav. A section with no index page opens on its **first sidebar entry**
  (`browse-shell.sectionTargets` reads `section.itemsNav[0].classes[0].link`; now `SiteNav.sectionTargets`
  in `ui/site-nav.ts`).
- **`catalog.service.classIndex` deliberately SKIPS the `modifiers` section** — its slugs mirror item classes
  and would shadow them.
- **Modifiers' sidebar is one row per class**; the armour-by-defence / jewel-by-type / tablet-by-mechanic
  breakdowns are in-page switcher chips, not sidebar entries.
- **Route renames, no back-compat redirects** (user's call, site had no users): `/valuation`→`/market`,
  `/mods`→`/modifiers`. The `/data/*` tiers, the worker's `/api/valuation/*` API and the `LensId 'mods'`
  identifiers were deliberately NOT renamed — the URL changed, the internals didn't.

The flat-URL convention this established has its own memory and is the authority on it:
[flat-feature-routes](flat-feature-routes.md). For what the nav must do for crawlers, see [nav-seo-crawlability](nav-seo-crawlability.md).

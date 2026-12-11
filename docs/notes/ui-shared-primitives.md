---
description: "The exiledata-ui shared layer after the 2026-08-05 consistency pass — ui/ components (PageHeader, FilterBar, StateNote, sort-state) and the renamed @utility set (panel absorbed mech-card; card-grid, icon-plate, chip, field, page-title, page-col). Reach for these before writing a new page."
type: project
updated: 2026-12-11
---

# UI shared primitives

Shipped 2026-08-05 (ui `5fc5cd5`…`9aae829`, 9 commits, pushed to main). A three-way audit found the
framework idiom already excellent (Angular 22 zoneless, 98/100 OnPush, zero legacy decorators, all 298
`@for` with `track`, a11y lint-enforced) — **nothing to modernise**. What had drifted was everything the
shared layer didn't yet cover, because adoption of `ui/section-shell.ts` + the `@utility` layer stopped
at the `features/endgame/` border: 29 pages in, ~30 out, each re-picking its own values.

## What now exists — check here BEFORE writing page chrome

**`src/app/ui/`**
- `page-header.ts` — `heading` / `count` / `blurb` / `backLabel` / `backLink` + `[heading-aside]` slot.
  `SectionShell` composes it, so there is ONE definition. Killed 26 hand-written h1 class strings.
- `filter-bar.ts` — `[(search)]` (a `model`; shipped as `query`, renamed same day, see Lessons), `placeholder`, `ariaLabel`, `shown`, `total`, `noun`,
  `canClear`, `(clear)`. Replaced **7** copies (the audit found 6; atlas-maps was the 7th).
- `state-note.ts` — `kind` = `loading | empty | error`, optional `message`. Replaced 10/5/11 inline
  copies. `error` keeps a bordered box + `role="alert"`; the other two are quiet centred text.
- `sort-state.ts` — `createSortState<K>(defaultKey, ascKeys)` + `th[appSort]` directive. All six tables
  use it.
- Also moved here: `browse-shell.{ts,html}` (was in `features/items/`, imported by 27 pages across 12
  features while `ui/section-shell` imported *upward* into it). `view-state.service` → `services/`.
- Update 2026-12-11, also in `ui/` now: `section-shell` / `section-rail` / `section-nav` (the mechanic,
  Skills and Passives rail models in one file), `site-nav.ts` (`NAV_MENUS`, header + footer), `mechanic-overview.ts`, `hover-overlay.ts`,
  `toggle-group.ts`, and `disclosure.ts` (`createDisclosure()`: a filter group open on `lg`, collapsed below,
  CSS-driven so the prerender is right at both widths; ui `47c502a`).

**`src/styles.css` @utility — RENAMED, old names are gone**
- `mech-card` → **`panel`** (one card treatment; `panel`/`mech-card`/a hand-written longhand were three
  ways to draw the same thing, split by FOLDER not meaning). Tone via `[style.--panel-border]`.
- `mech-grid` → **`card-grid`**, `mech-grid-tight` → **`card-grid-tight`**, `mech-icon-plate` →
  **`icon-plate`**. Nothing about these was endgame-specific and the names were already lying.
- **`chip`** now owns its LAYOUT as well as being toned by `chip-active`/`chip-idle`.
- New: **`field`** (input surface; width stays on the element), **`page-title`**, **`page-col`**.
- Added 2026-08-08: **`nav-item`** + `nav-item-active` / `nav-item-open` (the rail/pill/dropdown
  treatment, previously hand-copied into ELEVEN files), plus the ground/chrome/danger/focus/radius
  tokens. ⚠️ Unlike `chip`, `nav-item` deliberately leaves PADDING on the element, because it
  genuinely varies (`py-1` header pill vs `py-2.5 md:py-1.5` rail) rather than being copy-paste.
  See [theme-ground-and-chrome](theme-ground-and-chrome.md).

⚠️ **Follow-up 2026-08-05 (ui `cbef355`): this layer shipped only PARTLY adopted, and the comments
claimed otherwise.** `field` had ONE consumer (filter-bar) with 15 hand-written copies still live;
`StateNote` still had 6 inline rose error lines. Both utilities' comments narrated the cleanup in the
past tense. **A past-tense comment about a half-finished sweep is worse than no comment — it stops
anyone from checking.** Now genuinely swept, with holdouts commented at the site. When adding a
primitive: sweep the callers in the SAME change, or write the comment in the present tense with the
count that's actually true. See [pending-work](pending-work.md) for the rest of that review.

## Lessons worth keeping

- ⚠️ **`mech-grid` fixed hand-picked card widths inside endgame; the same failure had reproduced
  OUTSIDE it** — nine more widths, 13rem→32rem. Six moved to `card-grid`; a 13rem dense link list and a
  32rem wide-card mode were deliberately left, because widening them is a regression, not a
  consolidation. Expect this to recur; reach for `card-grid` instead of picking a number.
- ⚠️ **A shared primitive's INPUT NAMES become the codebase convention.** `FilterBar` shipped with its
  model called `query`; every page that adopted the bar renamed its search signal to `query` to match,
  every page that didn't kept `search`, and the result was an 8-vs-11 split drawn by nothing but that
  one choice. Renamed to `search` 2026-08-05. Choose a primitive's public names as if they were the
  convention — they are.
- **Excluding layout from a utility on principle backfires.** `chip-active`/`chip-idle` deliberately set
  only colour, so the layout half was declared verbatim in **nine** TS files. A rule nobody can follow
  without copy-pasting is not a rule.
- **A copied implementation degrades silently, and only the visible half gets noticed.** Six tables had
  their own sort code; `flips-board` had simply lost `aria-sort` — it sorted but announced nothing.
  Nobody spots that by looking at the page. Same class: `thBase` in skills/supports baked
  `cursor-pointer` onto non-sortable headers.
- **`th` must stay a `th`** — the sortable header is a DIRECTIVE, not a component, because a component
  host inside `<tr>` is not valid table content and the browser hoists it out, breaking the layout.
- **`no-input-rename` is an error here**, so a directive's inputs are NAMED for the selector
  (`appSort`, `appSortState`) rather than aliased.
- ⚠️ **A backtick inside an HTML comment ends the template literal it lives in.** `section-shell.ts`
  documents this and I hit it anyway writing `page-header.ts`. Symptom: the class body appears to fall
  outside the class ("Unsupported call to the input function").
- Prettier reflows an inline `@if` onto its own lines; verify spacing in the PRERENDERED HTML rather
  than reasoning about Angular's whitespace removal. (The title count survives: `Bows (27)`.)

Related: [endgame-page-consistency](endgame-page-consistency.md) (originated mech-card/mech-grid — names now stale there),
[site-look-and-feel-revamp](site-look-and-feel-revamp.md), [ui-container-grid-preference](ui-container-grid-preference.md), [angular-template-whitespace-traps](angular-template-whitespace-traps.md),
[link-treatment-convention](link-treatment-convention.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md).

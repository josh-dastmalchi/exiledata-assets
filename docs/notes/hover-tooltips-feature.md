---
description: "Site-wide hover tooltips for items + gems — SHIPPED + PUSHED 2026-08-01 (5c5f5c8..d336746). Per-entity tips/<view>/<slug>.json tier (2482 files, median 398 B) because the browse slice is 398 KB. ONE delegated listener on browse-shell's <main> covers all 32 pages. Href shape (2 segments = browse, 3 = entity) excludes nav with no denylist. Open delay 400ms, card 28rem. ui/hover-overlay.ts is the shared overlay."
type: project
updated: 2026-08-01
---

# Hover tooltips

Built 2026-08-01 in one pass, plan-mode → implementation, ui `d76cb46`. Hover a linked item or gem
anywhere and its in-game tooltip appears.

## The measurement that decided the architecture

The user asked "why is body armour so costly?" before agreeing the scope — worth having asked.
`data/items/body-armour.json` = **398 KB**: 439 entries (largest class), whose **70 uniques cost 133 KB,
of which `tiers[].mods` alone is 99 KB (74%)** — each unique ships its rendered mod list *per tier*,
with `fixedSegments` markup. Plus 33 KB of `runeForms` (rune-crafted variants; own detail pages, never
in a tooltip).

**Nothing was bloated — the file does a different job.** It's a whole-class BROWSE payload feeding a grid
where every card is already a tooltip, plus sort/filter facets. **398 KB to render a 440 B tooltip is the
mismatch.** Hash-sharding into 128 buckets still cost 30 KB/hover; per-entity costs 398 B. So:
`data/tips/<view>/<slug>.json`, 2482 files, median **398 B** / p95 1.9 KB / max 5.4 KB.

- **Path mirrors the route, not flat**: `detailSlug` is only unique WITHIN a slice, so `tips/<slug>.json`
  would collide across classes.
- **Gems excluded** — they already have `gems/<slug>.json`. It carries 8.8 KB of `skillStats` the tip
  doesn't render, but brotli makes that cheap and it saves ~770 files.
- **`TIP_KEEP` is an ALLOW-list on purpose**: a new `BaseItem` field must be opted in to reach a tooltip,
  so the tier can't silently re-inflate to slice size. Mirror any addition in `item-tooltip.html`.

## The trick worth reusing: ONE delegated listener

`EntityTip` sits in **browse-shell's `<main>`, which all 32 page templates render**, and resolves
`closest('a[href]')` on mouseover/focusin. That reaches every list, prose link, reward chip and the
search dropdown — plus anything added later — with **no per-template wiring** and nothing in the
prerendered HTML. Before writing 20 template edits, check whether one shared shell already wraps
everything.

**⭐ `/items/<view>` (2 segments) = a browse page; `/items/<view>/<slug>` (3) = an entity.** Every
sidebar row, rail link and nav entry is the 2-segment form, so they're excluded **by arithmetic, not by
a denylist that would rot**. `data-no-tip` handles the 9 card grids (currency views, tablets, waystones,
+ CSR /uniques) where the tooltip is already on screen.

## Traps hit

- **⚠️ The 120 ms open delay makes naive tests pass vacuously.** My first delegation tests asserted right
  after dispatching `mouseover`; the positives failed and *the negatives passed for the wrong reason*.
  Fake timers + `advanceTimersByTimeAsync`. One test now asserts the tooltip really reaches the
  `.cdk-overlay-container` and leaves again — "it requested the data" is not "a tooltip appeared".
- **`catalog.gemDetail` / `itemSlice` are route-scoped single signals.** A hover resolving through them
  would overwrite the page's own data with whatever the pointer last crossed. Added cache-sharing
  lookups that never touch the signals. Same reason `GemTip` exists instead of reusing `GemDetail`
  (which also carries the 40-row table, video and history).
- **`noUncheckedIndexedAccess` is on** — `split()[0]` and array destructuring are `string | undefined`.
- **`gems/*.json` is stripped by `GEM_DETAIL_DEAD`** (`class`, `kind`, `category`, `dropLevel`, `tags`),
  so `GemTip` must read from `gem.*` only. And `gem.requirement` is `{levelMin, levelMax, attributes:
  [{attr, min, max}]}` — min/max PAIRS, not single values; a bare Level 1 is dropped (every support gem
  is level 1).
- **A card-sized tip must position BESIDE the link first** — above/below covers the rows you were
  comparing, which is most of why you hovered. `TIP_BESIDE` vs `TIP_ABOVE_BELOW` in hover-overlay.ts.

**One thing this got for free later**: the 30 runeforged Expedition gems gained `gems/<slug>.json` files
when Expedition became a skill source, so they hover-tip too — see [expedition-runeforging-data](expedition-runeforging-data.md).

## Tuning, settled live with the user

**Open delay 400 ms** (shared default stays 120 ms for the small inline keyword previews). 120 was too
eager — the card appeared mid-sweep down a table; 620 overshot — hovering has to feel faster than
clicking. **Card width 28 rem** (`w-md`), under `ItemFrame`'s own `max-w-xl` 36 rem ceiling so the
ornamental 3-slice header keeps scaling instead of clipping.

⚠️ **An inner cap silently cancels an outer width.** Widening the card did nothing for gems until
`max-w-xs` came off `GemTip`'s description. Enumerate every width constraint in the tree
(`item-frame` / `item-tooltip` / `gem-tip` / `entity-tip`), not just the one you're editing.

`ui/hover-overlay.ts` now owns the CDK positioning + timing that was inside `KeywordLine` (which was
refactored onto it). Keep it single: the fiddly bits (`withFlexibleDimensions(false)` so `center` aligns,
`withPush` at viewport edges) are what a second implementation gets wrong.

`verify-build.mjs` fails on a missing tips tier (a hover feature that breaks by showing NOTHING would
ship silently) and on **Cloudflare's 20,000 static-asset cap** — this took the deploy from 9197 to
**11674** files, so that ceiling is now enforced rather than monitored.

Related: [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [ingame-item-frame](ingame-item-frame.md), [keyword-popups-glossary](keyword-popups-glossary.md),
[gem-tooltip-stat-coverage](gem-tooltip-stat-coverage.md), [link-treatment-convention](link-treatment-convention.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md).

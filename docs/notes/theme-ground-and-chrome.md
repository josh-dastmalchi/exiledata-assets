---
description: "The colour/theme refresh SHIPPED as ui 216edd1, pushed + verified live 2026-08-09: the neutral/stone/amber ramps are now OVERRIDES of Tailwind's built-ins (cold blue-black hue 265), chrome sits darker than content, plus new --color-chrome/-danger/-focus/-panel-line and --radius-panel tokens, a nav-item utility, and real favicon/og:image."
type: project
updated: 2026-12-11
---

# Theme ground & chrome

The user's framing: *"let's review our colors and theme… many of these poe2 sites have the same kind
of look."* The diagnosis that mattered: the chrome was **stock Tailwind dark-admin** (`neutral-950`
page / `neutral-900/40` surfaces / `neutral-800` borders / `amber-200` accent), while the in-game
surfaces (item frame, gem tooltip, Fontin, rarity colours) were genuinely distinctive. The seam
between the two was the opportunity, not the palette on its own.

## ⭐ The technique worth reusing: override Tailwind's OWN ramps

`@theme { --color-neutral-950: oklch(…) }` **redefines the built-in token**. That reskinned all
**1045** `neutral-*` usages from ~15 lines with zero template churn, and the revert is one block.
Do not invent parallel token names for a retone; override in place.

Two rules that made it safe:
- **Keep Tailwind's LIGHTNESS to three decimals; move only hue and chroma.** Every contrast
  relationship already tuned then still holds, so it stays a colour change, not a legibility one.
- **Taper chroma** (peak in the 700-900 band, fall off at both ends) or `neutral-100` text goes
  visibly tinted and `neutral-950` goes muddy instead of near-black.

## What was chosen (from a live preview, not hex tables)

The user rejected hex swatches outright: *"a text description isn't very useful to me."* What worked
was **a temp page mocking the REAL shell** with a palette switcher. They picked, in one message:
**cold obsidian (hue 265, chroma 0.018) / quiet text lifted / flat texture / chrome identity on /
Fontin wordmark.** I had recommended warm ash and warned cold obsidian would fight the warm ornament
art. **I was wrong** — on the live `/uniques` page the warm item-frame headers against the cold
ground read as deliberate contrast and actually *fixed* the seam, because chrome and in-game surfaces
now separate by temperature. Seeing it beat reasoning about it.

Key values: page `#070a12`, surface `oklch(.205 .0207 265)`, border `oklch(.269 .0216 265)`, quiet
text `oklch(.588 .0153 265)` (lightness lifted from .556; **376 usages**, the highest-leverage value
in the system), link gold **`#e0b95c`**.

⚠️ **The link gold was not invented** — `0xd9b86a` is tree-view.ts's keystone colour, `#c8a24a` the
gem-tooltip icon frame, `#9a824a` the ascendancy graph edges. Adopting art already on the page is why
it looks intentional. Stone stays WARM (hue 70) while the ground went cold, so headings now separate
from body text by temperature as well as size/case.

## New tokens and utilities (all in `src/styles.css`)

- `--color-chrome` — header/rail/footer surface, **darker than the page ground**. Previously those
  three plus every `panel` were all `bg-neutral-900/40`: three structural roles, one surface, which
  was most of why the shell read as a template.
- `--color-panel-line` — `panel`'s default border. Deliberately NOT a default for `--panel-border`,
  which stays a pure per-card toning escape hatch.
- `--color-danger` — ONE failure colour. `state-note`'s red box and a hand-written
  `text-sm text-rose-400` line in **36** templates were two palettes for one semantic.
- `--color-focus` + a global `:focus-visible` rule — there was **no focus treatment at all** outside
  `field` and `link`. `field` must restate it AFTER its own `:focus { outline: none }` or it loses.
- `--radius-panel` + a stated rule (content surfaces / controls `rounded-md` / overlays `rounded-lg`).
- **`nav-item` + `nav-item-active` / `nav-item-open`** — the rail/pill/dropdown treatment, which was
  a hand-copied class string in **eleven** places (I had estimated five). Active sets `--nav-bg` /
  `--nav-fg` rather than restating colours, so the two classes never race on specificity — the same
  trick `--panel-border` uses. It also fixed a real bug: `hover:text-neutral-100` outranks
  `text-amber-100`, so hovering the ACTIVE nav item used to knock it off gold.

## Brand

Wordmark is now **Fontin SmallCaps** (the game's face, already self-hosted for mod lines, so free).
`favicon.svg` + `apple-touch-icon.png` + a 1200x630 `og-image.png` replace `<link rel="icon"
href="data:,">` and a "no preview art" comment. Mark is a passive-tree keystone node.
Regenerate with `node scripts/brand-assets.mjs`.

⚠️ **sharp cannot render a webfont in an SVG.** It rasterises through librsvg, which resolves fonts
via fontconfig and **silently ignores an `@font-face` data URI** — the first og:image shipped in a
fallback monospace face and looked nothing like the site. The card is rendered in headless Chromium
instead (playwright-core, already a devDependency); the icon stays on sharp because it is pure
geometry.

## Traps hit

- ⚠️ **A backtick inside an HTML comment ends the inline `template:` literal.** Third recorded time
  (see [ui-shared-primitives](ui-shared-primitives.md), [link-treatment-convention](link-treatment-convention.md)). I did it writing a comment that said
  "carries \`bg-chrome\`". Only the IDE diagnostic catches it. **No backticks in inline templates,
  including comments** — and note the same applies to putting an HTML comment *inside an opening tag*,
  which I also did in `item-frame.ts`.
- ⚠️ **`npm run build` has a gate that rejects any prerendered page referencing `localhost`**
  (`scripts/verify-build.mjs`). It caught the temp preview page in `public/` — see [no-artifacts](no-artifacts.md).

## Shipped

**ui `216edd1`**, pushed 2026-08-09 alongside `142488e` (the Delirium feature, which had been sitting
uncommitted in the same tree — the user chose to ship both after being shown the split). Staged by file
so the two stayed separable; the seven `*-overview-page` files that held BOTH changes went into the
Delirium commit, because their `MechanicOverview` import could not be split out. Noted in that commit
message so the stray retheme line does not read as an accident later.

**Verified live**, not just built: `theme-color=#070a12`, og:image present, the Fontin wordmark in the
served HTML, plus `/og-image.png` `/favicon.svg` `/apple-touch-icon.png` all 200, `/api/patch` healthy
and a 404 control (root-404s-while-/api-works is this stack's actual worst failure mode).

## Still open

- **36 pages print a bare `text-sm text-danger` line where `<app-state-note>` belongs.** Right
  colour now, wrong box. Converting means editing each component's `imports` array, not just its
  template, so it was left out of the colour pass rather than half-done.
  ✅ DONE 2026-08-12 (ui `efca529`, 37 pages swept onto `StateNote`; the browse-shell search dropdown is the
  one commented holdout).
- `--color-rare` / `--color-magic` remain **dead tokens** with no template consumer.
  ✅ No longer dead: `item-frame.ts` uses both for the magic/rare header names on /reveals items (ui `1768096`).
- The PIXI tree palettes (`tree-view.ts` hex ints) do **not** follow the CSS retone. Checked and they
  still read fine on their own black canvas, but they are a separate palette to remember.

Related: [link-treatment-convention](link-treatment-convention.md), [ui-shared-primitives](ui-shared-primitives.md), [no-artifacts](no-artifacts.md),
[exiledata-ui-dev-server](exiledata-ui-dev-server.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md), [hold-pushes-until-asked](hold-pushes-until-asked.md).

---
description: "What COLOUR means in exiledata-ui (ui 1475fde + b9b804a, 2026-07-31). Amber = interactive, and only that: one `link` utility (amber-200, underline on hover + :focus-visible, never persistent). Headings are stone — they were amber-200/80, too close to a link. Dimmed amber = emphasis. Dotted underline RESERVED for in-game keywords. Nav chrome, whole-card links and semantic colours exempt."
type: project
updated: 2026-12-11
---

# What colour means

**The user's report (2026-07-31): "in the new footer, and really throughout the site, links aren't
clear."** They were right, and the measurement is the useful part: **116 anchors styled ~28 different
ways**, and the single most common idiom was `text-neutral-300 hover:text-amber-200` — body-text
coloured until hovered. On a reference site where most of the interface *is* links, almost nothing
looked clickable.

## ⭐ What colour MEANS on this site (the whole point — ui `b9b804a`)

**Amber = interactive. Nothing else.** The first pass made links amber-200 while `section-head` was
already `amber-200/80` — a hair apart — so the user immediately came back with *"our section header and
link color seem too close."* They were right, and the fix wasn't a new shade, it was giving the accent
one job:

| role | colour | why |
| --- | --- | --- |
| links, link-shaped buttons | **amber-200** | the affordance |
| page titles, `section-head`, disclosure headers | **stone-200 / stone-400** | hierarchy comes from size + weight + CAPS + tracking, not hue. Stone, not grey, keeps the warm palette |
| badges, counts, tier markers | **dimmed amber** (`amber-200/50`, `amber-300/80`) | dim enough not to read as a link, warm enough to register |
| a title INSIDE an `<a>` | **full amber** | it IS the link's label |
| /notes collapsible section headings (`<summary>`) | **amber-200, hover amber-100** | user's pick 2026-12-10 from screenshots (over amber-100 and dimmed amber-300): they're clickable, so gold. Don't revert to stone |

Separation is real in both axes, which is what to check: lightness AND chroma, not just one. Two
shades of one hue (the option the user declined) would have leaned on lightness alone.

⚠️ **The VALUES moved on 2026-08-08; the RULE did not.** Amber still means interactive and only that,
but `amber-200` is now `#e0b95c` (the in-game gold), not Tailwind's `#fde68a`, and the ground is a
cold blue-black rather than achromatic. Stone stayed warm on purpose, so headings now separate from
body text by temperature too. Don't quote the old hexes. See [theme-ground-and-chrome](theme-ground-and-chrome.md).

**⚠️ The conversion tracked anchor DEPTH, not tag names.** That's what kept the 143 `<h4>` card titles
on `/augments` amber while every standalone heading went stone — a tag-name sweep would have greyed the
labels of 143 links. When a rule is "is this thing interactive", the test has to be structural.

Also: **don't flatten the dimmed-amber emphasis** while you're in there. It wasn't causing the collision
and it carries meaning.

## The rule — `@utility link` in `exiledata-ui/src/styles.css`

**Amber-200 at rest IS the affordance; underline confirms on `:hover` AND `:focus-visible`.**
No persistent underline — the item/mod/monster tables are almost entirely links, so underlining every
cell stripes whole columns. (User picked this over "underline in prose, colour-only in tables" and
"underline everything" when shown ASCII previews of all three.)

Use `link` for every navigational text link, **and for inline text-action buttons** ("Clear filters"),
which share the role.

## The four deliberate exemptions — don't "fix" these

1. **Nav chrome** — sidebars, rails, header pills, segmented controls. They signal interactivity by
   shape + active background. **`hover:text-neutral-100` was their idiom**, which is what made them
   mechanically detectable; the codemod skipped on exactly that signal. ⚠️ As of 2026-08-08 that
   idiom is a utility, **`nav-item` / `nav-item-active`** — the class string had been hand-copied
   into eleven files and had already drifted. Grep for `nav-item`, not the old string.
2. **Whole-card links** — the border/background hover is the affordance. Caught *by construction*: only
   add `link` to an anchor you actually removed a colour class from, and cards (which carry layout
   classes only) fall out automatically. Neater than listing them.
3. **⚠️ Dotted underline is RESERVED** for in-game keywords / entity references — `keyword-line.ts`,
   `patch-prose.ts`, `stat-text.ts`, plus `/changes`'s added/removed diff colours. **Solid vs dotted is
   what distinguishes "this navigates" from "this word has a definition."** Never blur it.
4. **Semantic colour** — rose boss names sit beside *identically coloured non-link spans* (so amber
   would break the parallel), and lineage supports are fuchsia.

## How the sweep was done (reuse this shape)

A codemod over `<a>` tags: strip a known set of colour/underline classes, and add `link` **only if
something was actually stripped**. Two safety properties worth copying:
- **The strip set excludes rose/emerald/fuchsia entirely**, so a denylist slip *cannot* silently
  flatten a meaning-bearing colour into amber. Make the dangerous case unreachable, don't just
  remember to avoid it.
- **Dry run first, printing every `- old / + new` pair.** Reviewing that diff is what caught the footer
  column *heading* being turned into a link (it must match the `<span>` in its own `@else` branch).

**Verify across ALL prerendered output, not a sample** — 6177 pages: 275,023 anchors carry the utility;
the only 21 left on the old idiom are one deliberate sidebar link. Also assert the **emitted CSS** holds
the base + `:hover` + `:focus-visible` rules — a Tailwind `@utility` that never gets emitted fails
silently. Four pages legitimately have no links: they're 250-byte redirect shells.

⚠️ **A backtick inside a component's inline `template:` terminates the template literal.** Cost me a
parse error writing a Tailwind class name in backticks inside an HTML comment. Prettier and eslint both
pass it; only the IDE diagnostic caught it. No backticks in inline templates, not even in comments.

Related: [ui-container-grid-preference](ui-container-grid-preference.md), [site-look-and-feel-revamp](site-look-and-feel-revamp.md), [nav-seo-crawlability](nav-seo-crawlability.md),
[pending-work](pending-work.md).

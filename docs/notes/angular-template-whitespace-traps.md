---
description: "Two recurring exiledata-ui template traps, both from relying on whitespace INSIDE an Angular template: (1) prettier reflows an inline @if and leaves a stray ' .' / ' ,'; (2) Angular STRIPS whitespace around a control-flow block, so adjacent labels render glued ('BossAnub'). Fix: build the string in TS, or space with CSS (flex gap)."
type: feedback
updated: 2026-08-03
---

# Angular template whitespace traps

Bit me **three times in one session** (2026-07-30, Atziri's Temple pages), twice after I'd already written
a comment about it. They look like two bugs but are one rule: **never let rendered spacing depend on
whitespace inside an Angular template.**

## Trap 1 — prettier reflows an inline `@if`, leaving a space before punctuation

```html
<!-- WRONG: renders "… area level 81 from level 90 ." -->
… capping at area level {{ cap.areaLevel }} @if (cap.from) { from level {{ cap.from }} }.
```
Prettier breaks the `@if` onto its own lines and the trailing `.` (or `,`) lands on a line of its own,
which HTML renders as a space before it. You cannot "just format it back" — prettier re-breaks it.

## Trap 2 — Angular STRIPS whitespace around a control-flow block

```html
<!-- WRONG: renders "BossAnub, the Pinata" — no space at all -->
<span class="text-neutral-500">Boss</span>
@for (b of r.bosses; track b.name) { <span>{{ b.name }}</span> }
```
The newline between `</span>` and `@for` is removed (`preserveWhitespaces` is false by default), so the
two labels glue together. This is the OPPOSITE failure to trap 1 and has the same root cause.

## The fixes, in order of preference

1. **Build the string in TS** as a `computed` or method — immune to both.
   `bossLabel()` returns `"Xolotl, Royal Commander + Xolotl, the Forgotten"`; `levelCapLabel()` returns
   the whole sentence including its full stop. (⚠️ Pick a separator that isn't already in the data —
   those boss names contain commas, hence ` + `.)
2. **Space with CSS**: wrap the run in `flex flex-wrap gap-x-1` and make each label its own element. A
   gap can't be collapsed or reflowed away. Good when the parts need different colours.
3. Only for a genuinely inline flow of links + text: `<!-- prettier-ignore -->` + hand-tight formatting,
   the way `KeywordLine` does it (its header explains why it must stay whitespace-tight).

`QuestDetailPage` already documented trap 1 ("prettier breaks an inline `@if` over lines and leaves
literal whitespace around the parenthesised text") — I hit it anyway. **Grep for that comment before
writing an inline `@if` next to punctuation.**

## Trap 3 — a BACKTICK in a comment inside an inline `template:` ends the template

Hit 2026-08-03 in `section-shell.ts`: I wrote "not a \`badge\` string input" in an HTML comment inside a
`template: \`…\`` literal, and TS reported the nonsense-looking **"@Component argument must be an object
literal"** — the template literal had terminated mid-markup. **That error message means "the decorator
stopped parsing", so look for a stray backtick, not for a bad `imports` array.** Only inline templates
are at risk; a separate `.html` file can contain backticks freely. See also the same trap in
`site-footer.ts` (recorded in [pending-work](pending-work.md)).

## How to actually verify it

Strip tags from the RENDERED `<app-root>` body and assert on the text, e.g. `/ ,|  \./`. Do NOT grep the
whole prerendered file — it contains the inlined TransferState JSON, which produced false positives for me
repeatedly. Several other probes in that session failed the same way: `hover:bg-neutral-800/60` matched a
`\bbg-neutral-800\b` test for the ACTIVE class, and `routerlinkactive="…"` is a literal attribute on every
link so it matched a search for the applied class. **Match exact class tokens (split on whitespace), and
scope to the rendered body.**

Related: [atziris-temple-feature](atziris-temple-feature.md), [endgame-page-consistency](endgame-page-consistency.md), [keyword-popups-glossary](keyword-popups-glossary.md),
[verify-my-own-wiring-first](verify-my-own-wiring-first.md).

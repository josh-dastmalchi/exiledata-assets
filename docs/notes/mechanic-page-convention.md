---
description: "⭐ THE RULE FOR EVERY MECHANIC PAGE (set 2026-08-08): the overview opens with the GAME's own prose from a curated keyword list, then entity sections; depth goes on the rail, not the overview. Shared by dat-export/overview.ts + ui/mechanic-overview.ts."
type: project
updated: 2026-08-08
---

# Mechanic page convention

Set 2026-08-08 after the user said the mechanic pages "don't seem to have a coherent
organization/layout". They were right, and the cause was not the chrome.

## What was actually wrong

All 30 endgame pages already shared `SectionShell`, the error→pending→content order, and the
`panel`/`card-grid`/`section-head` vocabulary. **The divergence was that "Overview" meant two different
things.** Three pages (atlas, expedition, temple) rendered nothing but resolver-emitted game prose;
four (breach, ritual, sekhemas, chaos) opened cold on an entity table with no prose at all; Delirium
did both plus everything else at 12 sections against a median of 3. `/expedition` and `/ritual` were
different genres of page wearing the same hat.

## The convention now

1. **Every mechanic overview opens with `<app-mechanic-overview>`** — the game's own how-it-works prose,
   rendered with the same keyword tooltips the in-game popup draws. Entity sections come after it.
2. **The overview explains the mechanic; the rail carries the depth.** If an overview is growing past
   ~6 sections, that is the signal to add a rail page (Delirium 12 → 9 + a new `/delirium/progression`).
3. **The prose comes from the RESOLVER, never from copy-catalog.** This was already a deliberate
   decision documented in copy-catalog.mjs (assembling Expedition's overview there "put the same
   knowledge in two repos"). I nearly re-broke it by injecting from one place for convenience.

## The two shared pieces

- **`exiledata-extraction/dat-export/overview.ts`** — `describe()`, `buildOverview(KeywordPopups, ids)`,
  `buildOverviewFromBuffs(BuffDefinitions, ids)`, `warnMissingOverview()`. Replaced two byte-identical
  copies of the builder (expedition, atlas) and three copies of `describe`. Output shape is the contract:
  `overview: [{ id, term, text, lines: [{ segments }] }]`.
- **`exiledata-ui/src/app/ui/mechanic-overview.ts`** (+ `overview.models.ts` for the type) — the
  renderer. Accepts `term` OR `heading`, because the temple's sections come from an authored
  ClientStrings explainer rather than keywords and can be headingless.

⚠️ **The shared TYPE lives in its own file, not beside the component.** Feature `*.models.ts` files
import it, and importing from the component module dragged `KeywordLine` and its whole service graph in;
TypeScript resolved the cycle as an `error` type and eslint reported it as an unsafe argument. A type
shared across features belongs in a type-only module.

## ⚠️ Curate the id list; never pattern-match it

Every mechanic that tried a regex got a false friend, and three of them are already proven:
- `/remnant/i` (Expedition) → `Remnant`, the ground remnants player SKILLS leave behind.
- `/tribute/i` (Ritual) → **`Attributes` and `Contributes`**. Both core-game glossary rows.
- `/affliction/i` (Delirium) → **`Afflictions`, which is the TRIAL OF THE SEKHEMAS' debuff system.**
  Delirium's internal codename is also Affliction, so the match steals another mechanic's keyword.

The list is also reading order: what the mechanic is, then what varies inside it.

## ⚠️ A LOWERCASE ID IS NOT IN KeywordPopups

`KeywordPopups` ids are PascalCase. The lowercase ones in the resolved `keyword-popups.json`
(`ultimatum_ruin`, `ground_tar_gold`, `infinite_hunger_side_arena_debuff`) come from **BuffDefinitions**,
which resolve-keywords.ts merges in. Passing one to `buildOverview` reports it as merely "missing" and
the page silently loses prose — exactly what happened to the Trial of Chaos's only explanatory row.

## The absence of prose is a real answer

**The Trial of Chaos has no explainer keyword at all** — no `ContainsUltimatum`; every `ultimatum_*` row
is a per-effect debuff tooltip belonging on `/chaos/modifiers`. Its overview is ONE entry
(`ultimatum_ruin`, "On reaching 7 Ruin, you will fail the Trials") read from BuffDefinitions. Don't pad
it. Every OTHER map mechanic has a `Contains*` keyword — `ContainsBreach`, `ContainsRitual`,
`ContainsExpedition`, `ContainsDelirium`, and also `ContainsAbyss` / `ContainsIrradiated` /
`ContainsCorruption` for whenever those get built.

## ⚠️ Adding the block means REMOVING the duplicate

Delirium's hand-authored "Deliriousness" and "Grand Mirrors" sections rendered the same two definitions
the new opening block does. Adopting the convention on an existing page is not purely additive — sweep
the page for prose the block now covers. (Delirium's became "How Deliriousness builds", holding only the
constants, and a one-line note about Capricious Shards.) Verified by counting occurrences of the
definition text in the built HTML: exactly 1 each.

## Section counts after (built HTML, `section-head` count)

atlas 17 · sekhemas 8 · **delirium 9** · breach 6 · expedition 6 · ritual 6 · chaos 4 · temple 2.

⚠️ **Atlas is now the outlier at 17** and was NOT touched — 16 of those are its curated game-prose
keyword sections and cutting first-party prose is a content decision, not a layout one. Raise it before
acting.

Related: [delirium-feature](delirium-feature.md), [endgame-page-consistency](endgame-page-consistency.md), [ui-shared-primitives](ui-shared-primitives.md), [ritual-feature](ritual-feature.md).

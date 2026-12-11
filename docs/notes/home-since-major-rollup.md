---
description: "Homepage league roll-up widget — how it aggregates the catalog diff, and the league-launch anchor. ⚠️ The X.Y.0 'major' rule was REPLACED 2026-09-04: a league is not a major version (0.5.5 Forbidden Rites)."
type: project
updated: 2026-12-11
---

# Home since-major roll-up

The exiledata-ui homepage top section (replacing the old section-link nav cards) is a roll-up of
everything new since the current league opened (inclusive of the transition INTO it — the `>=` on the
chain index is what makes e.g. 0.5.0 count). Shipped 2026-07-21/22 (commits ~6fa00c2, 3696ee8, 1fc2619
on exiledata-ui main). News-videos + patch-notes rail below is unchanged.

## ⭐ 2026-09-04 — A LEAGUE IS NOT A MAJOR VERSION. The anchor changed; read this first.

Everything below was written against the original rule: anchor on the last clean **X.Y.0**. That held
only while leagues happened to launch on one, and **0.5.5 broke it** — Forbidden Rites is a full event
league (new mechanic, fresh economy, Expedition moved to core) shipped as a POINT release. The X.Y.0
rule would have kept the homepage advertising the PREVIOUS league and rolled up none of the new content.

The anchor is now a curated **`LEAGUE_LAUNCHES`** map in copy-catalog (`0.5.0` Runes of Aldur, `0.5.5`
Forbidden Rites), which supplies BOTH the anchor version and the league name — the old
`SINCE_MAJOR_OVERLAY` is now that same map. It falls back to the X.Y.0 heuristic with a console warning
when the chain reaches no curated launch. **Adding an entry each league is the one manual step here.**
Update 2026-12-11: forgetting it is no longer silent. Since ui `1ecc4e6` copy-catalog FAILS the build when the
chain reaches a major (`X.Y` or `X.Y.0`) newer than every curated launch. As of today the map still holds
only `0.5.0` and `0.5.5`, so 1.0 needs its entry (step in `exiledata-extraction/LEAGUE-LAUNCH.md`). The
per-entry `sections` arrays are gone (ui `a1e4640`), and `since-major.json` is now written by the
patch-cards block, see [homepage-patch-cards](homepage-patch-cards.md).
Note the 0.5.0 name was also corrected: "Return of the Ancients" is the CONTENT-UPDATE name; the LEAGUE
was **Runes of Aldur**, which is what this widget is about.

Two follow-ons that were only visible after fixing the anchor:
- **Title.** It read "Patch 0.5" for a 0.5.5 anchor — naming the patch that opened the previous league.
  It now drops the trailing segment only when the version ends in `.0` (`0.5.0` → "Patch 0.5",
  `0.5.5` → "Patch 0.5.5").
- **⚠️ Base Items is now FEATURED (capped at 24).** Forbidden Rites added **no gems, uniques or
  ascendancies at all**, so with only the three sections below the widget rendered a heading with an
  empty body. Base Items was excluded originally because it can explode (0.5.0 added 1126) — a cap gets
  both, with `counts.added` kept as the TRUE total so the heading never understates. The component also
  now renders nothing when no featured section has content, so an empty panel is not reachable.

See [league-rollover](league-rollover.md) for the rest of what a league launch breaks.

Pieces:
- Data: `scripts/copy-catalog.mjs` since-major block emits `public/data/since-major.json` by
  aggregating catalog-changelog transitions from the anchor forward. Only FEATURED sections are
  shown: **Gems** (route-only = browsable skill gems, drops internal/NPC/item-granted noise),
  **Uniques** (keeps routeless new uniques as plain text), **Ascendancies** (curated overlay), and —
  since 2026-09-04 — **Base Items** (route-only, capped at 24; see the section above for why).
  Affixes / Monsters stay OMITTED from the homepage (too noisy; full detail on /changes).
- Widget: `src/app/features/home/since-major-summary.ts` (`app-since-major-summary`), loaded via
  `ChangesService.loadSinceMajor()` (TransferState-first). Lists in up to 3 cols (1 col <480px).
- The marketing league NAME is curated (see the 2026-09-04 section — it now lives in `LEAGUE_LAUNCHES`
  alongside the anchor), because it is nowhere in the dat/manifests. New ascendancies USED to be
  hardcoded here too but are now DATA-DERIVED from the Ascendancies changelog section
  (`resolve-ascendancies-diff.ts`), so the overlay's `sections` are empty in practice.
- Widget title = `Patch <version>: <league>`, falling back to "New Since <version>" when no league is
  curated. Lists scale
  1 → `xs`:2 → `md`:3 → `lg`:4 columns. A named `xs` breakpoint (480px) was added to the styles.css
  `@theme` (`--breakpoint-xs`) — the only such small breakpoint in the app.

**Major-boundary heuristic (non-obvious):** a same-name id re-key (rename with fromLabel === label)
in the transition INTO the major is treated as an ADDITION, not dropped. GGG ships dat placeholders
ahead of release and finalizes their Metadata id at the major bump, so these are new-to-players
content the diff would otherwise hide. Verified case: Lineage supports Eonyr's Thunder /
Helbrym's Hide (`SupportGemElectrocuteLineage`/`SupportGemHideOfHelbrym` present in 0.4.0l, re-keyed
to `SupportGemEonyrsThunder`/`SupportGemHelbrymsHide` in 0.5.0). No-op renames in later intra-league
transitions are still dropped (just id churn). See [dont-declare-data-absent](dont-declare-data-absent.md), [patch-diff-feature](patch-diff-feature.md).

**Data strategy decision:** the dat semantic diff stays the SPINE (exhaustive, precise). Don't switch
to parsing patch notes (brittle, loses precision). "New to players" divergences are handled by the
boundary heuristic + curated overlay; cross-check the generated headline lists against official patch
notes manually once per league when curating (human QA, not a scraper).

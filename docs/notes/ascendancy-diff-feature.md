---
description: "Data-derived ascendancy patch history — geometry-free diff from Ascendancy/PassiveSkills dat; Ascendancies section of the /notes/:version data diff (was /changes) + per-ascendancy history + homepage"
type: project
updated: 2026-12-11
---

# Ascendancy diff feature

Data-derived ascendancy change history — "when was an ascendancy added / when did its passives change",
straight from the client dat, NO passive-tree export needed. SHIPPED 2026-07-23 (extraction `9bd880c`,
UI `d44e922` pushed to main → Cloudflare deploy; no assets change). Spans exiledata-extraction +
exiledata-ui. See [patch-diff-feature](patch-diff-feature.md), [classes-guide-section](classes-guide-section.md), [home-since-major-rollup](home-since-major-rollup.md).

**Recurring-run note:** `resolve:ascendancies-diff` is NOT yet in the `resolve` aggregate npm script;
run it alongside `resolve:ascendancies` (before `snapshot`) each patch so future snapshots capture
ascendancies.json. If the resolver logic changes, re-run the scratchpad `backfill-ascendancies.mjs`
recipe (DAT_TABLES=<snap> DAT_OUT=<snap>/resolved per patches/<v>/) then `changelog` + `sync:ui`.
Update 2026-12-11: no longer a manual step. `npm run resolve` is now `resolve-all.ts`, which includes
`ascendancies-diff`. And `/changes` was retired 2026-08-04: the Ascendancies section now renders in the
data-diff half of `/notes/:version`.

FOLLOW-UP — DONE 2026-07-23 (tree-data slice; assets `cff2687` + Pages deploy, UI `030d016`): the
/classes disc views loaded the full ~5.1MB `skilltree/tree-data.json` to render one ascendancy's ~8-node
disc. Fix: `exiledata-assets/scripts/vendor-skilltree.mjs` now also emits `skilltree/ascendancy-tree-data.json`
= the raw export STRIPPED to ascendancy nodes + their groups + INTRA-ascendancy edges (both endpoints
ascendancy) + jewelSlots dropped; classes/skillOverrides/tree/bounds kept intact. `TreeSceneService`
(the /classes-only loader) fetches it instead of tree-data.json; the /passives planner keeps the full
export via its own loader. **~5.1MB → 0.37MB (14×).**
- **Two gotchas (both real, caught in review):** (1) edges are a POSITION-INDEXED array (`node.edges`
  are indices) — `.filter()` reindexes and breaks arc lookups. Safe because `normalize`'s `mapEdgeArcs`
  keys arcs by the `(from,to)` node pair, NOT the index — so filter to intra-ascendancy edges and
  reindexing is harmless. (2) `jewelSlots` were all main-tree; drop them.
- **Verified byte-identical:** scratchpad `gen-ascendancy-tree.mjs` runs the REAL tree-core 0.4.3
  `normalizeGggTree`+`buildScene` on full vs stripped and asserts 0 mismatches (node x/y, connections
  incl. arcs, disc worldAnchor/size) across all 36 ascendancies. Re-run it if the strip logic changes.
- Deploy order MATTERS: assets slice must be live before the UI switches to it (else /classes 404s).
  Also: a pre-deploy GET of a not-yet-existing asset path edge-caches a 404 on the custom domain — bust
  with `?cb=` to confirm after deploy.

**Key enabler:** `PassiveSkills` (rows with `Ascendancy != null`) + `Ascendancy` + `Characters` tables
exist in ALL 20 archived snapshots (0.1.0→0.5.4c) — the GGG tree export only starts at 0.5, so this is
what makes a full-history ascendancy diff possible. Verified count progression: 12 asc (0.1) → 18 (0.2)
→ 21 (0.4) → 23 (0.5.0); the 0.4.0l→0.5.0 +2 = Spirit Walker/Martial Artist.

**Extraction (exiledata-extraction/dat-export/):**
- `resolve-ascendancies-diff.ts` (npm `resolve:ascendancies-diff`) → `data/ascendancies.json`. Flat,
  diff-shaped: per non-placeholder ascendancy `{id(Ascendancy.Id "Warrior1"), name, class, classNo,
  flavourText, nodes[], smalls[]}`. `nodes` = sorted "<Name> — <effect>" strings for NOTABLES+keystones
  (effect = "grants X"/stat lines; SAME flat-string-array shape as Affixes `lines`, so the UI line-diff
  pairs a changed node and word-diffs it WITH the name on the line — a nested {name:{stats}} object would
  lose the name). `smalls` = order-independent multiset of small-pathing stat signatures (dupes kept →
  count changes still diff; generic names would churn if keyed individually). Stat text via
  `stat-render.ts` buildStatIndex(stat-translations)/renderModLines; granted-skill name via
  `gem-catalog.ts` activeSkillFromGemRow.
- `catalog-diff.ts` SPECS: added `Ascendancies` spec (file ascendancies.json, key=a.id, fields
  name/flavourText/nodes/smalls). **`class` is DELIBERATELY NOT a compared field** — it's immutable per
  ascendancy AND the 0.1/0.2 era schemas resolve `Characters.Name` EMPTY (column-label lag, same class of
  bug as the WeaponTypes crit/reload one), which would fire a spurious "class ''→Warrior" on all 18 asc
  at 0.2.1→0.3.0. Label degrades to bare name when class empty.
- **Chain backfill (one-off migration):** scratchpad `backfill-ascendancies.mjs` runs the resolver
  against each `patches/<v>/` raw tables (env `DAT_TABLES=<snap>`, `DAT_OUT=<snap>/resolved`,
  DAT_ALLOW_MISSING=1) → writes `ascendancies.json` into each snapshot's `resolved/`, touching nothing
  else (drift-free: brand-new section resolved by ONE codebase across the chain). Re-run if the resolver
  changes. FUTURE patches auto-include it IF `resolve:ascendancies-diff` runs before `snapshot` (it's NOT
  in the `resolve` aggregate — run it alongside `resolve:ascendancies`, like the catalog-extraction flow).
- Then `npm run changelog` → data/catalog-changes.json gains the section; `npm run sync:ui`.

**UI (exiledata-ui, all via copy-catalog.mjs from catalog-changes.json):**
- **/changes:** section flows through automatically; `enrich()` links ascendancy rows to
  `/classes/<slug>` only when the slug is in `validAscSlugs` (built from the skilltree taxonomy =
  released ascendancies) so unreleased-class rows don't 404.
- **Per-ascendancy history:** history-inversion block emits `public/data/history/ascendancies.json` =
  `Record<slug, HistoryEntry[]>` (one small file, ~24 keys incl. removed "surf-caster"; slug via
  ascNameFromLabel→ascSlug matching class-slug.ts). `ChangesService.loadAscendancyHistory()` +
  `ascendancyHistory(slug)`. `ascendancy-detail.ts` injects ChangesService, `history` computed on
  ascendancySlug(ascName), renders `<app-entity-history [entries]="history()">`. (Browser-only page →
  history loads client-side, not baked into prerender; /changes covers SEO.)
- **Homepage:** `SINCE_MAJOR_OVERLAY` ascendancy adds REMOVED — now data-derived (Ascendancies added to
  FEATURED routeOnly:false + SECTION_ORDER). Overlay keeps ONLY the league NAME (not in dat). Verified:
  homepage shows "Spirit Walker (Huntress)→/classes/spirit-walker", "Martial Artist (Monk)→...".

**Verified:** UI build 5677 routes no [ERROR]; extraction typecheck+lint clean; real changes surface
(Amazon Critical Strike 15%→25% excess-chance at 0.3.0b; Ritualist +"Devotion to the King" grants
Queen's Procession at 0.5.3; Titan Slam-AoE 12%→8% smalls). Minor residual gap: notables whose effect
is a `PassiveSkillBuffs` buff (not `Stats`) render blank text — still diff on existence/grant; resolving
buffs is a future enhancement.

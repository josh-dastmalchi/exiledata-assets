---
description: "2026-12-08 the exiledata-ui build OOMed (locally AND on Workers Builds, prod deploys failed from e3369b4) because 2763 pages inlined reveals.json; fixed by reveals-meta.json + a verify-build size gate"
type: project
updated: 2027-01-01
---

# Build heap OOM

2026-12-08: `npm run build` died with "Reached heap limit" ~45 s into `ng build`. Workers Builds failed the same
way on every push from ui `e3369b4` (Reveals: 1.0.0 unique tooltips); last good deploy `e40ff70`. Check deploys
with `gh api repos/josh-dastmalchi/exiledata-ui/commits/<sha>/check-runs` (the output only links the CF dashboard).

**Why:** Angular holds every prerendered page in memory. Item/modifier/quest pages called `RevealsService.load()`,
so TransferState inlined the full 549 KB reveals.json into 2763 pages: 1.5 GB of a 2.4 GB prerender, for three
tiny fields. Fix (built 2026-12-08): `reveals-meta.json` + `loadMeta()` for those pages; prerender 2.4 GB -> 848 MB,
item pages 645 KB -> 81 KB, builds at the default heap again. `scripts/verify-build.mjs` now rejects a build over
1500 MB total HTML or with any one inlined file over 250 MB summed across pages, and logs the top three each build.

**How to apply:** a shared file loaded by a page prerendered once per entity is copied into every one of those
pages; give such pages a slice. The next-largest offenders were fixed the same way. Skill hubs (ui `02aa4b0`;
skills/supports.json was 86 MB across 396 hubs): each hub's "Other applicable supports" is precomputed into
`skills/skill/<id>.json` (still prerendered), and `/uniques/:section` reads `uniques/<section>.json` instead of the
whole `uniques.json`. Build HTML 945 -> 873 MB; hubs avg 47 -> 27 KB br; flasks/jewels/tablets ~95 -> 12-15 KB br.
Then (ui `732d064`) the glossary: `keywords.json` is RETIRED, every `/guide` + `/buffs` page reads its own
`keywords/{guide,buffs}/<key>.json` (89 -> 11-34 KB br). Still open from the same page-weight audit: `/classes` inlines `reveals.json` (goes away at reveals retirement, don't slice it).
DECIDED 2026-12-11 (user took my recommendation): `/notes` duplicates `/notes/<latest>` in full, so it now names
that page as its canonical (drops out of the sitemap; page unchanged for visitors). A light `/notes` index was the
weight-saving alternative, not taken. The version page's 1.8 MB DOM stays: all lines render inside collapsed
`<details>` so Google indexes them and Ctrl+F finds them. `/passives/changes` LEFT AS IS (71 KB br): the audit's
"load only the latest patch" is wrong, 331 of its 336 KB IS the 1.0 diff (1066 changed nodes); the alternatives
(collapse changed nodes, per-patch URLs) cost crawlability or a URL change for no real saving. Inter is ALREADY Latin-subset (`scripts/subset-inter.mjs`): its
102 KB is the two variable axes, so don't re-propose "subset Inter".
If a build ever OOMs anyway, spawn it with a bigger heap to see the verify-build report:
`node -e "require('child_process').spawnSync('npm',['--prefix','C:/dev/exiledata-ui','run','build'],{stdio:'inherit',shell:true,env:{...process.env,NODE_OPTIONS:'--max-old-space-size=12288'}})"`
Related: [reveals-feature](reveals-feature.md), [detail-body-hydration-seed](detail-body-hydration-seed.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md).

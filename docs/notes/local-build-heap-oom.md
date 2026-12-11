---
description: "2026-12-08 the exiledata-ui build OOMed (locally AND on Workers Builds, prod deploys failed from e3369b4) because 2763 pages inlined reveals.json; fixed by reveals-meta.json + a verify-build size gate"
type: project
updated: 2026-12-09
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
pages; give such pages a slice. Next-largest offender (not fixed): skills/supports.json, 86 MB on 396 skill hubs.
If a build ever OOMs anyway, spawn it with a bigger heap to see the verify-build report:
`node -e "require('child_process').spawnSync('npm',['--prefix','C:/dev/exiledata-ui','run','build'],{stdio:'inherit',shell:true,env:{...process.env,NODE_OPTIONS:'--max-old-space-size=12288'}})"`
Related: [reveals-feature](reveals-feature.md), [detail-body-hydration-seed](detail-body-hydration-seed.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md).

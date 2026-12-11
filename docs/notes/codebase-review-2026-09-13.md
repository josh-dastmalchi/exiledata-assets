---
description: "2026-09-13 whole-codebase improvement pass: first-ever review of the Angular app (30k lines, 6 spec files) plus a re-verification of the open worker items and the build/deploy/repo layer. 14 verified app findings, 6 worker items, sitemap lastmod, git packing. BUILT: app #1-#7, sitemap lastmod, git gc, worker #10/#11/#12. Still open: app #8-#14, worker #8/#9."
type: project
updated: 2026-12-11
---

# Codebase review 2026-09-13

Read alongside [worker-review](worker-review.md) (worker), [copy-catalog-review](copy-catalog-review.md) (all built) and [extraction-code-audit](extraction-code-audit.md) (dat-export).
This pass covered what those did NOT: `exiledata-ui/src/app`, the ui build/deploy scripts, the assets repo, and repo hygiene.
Method: one subagent read the app with the "file:line + how verified + CONFIRMED/PLAUSIBLE" brief; I spot-checked its
top five by grep/read and all five held. Bundle measured from the 2026-09-11 build: main 89 KB brotli, 131 lazy chunks
477 KB brotli total, CSS 11 KB brotli, largest chunk is PixiJS (tree pages only). Nothing to fix there.

**Why:** the app had never had a review; every earlier pass found half its backlog wrong on inspection, so these carry anchors.
**How to apply:** verify the anchor still exists before building; everything not marked ✅ below is a proposal, not a decision.

✅ **BUILT 2026-09-13 (committed, not pushed — ui `33cdc5f`, assets `3354944`):** app findings **#4, #5, #6**,
worker **#11** (minus `idx_sessions_expiry`, kept on purpose), the **`git gc`** on both repos, and the assets
`.gitignore` comment. Every anchor in this file held exactly as filed when checked against the code. Detail,
including the one change made beyond a filed finding, in [pending-work](pending-work.md).

## Angular app (all CONFIRMED by the agent, top five re-verified by me)

1. ✅ BUILT (`3fc15db`). The count was 35 loaders across 17 files, not ~25. `loadOnce` as a field initialiser, so the
   latch is a closure. ⚠️ It exposed a latent bug (the unreachable error `label`) recorded in [pending-work](pending-work.md).
2. ✅ BUILT (`e35c677`). `restoreFor(prefix, id?)` + `bind(prefix, id, snapshot)`; all 8 pages dropped `Router`.
   ⚠️ "two shapes already diverged" was only half right: the real divergence was the missing empty-key guard (uniques
   banked a junk `uniques:` snapshot). The `if (saved)` vs `saved?.x ?? default` split is CORRECT in both places and
   was left alone: only the per-param pages reuse one component instance across views, so only they must reset.
3. ✅ BUILT 2026-09-23 (ui `11d9a3e`), differently: `util/route-param.ts` (`routeParam` + `onRouteParam`, synchronous)
   across 18 pages. `toSignal` was the /quests hydration bug, so don't re-propose it ([pending-work](pending-work.md)).
   Route param -> signal boilerplate in 12 detail pages; `act-page.ts` already shows the terser `toSignal` form.
4. ✅ BUILT. **Dead:** the ProblemDetails interceptor/service/model wrap every non-/data request; the worker never emits
   `application/problem+json` (0 hits). Delete 3 files + the `app.config.ts` entry.
5. ✅ BUILT. **a11y:** sortable `<th>` (`ui/sort-state.ts` host) has role/tabindex/aria-sort but no `scope="col"`; 45 `<th>` across 14
   files, only 19 carry scope, none of the sortable ones. One host line fixes 7 tables.
6. ✅ BUILT. **a11y:** `keyword-line.ts` `role=button` spans handle Enter but not Space, and `focus:outline-none` beats the global
   `:focus-visible` ring. (The sortable `<th>` had the same ring suppression; fixed with it.)
7. ✅ BUILT 2026-09-23 (ui `e7c0cf9`): `util/tag-filter.ts` + `util/set.ts`; items/mods keep their own chip palette on
   purpose, and the `tagBtn` class string is still declared in both skills and supports pages.
   Tri-state tag filter (`cycleTag`/`tagStateClass`/`tagBtn`) byte-identical in skills + supports pages, a third variant in
   items/mods; the Set-toggle idiom appears 7 more times.
8. External-link SVG inlined 3x (browse-shell x2, section-rail, the latter without aria-hidden) while `ui/icon.ts` ships it.
9. `gem-detail.ts:228` resets a signal via `effect`; `linkedSignal` is the idiom (used once in the app already).
10. Cheap untested pure modules: `isStaleChunkError`, `createSortState`, `line-diff` (LCS), `parseRichText`, `weaponStatRows`,
    `perSpirit`, valuation `fmtNum/fmtPct`, `actLabel/byProgression`, `viewport.ts` (header says kept DOM-free to be
    testable), `class-slug.ts` (shared with prerender enumeration), `categoryLinks`.
11. Write-only `SearchService.loading`; `query(term, facet)` never passed a facet; 5 over-exports.
12. Four surfaces still bypass `panel`/`field` (mobile-nav-opener is shared chrome).
13. `inline-block` legend dots in `passives-tree-page.ts:216-225` (only layout-convention hits in the app).
14. Em dashes: zero in copy or TS strings; pervasive in comments (75 template comment lines, hundreds of TS lines).

Checked and fine: SSR guards, no in-place sort on cached slices, all 21 component subscriptions use takeUntilDestroyed,
rel=noopener everywhere, styles.css has no dead utilities, route tables consistent, shared primitives adopted where they apply.

## Worker items still live (re-verified against current code)

Update 2026-12-11: #4 probed NOT live 2026-09-24, #10 BUILT (ui `15973a8`), #12 FIXED (ui `b2075f2`); #8 and #9 are still
open. Detail in [worker-review](worker-review.md).

- #4 delisted valuations never leave the snapshot: `finalizeHarvest` reads `getValuations` unfiltered, `upsertValuations` only
  upserts. PLAUSIBLE as a live symptom, CONFIRMED as code shape.
- #10 three identical `CHUNK = 50` batch loops remain (`db.ts:687,728,785`).
- #11 ✅ BUILT (migration 0014, applied remote + verified against `sqlite_master`). Removed: `getValidServiceToken` +
  `save/loadServiceToken` + `service_tokens` table + `clientCredentials`/`CX_SCOPE`; `POLLER_ID_EXPORT`;
  `idx_valuations_category`. ⚖️ `idx_sessions_expiry` KEPT on purpose — the login flow is live code, merely dormant,
  and the index costs nothing on an empty table.
- #12 `serveCachedJson` cold conditional request returns 304 without warming the cache or sending an ETag (`index.ts:387-389`).
- #9 no cx status surface (`leagueSource` is logged, nothing exposes it).
- #8 no route/SQL/Workflow tests (partly closed by cxRederive.test.ts).

## Build / deploy / repo layer (mine)

- ✅ BUILT (`156b35a`). **sitemap `lastmod` was the build date on every one of 7,248 URLs** (`gen-sitemap.mjs:64`). Now the
  newest `extractedAt`/`generatedAt` across `data-src/*.json`, site-wide. See [pending-work](pending-work.md) for why not per-section.
- ✅ BUILT. **git never packed two repos:** ui 6,208 loose objects / 114 MB, extraction 7,447 / 606 MB, both `size-pack 0`.
  `git gc --prune=now` on each measured **114 MB → 9.61 MiB** and **606 MB → 52.72 MiB**, one pack, 0 loose. Local only:
  no SHA, ref or remote change. Assets pack is 862 MB (binary art history; LFS would be the only lever, not worth pitching).
- Dependencies: everything is patch/minor behind (Angular 22.1.3 -> 22.1.6, wrangler, workers-types, hono); majors held:
  TS 7 (Angular peer, see [dependency-upgrade-policy](dependency-upgrade-policy.md)) and vitest 5. A routine `npm update` is due, nothing urgent.
  Update 2026-12-11: done since (ui `35ef4d7` 2026-11-13, `fb9b130` Angular 22.3 on 2026-12-07); vitest 5 taken in `e40ff70`.
- Retired scripts kept deliberately with loud headers: `scripts/deploy.mjs` (`deploy:pages-legacy`), `worker/scripts/deploy.mjs`
  (orphan). Not a finding; recorded so nobody re-reports them.
- ✅ BUILT. `exiledata-assets/.gitignore` comment still names `exiledata-api/dat-export` as the tooling home. Doc rot only.
- Parked, not dropped, from 2026-09-05 (don't re-pitch unasked): Workers Builds running `npm run check`, a post-deploy smoke
  script, git-based assets deploy. No hosted CI remains a known, documented gap ([ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md)).

See [pending-work](pending-work.md) for the DO-NOT-RE-PROPOSE list that gated this review.

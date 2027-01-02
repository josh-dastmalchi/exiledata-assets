---
description: "There is NO CI in any repo — Cloudflare Workers Builds runs only `npm ci && npm run build`, so a push to exiledata-ui main deploys with no lint/typecheck/tests. Gated 2026-07-31 with `npm run check` + pre-push hooks and by moving the artifact guard into postbuild. wrangler's esbuild strips types WITHOUT checking, so a worker type error ships."
type: reference
updated: 2027-01-01
---

# CI gaps & deploy gates

Audited 2026-07-31. No `.github/` in any of the three repos — the deploy is Cloudflare **Workers Builds**
on a push to `exiledata-ui` `main`, and its build command is the ONLY thing that runs.

## What that meant (and could regress to)

- 98 tests, `ng lint`, and `typecheck:worker` never ran on the path that ships.
- **`wrangler deploy` bundles the worker with esbuild, which strips types WITHOUT checking** — so a worker
  type error shipped silently. `npm run typecheck:worker` is not optional; nothing else catches it.
- The `localhost`/`REPLACE_ME` artifact guard lived inside `scripts/deploy-app.mjs` — the LOCAL fallback
  deploy. The git path that actually ships skipped it entirely. **The guard was on the door nobody uses.**

## Added 2026-08-05

- **`verify-build.mjs` now also asserts `app.routes.server.ts` and `public/_redirects` agree** about
  which routes are `RenderMode.Client`, in both directions. A route in the first but not the second is a
  hard 404 in production; a rule for a route that IS prerendered is dead weight that reads as if the page
  were still a shell. `gen-sitemap.mjs` no longer keeps a THIRD hand-written copy — it derives its list
  from `_redirects` (a `→ /index.csr 200` rewrite *is* a route with no HTML). The stale-`/valuation`
  sitemap URL lived in exactly that gap. **Verified the guard REJECTS, not just that it passes.**
- **`anyScript` (380/450 KB) + `allScript` (1.75/2 MB) budgets** in `angular.json`, set from measured
  sizes. Only `initial` and `anyComponentStyle` existed, so any lazy chunk could grow unbounded.
- **`noUncheckedIndexedAccess` + `noImplicitOverride` on `worker/tsconfig.json`**, matching the app's.
  Load-bearing because wrangler's esbuild strips types without checking.

## The gates now in place

- **`scripts/verify-build.mjs` runs from `postbuild`**, so it fires on every path that produces a
  deployable artifact, Workers Builds included. Verified in both directions — it rejects a build with an
  injected `localhost` reference, naming the file. (A guard you've only seen pass is not verified.)
- **`npm run check`** = `format:check && typecheck:worker && lint && test:all`, wired to `.husky/pre-push`
  in exiledata-ui and dat-export. **Confirmed firing on a real push 2026-08-09** (~55s): 50 app + 59
  worker + 7 script = **116 tests**, up from 98. ⚠️ Don't describe this repo as having no gate on the
  shipping path — the hook is the gate, and it blocks the push, not just the build. Running `lint` and
  `format` by hand beforehand is therefore belt-and-braces, not required. `ng build` is deliberately NOT in the hook: ~60s,
  and a failed Workers Build leaves the running deployment in place, so it's already fail-safe.
- Worth knowing: **a failed build means no deploy**, so the risk is shipping something that builds but is
  wrong — not downtime. That's what shapes where the gates belong.
- The rest of the chain (`exiledata-ui/package.json` + `angular.json`): `check` also runs
  `node scripts/check-nul.mjs` (since 2026-10-14) and `typecheck:app` (`ngc --noEmit`, since 2027-01-02);
  `postbuild` runs the unified `scripts/postbuild.mjs` (redirect stubs, sitemap, and all build guards including
  shadowed-301 detection); the `allScript` budget is 2000/2400 kB (ui `a84884b`), `anyScript` still 380/450 kB.
  Still no `.github/` in exiledata-ui.

## Deploy verification gotcha (cost a false "deployed" report)

The Workers **REST API returns `result.deployments` NEWEST-FIRST**, while `wrangler deployments list`
PRINTS them oldest-first. Taking `d[d.length-1]` yields the OLDEST deployment — it differs from your
baseline immediately, so a watcher "detects" a deploy on its first poll and smoke-tests the PREVIOUS
build. **Always sort by `created_on`.** Also: a watcher that can't fail isn't a check — log each poll so
silence is visible, and fail loudly on timeout.

When smoke-testing after a deploy, include a **404 control**: the retired-worker clobber signature is
*root 404s while `/api` keeps working*, so a check that only pings `/api` misses the worst failure mode
this stack has actually had ([retired-worker-disarmed](retired-worker-disarmed.md)). Also follow redirects — Cloudflare assets 307
`/atlas` → canonical form, which looks like a failure with `redirect: 'manual'`.

Still open: items 4–7 and 9 of the 2026-07-31 process review — copy-catalog warning budget, git-based
Pages deploy for the assets repo, a committed post-deploy smoke test, assets file-cap monitoring. See
[pending-work](pending-work.md).

Related: [local-dev-and-deploy](local-dev-and-deploy.md), [dependency-upgrade-policy](dependency-upgrade-policy.md), [hold-pushes-until-asked](hold-pushes-until-asked.md).

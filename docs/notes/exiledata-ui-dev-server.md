---
description: "exiledata-ui: `ng serve` (npm run start, :4200) IS the dev loop (dev SSR + live reload, HMR OFF since 2026-09-05). What a running server picks up live vs the few startup-only files that need a restart; `dev:status` says which. Real build + worker:dev only to verify deploy shape."
type: feedback
updated: 2026-12-11
---

# exiledata-ui dev server

**`ng serve` IS the loop.** `angular.json` has `ssr.entry: src/server.ts`, so `ng serve` runs dev-mode SSR +
hydration and renders each request through the same `server.ts` as the prod prerender (verified: fully rendered
HTML, not an empty shell). The old "never ng serve" rule confused build-time prerender with server rendering.

**How to apply, two modes:**
- **Iterate (default):** `npm --prefix /c/dev/exiledata-ui run start` (http://localhost:4200, binds IPv6, use
  `localhost`). Start the ASSETS server too, `npm --prefix /c/dev/exiledata-assets start` (:4201, IPv4 only);
  dev `assetsUrl` points there, so with it down EVERY image is broken. `/api` needs `worker:dev` or a shim on :8787.
- **Verify deploy shape (before commit/push, or when touching `/api`, headers, redirects):** `npm run build`
  then `npm run worker:dev`. The ONLY things that catch a build-time prerender failure, the CF layer
  (`_headers`/`_redirects`, CSR-shell rewrite), `/api`, and case-sensitive art paths.

## What a running `ng serve` picks up, and what needs a restart (VERIFIED 2026-09-05)

Each verified by editing the thing and fetching the server-rendered page (and, for routes, driving a real
Chrome via playwright-core). Canonical table lives in `exiledata-assets/DEVELOPMENT.md`.

- **Component template / class edit: LIVE (~4 s), full page reload.** HMR is now OFF (`serve.options.hmr:
  false` in `angular.json`). Template HMR had repeatedly left a stale compiled template running against a new
  class: `TypeError: ChangeDetectionStrategy is undefined` (2026-07-22), `ctx.<removed> is not a function`,
  and header art silently vanishing after a binding rename (2026-08-01, `background-image: undefined`, no
  error). Each was diagnosed as a code bug first. With HMR off there is no such phantom; delete the option
  to get HMR back. `hmr.js` in @angular/build shows the model: only CSS and component templates were ever
  hot-swapped, everything else was already a full reload.
- **`app.routes.ts`: LIVE.** A new route rendered server-side 4 s after the save; the server pushed a reload to
  the open tab and client-side navigation (popstate) matched the new route with no NG04002. ⚠️ **The
  "routes array needs a FULL ng serve restart" rule (CLAUDE.md, 2026-07-14) did NOT reproduce and is
  retired.** If NG04002 shows up again, look for something else before restarting.
- **`public/**` incl. `public/data/**`: LIVE, next request, new files included.** The Angular assets middleware
  reads the file from disk per request. ⚠️ The 2026-09-04 note that "ng serve snapshots public/ at startup"
  was WRONG: the raw `/data/x.json` was always fresh. What was stale was the SSR side: `server-data.interceptor.ts`
  kept a module-level `parsedBodyByPath` cache keyed on path alone, so a re-staged catalog rendered old data
  for as long as the server ran (also the 2026-07-27 "right number of rows, empty cells" phantom). **FIXED
  2026-09-05:** the cache revalidates on mtime + size (a stat per read). So after copy-catalog, or extraction's
  `sync:ui` (which now re-stages `public/data` itself), the page is fresh on the next request, no restart.
  Update 2026-12-11: one exception, per the DEVELOPMENT.md table (seen 2026-12-10): a NEW `.html` file at the
  ROOT of `public/` (a temp mock page) 404'd until a restart, while existing files kept serving.
- **Startup-only inputs, RESTART NEEDED:** `angular.json`, `package.json`/`package-lock.json` (a dep install),
  `tsconfig*.json`, `app.config.ts`, `app.config.server.ts`, `app.routes.server.ts`, `main.ts`,
  `main.server.ts`, `server.ts`. `node scripts/dev-servers.mjs status` (`npm run dev:status`) compares their
  mtimes with the server's start time and prints **RESTART NEEDED** naming the file; it also warns when
  `public/data/index.json` is older than `data-src/*.json` or copy-catalog itself (run `npm run catalog`).
- **Deleted/renamed component served stale from the bundle (2026-07-30)** predates HMR-off and had the
  signature "server HTML has the new element, the DOM has the old one, survives a new browser". If it recurs:
  stop, delete `.angular/cache`, restart. Verify by fetching the page yourself and diffing against the DOM
  before hunting a hydration bug ([verify-my-own-wiring-first](verify-my-own-wiring-first.md)).

## Operating the servers (I own the lifecycle; never tell the user to restart, and never PROMPT to do it)

⭐ **Every inspect/stop/wait goes through `node /c/dev/exiledata-ui/scripts/dev-servers.mjs`** (`status` /
`stop <ui|worker|assets|all>` / `wait <target> --timeout N`; also `npm run dev:status|dev:stop|dev:wait`).
Leading token `node` = allowlisted = silent; `netstat`/`taskkill`/`Get-Process` each cost a prompt (the user
called this out). Start with `npm --prefix /c/dev/exiledata-ui run start` as a background task, then `wait`.
⚠️ **Start it ONLY as the agent's background Bash task, never via a detached `spawn` from node** (2026-09-05):
the detached shell opened a visible terminal where the Angular CLI stopped at its interactive "enable
autocompletion? (Y/n)" prompt, so the server never started and `wait` timed out at 240 s; the user had to
tell me. The background task has no TTY, so `ng` never prompts there. Belt and braces: `ng config -g
cli.completion.prompted true` is now set, which records the question as already asked.
⚠️ If I stop the assets server on :4201, RESTART it, or the user sees "the art won't load".

- **`stop` MUST climb to the SUPERVISOR, and does (2026-08-01).** `wrangler pages dev` holds the port in a
  `workerd` CHILD; killing only the listener's tree makes wrangler respawn one that accepts connections and
  answers nothing, while `status` shows a fresh start time ("up but broken" rather than "stop failed").
  `stop` walks `ParentProcessId` while the ancestor is a dev process, kills that tree, and re-probes.
  Two listeners on one port is the tell.
- **wrangler snapshots its asset manifest at startup** and walks 8787 to 8789 when a zombie holds its port.
  A fresh `/atlas/tree` 404ing through the worker while siblings are 200 (2026-08-01) was a zombie on :8787
  answering from an old manifest, not a wrong `_redirects` line. `dev:status` shows the stale start time.
  Never use `wrangler dev`/`watch` as the edit loop (`ChunkLoadError` on new chunk hashes).
- **Run builds via the npm scripts** (cwd = the UI repo): the prerender's `process.cwd()/public/data` lookup
  fails from elsewhere. `npm run watch` now writes `dist/watch`, so it can no longer bake localhost URLs into
  the deploy dir; `verify-build.mjs` still guards for it.
- **A prod `npm run build` clobbers `dist/exiledata-ui/browser`**; if `worker:dev` serves that dist, build to
  `--output-path=dist/verify` instead.

Canonical doc: `exiledata-assets/DEVELOPMENT.md` (the verified table). Binding copies in both `AGENTS.md`s.
See [local-dev-and-deploy](local-dev-and-deploy.md), [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [bash-permission-friction](bash-permission-friction.md), [ui-layout-measurement](ui-layout-measurement.md).

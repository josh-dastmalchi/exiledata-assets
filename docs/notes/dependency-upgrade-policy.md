---
description: "What's deliberately HELD back in the three repos and why (typescript ~6.0 blocked by Angular's peer range; @types/node ^24 in dat-export), the npm-audit finding that must NOT be 'fixed', and the tarball-diff method that catches a minor bump silently moving behaviour. 2027-01-01: hono 5.0.8 TAKEN (ui `335f1d2`) after a real-route probe on v4 vs v5 came back identical; hono v4 support ends April 2027."
type: reference
updated: 2027-01-02
---

# Dependency upgrade policy

From the 2026-07-31 sweep (`npm outdated` across all repos → ui `00ba9df`, ext `1ee6995`), refreshed
2026-08-21. Read before taking a version bump here; `npm outdated` alone does not tell you which of
these are safe.

**`exiledata-assets` has NO dependencies at all** — its `start` script runs `npx -y wrangler`, so there
is nothing to upgrade in that repo. Only `exiledata-ui` and `exiledata-extraction/dat-export` have
lockfiles.

**Past practice: plain `npm update`, do NOT rewrite the `package.json` ranges.** The declared ranges are
deliberately stale floors (`^22.0.7` while 22.1.3 is installed); the lockfile carries the exact versions.
A sweep should touch only `package-lock.json`.

## Held on purpose — do NOT bump

- **`typescript` stays `~6.0`** (both `exiledata-ui` and `dat-export`). TS 7 is available but
  `@angular/compiler-cli` AND `@angular/build` peer-require **`">=6.0 <6.1"`**, so it is hard-blocked
  until Angular 23. Check the peer range, not the changelog. Re-checked 2026-12-07 at Angular 22.3.2:
  still `>=6.0 <6.1`. **dat-export is blocked too**, by `typescript-eslint` (`<6.1.0` at 8.75): TS 7
  (the native port) ships only a `tsc` binary with no JS API, which typed linting needs.
- **`@types/node` stays `^24` in `dat-export`** to match its `engines: >=24`. `exiledata-ui` is on `^26`
  independently — the two are not meant to match.

## ✅ `npm audit` in exiledata-ui: CLEARED as of 2026-08-21 (was 3 moderate)

The 3 moderate path-traversal findings in `@hono/node-server` (reachable only as `@angular/cli` →
`@modelcontextprotocol/sdk` → `@hono/node-server`, dev tooling only) are **gone** — `npm audit` now
reports 0 vulnerabilities. The Angular CLI 22.1.5 bump carried a newer MCP SDK, exactly as predicted.
Nothing to leave alone any more; if the count is non-zero again it is a NEW finding, so read it fresh.
Historical note for the same shape recurring: `npm audit fix --force` wanted to *downgrade*
`@angular/cli` to 21.0.4, which was strictly worse, and the `hono` we actually ship is a **different
package** from `@hono/node-server`.

## ⚠️ THE LESSON: a minor bump can move behaviour into an opt-in wrapper

**`pathofexile-dat` 15.1 → 15.2** (in-range, `^15.1.0`) refactored `cli/bundle-loaders.js`:
`FileLoader`'s internal bundle memo was **moved out** into a new opt-in `CachingBundleLoader` decorator
that the library's own CLI wraps. Our `openBundle()` passed the raw loader straight in, so every
`FileLoader` read re-read the whole containing bundle from disk. See [exiledata-extraction-tooling](exiledata-extraction-tooling.md)
for the fix.

**Nothing caught it and nothing would have:** `FileLoader.create(base)` still typechecks, still
compiles, still returns correct bytes — `openBundle` types both sides `any` anyway. There is no test
that would fail. It just gets slower, silently. Tests + typecheck are not sufficient review for a
dependency bump.

## The method that DID catch it — cheap, do this for any load-bearing lib

Fetch both tarballs and diff the `dist/`, rather than trusting the version number or hunting for a
changelog (`pathofexile-dat` has none; `@poe2-toolkit/tree-core` has none either). A ~30-line node
script — fetch, `zlib.gunzipSync`, walk the 512-byte tar headers — is enough; no shell `tar` needed.
It answered both questions in minutes:

- `pathofexile-dat`: `dat/reader.js`, `dat-file.js`, `header.js` and every `bundles/*` primitive
  **byte-identical** → table decoding provably unchanged, so no re-extraction needed. Only the loader
  and sprites moved.
- `@poe2-toolkit/tree-core` **0.4.3 → 1.0.0**: every dist `.js` and `.d.ts` byte-identical. A pure
  "we're stable now" 1.0 marker, zero risk — which a major-version bump does not advertise.

**Generalise:** for a major, diff the dist before assuming breakage; for a *minor* on a load-bearing
lib, diff it before assuming safety. The direction of surprise runs both ways.

## The two load-bearing runtime libs in `exiledata-ui`, and how to clear each

- **`hono`** — the shipped worker framework. Its releases DO have real notes, so read those instead of
  diffing. 4.12 → 4.13 was perf + additive (HTTP QUERY method, opt-in 405 middleware) + fixes; the one
  thing to watch was RegExpRouter now rejecting unsupported path patterns **at registration**, which
  the 59 worker tests would surface immediately.
- **`pixi.js`** — the tree renderer, and the one shipped lib **no build or test covers**: the trees are
  client-only WebGL, so a broken renderer builds, typechecks and prerenders clean, then paints black.
  Clear it by loading `/passives/tree` + `/atlas/tree` and LOOKING (see [ui-layout-measurement](ui-layout-measurement.md)).
  8.20's breaking changes were all WGSL/WebGPU, `ParticleContainer`, `Polygon.strokeContains` and
  `Rectangle.containsRect` — **none apply to us**: `tree-view.ts` pins `preference: 'webgl'` and we use
  none of those APIs. Grep for the named APIs first; that answers most pixi bumps in one call.

**2026-09-25 sweep** (`npm update`, lockfiles only): pixi 8.21's one break is `Matrix.decompose`/`setFromMatrix`
on mirrored matrices (+ reparentChild/replaceChild); we use none. 8.21 adds a `@xmldom/xmldom` "not ESM" build
WARNING via its WebWorkerAdapter: harmless, xmldom is not in the browser output (the browser adapter uses native
DOMParser). **vitest 5** is now out, a major outside `^4`, NOT taken; it needs its own look. npm 11 now prints
"install scripts blocked" for esbuild/workerd/lmdb: harmless, the build, tests and prerender all pass.

**2026-11-13 sweep** (`npm update`, lockfile only, NOT yet committed at time of writing): audit 27 (10 high) → 9
moderate. Shipped fixes: @angular/router + platform-server 22.2.0→22.2.6 (SSR DoS / open redirect), hono
4.13.9→4.13.18. Pixi 8.21→8.23 cleared by screenshotting both trees. Prettier 3.10 reflowed 4 templates
(`</a\n>.` → `</a>.`), whitespace-identical. ⛔ The 9 leftover = ONE lint-only chain: minimatch <11.0.1 under
eslint 10 / typescript-eslint, which pin `^10.x` with no fixed 10.x; `audit fix --force` would DOWNGRADE to
eslint 9. Leave it until they move to minimatch 11. oxc re-checked same day: both gates in
[lint-format-tooling-speed](lint-format-tooling-speed.md) still closed (oxfmt now sorts Tailwind natively, but is still beta).

**2026-12-07 sweep** (`npm update`, lockfiles only): Angular 22.2→22.3, hono 4.13.24, wrangler 4.171,
eslint 10.16. Audit now **0** in both (the minimatch chain cleared). pixi unchanged (8.23.0), so no tree
check needed. Majors outside range, reviewed one at a time: hono 5, vitest 5, jsdom 31, tree-core 2.0.

**tree-core 2.0 TAKEN (2026-12-07):** a REAL break this time (tarball diff: geometry/connections/normalize
unchanged, `allocate.js` rewritten to PoB `PassiveSpec` parity). `clearAscendancyAllocation`/
`toggleAscendancyAllocation` now take+return `{ allocated, weaponSets }` plus the class start and the MAIN
graph (the per-ascendancy graph is gone from our page); `removalSet` gained a `data` arg. The hover preview
now uses `allocationOutcome`/`ascendancyOutcome`, and `AllocationPreview` is `{ add, remove }` (a choice
swap does both). Verified by driving the page's own onClick/onHover via `ng.getComponent` in playwright
(probe: Pathfinder choice swap, Oracle's Unseen Path → Hidden Forms, ascendancy switch, main-tree removal).

**tree-core 3.1.1 TAKEN (2026-12-11):** no CHANGELOG past 1.0 in the local checkout; read
`git -C /c/dev/poe2-toolkit diff tree-core-v2.0.0 origin/main -- packages/poe2-tree-core/src` instead (origin's
CHANGELOG.md is current). The 3.0 breaks (`WeaponSet` 1|2|3, set paths detour around keystones/sockets) touch
nothing: we never paint weapon sets. The REAL trap: 3.0's `normalizeGggTree` strips `<underline>{…}` from node
stats, which our `app-stat-text` used to find "Grants Skill" links (53 tree nodes + the ascendancy pages); it now
also underlines a plain `Grants Skill|Item: X` line. Picks moved onto tree-core's `variantChoices` (effect ids);
the share URL kept `v=<skill>.<option index>`, so old links read the same (2026-12-14: now `p=<skill>.<effect id>`,
with `v` still read; see [skilltree-feature](skilltree-feature.md)). The counter uses `pointUsage` +
`passivePointBonus` (start nodes and free nodes no longer count; Pathfinder's path adds +4 to the cap; the base cap went 120 → 123). Verified
with a throwaway spec on the real 1.0 export (Path of the Warrior: a node by the Warrior start costs 1 point vs
21 via the Sorceress; Lessons in War placeholder → Redblade slot, Mutewind swap moves the points) and in Chrome.
See [app-side-upstream-fixes](app-side-upstream-fixes.md).

**jsdom 31 TAKEN (2026-12-07):** test-only (the `ng test` environment). Its breaks (canvas backend →
`@napi-rs/canvas`, new CSS engine, async parsing at blocking scripts) touch nothing we use: no spec reads
canvas or computed styles. jsdom has NO changelog file in the repo; read the GitHub releases API instead.

**vitest 5 TAKEN (2026-12-07):** `@angular/build:unit-test` peer-accepts `^4.0.8 || ^5.0.0`; no `@vitest/*`
packages here. Both suites ran unchanged (87 + 142). Watch in NEW specs: mocks are now cleared before each
test, and an un-awaited async assertion fails the test.

**hono 5 ASSESSED, NOT TAKEN (2026-12-07):** 5.0.0 published 2026-12-08 02:22 UTC, hours before the review and
4 days before the 1.0 launch, so it was held to after launch + a 5.0.x patch. Our code looks compatible:
we import only `hono`, `hono/cookie` (unsigned), `hono/cors`; no adapters; every `c.json` gets an object
literal; POST bodies use `c.req.text()`; worker tsconfig is already `moduleResolution: Bundler`. The wildcard
rewrite was the risk (auth = `app.use('/characters/*', requireSession)`), and since the worker tests never
touch a route, it was checked by running our route table through v4 and v5 side by side: IDENTICAL
middleware coverage and statuses. Migration guide: `honojs/hono` `docs/MIGRATION.md`.

**hono 5.0.8 TAKEN 2027-01-01 (ui `335f1d2`, pushed on the user's yes; `^5.0.8`, package.json + lockfile only).**
Why now: v4 gets security fixes only, and only until the end of April 2027
(honojs/hono #5707; they publish under the `latest-4` tag, 4.13.28 today). Read the migration guide and the 5.0.1 to
5.0.8 notes: nothing touches us (no `c.req.json()`, no keyless `c.req.query()`, no signed-cookie helpers, no adapters,
only trailing `/*` wildcards, no regex params, no `secureHeaders`/`etag`/`timing`/`poweredBy` middleware, which is what
5.0.8's "immutable headers" fix was about, not `cors()`). `typecheck:worker` clean, 147 worker tests pass.
- ⭐ **The gate that matters, since no test touches a route: probe the REAL app under `worker:dev` on both versions.**
  61 requests, each sent twice behind a per-capture `_cb=` cache-buster (so pass 1 is an edge-cache miss and pass 2 a
  hit in both captures) plus an `If-None-Match` replay wherever an ETag came back: 131 responses, status + 14 headers +
  body compared. v4 vs v5: 127 identical, 4 differ only by a `now`/`time` timestamp. It covered 401 on every
  session-gated shape (`/characters/a/b`, encoded slash, trailing slash), 404s, preflights (204), cached CORS hits
  (an immutable Cache API response passing through `cors()`), HEAD, and 304s, on real local data (`/currency/pairs`
  678 KB). The OAuth routes answer 503 `not_configured` locally on both, so the cookie path past that gate is the one
  thing unprobed; we use only unsigned `getCookie`/`setCookie`/`deleteCookie`.
- The probe was a scratch script (not kept). It is the closest thing to a route test the worker has
  ([worker-review](worker-review.md) #8); rebuild it the same way for the next hono major.
- Seen in passing, NOT hono and not shipped: `npm audit` in ui is back to 5 (3 high: `ws` under wrangler -> miniflare,
  no fixed wrangler yet; 2 moderate: minimatch 11, fixable). Dev tooling only; take it at the next `npm update` sweep.

**2026-12-13 upstream sweep** (lockfiles only, the PoE2 libs only; the general `npm update` was NOT run):
**tree-core 3.1.1 → 3.5.1** TAKEN: all additive per its CHANGELOG (class catalog, hub art, `shownNode`,
`searchNodes`, `arcOrbit`); we read no `orbit` off arcs. UI `check` green; `/passives/tree` screenshot identical to
live (still on 3.1.1), `/atlas/tree` clean. **pathofexile-dat 16.0.1 → 16.1.1** TAKEN after a tarball diff:
`dat/*` and `cli/bundle-loaders.js` byte-identical; only the CLI exporters (sprite lists fetched only when
referenced, a Turkish locale) and `analysis.wasm` moved, none on our path. Still open: hono 5 (now 5.0.2, so the
"after launch + a 5.0.x patch" hold has lapsed: re-run the route-table comparison before taking it); TS 7 still
blocked (Angular 22.3.3 peer `>=6.0 <6.1`). The scratch tarball-diff script is ~30 lines: fetch both `.tgz` from the
registry, `zlib.gunzipSync`, walk 512-byte tar headers, compare per file.

**tree-core 3.5.1 → 3.6.0 TAKEN (2026-12-14, lockfile only, `npm update @poe2-toolkit/tree-core`):** additive
per its CHANGELOG (`nameMarkup`/`statsMarkup`, variant-pick `flavourText`, exported `plainText`/`markedName`/
`markedStats`; `shownNode` carries the shown override's flavour and recipe). `scene/nodeSize.ts` changed only a
type (`classifyNode` takes `NodeKindFlags`), so no geometry moved and no screenshot was needed. Visible effect:
jewel sockets lose their raw `[Jewel]` brackets. UI `check` green. Workaround walk in
[app-side-upstream-fixes](app-side-upstream-fixes.md).

**tree-core 3.6.0 -> 3.8.1 -> 6.0.0 + tree-scene 6.0.0 TAKEN (2026-12-31):** first stepped to `3.8.1` (lockfile
only; `hideConnection` drops 19 stray lines, `migrateVariantChoices` wired in `share-link.ts`), then moved to
`6.0.0` + `@poe2-toolkit/tree-scene@6.0.0`. `4.0.0` split geometry (`buildScene`, `Scene`, `SpriteManifest`,
`Viewport`, `WorldRect`, `nodeAt`, `screenToWorld`) into `tree-scene` (6 UI files updated); `5.x` and `6.0.0`
had no breaking surface for us (`JewelInfo.baseType` and `grantedSkill` are unused). UI `check` green (147 UI +
147 worker + script tests); `/passives/tree` and `/atlas/tree` visually verified in Chrome (0 errors). Workaround
walk in [app-side-upstream-fixes](app-side-upstream-fixes.md).

**2027-01-02 sweep** (`ng update` for Angular 22.3.x + `angular-eslint` 22.9.1, which updates their `package.json`
floors; lockfile-only `npm update` for the rest in `exiledata-ui` and `dat-export`):
- **Angular 22.3.x + `angular-eslint` 22.9.1**: no migrations needed; `@angular/core`..`router` 22.3.4, `aria`/`cdk`
  22.3.6, `build`/`cli`/`ssr` 22.3.2.
- **`@poe2-toolkit/tree-core` & `tree-scene` 6.0.0 -> 6.2.1**: tarball-diffed; purely additive Atlas tree APIs plus
  an `arcOrbit` fallback in `connections.js` (we do not read `arc.orbit`). All four tree workarounds still needed.
- **`pixi.js` 8.23.0 -> 8.24.0**: both behavior fixes (ancestor `on<event>` property handlers firing once; `destroy()`
  cleaning owned `GraphicsContext`s) do not touch `tree-view.ts` (DOM listeners on `host`, no shared contexts).
  Prod build Pixi chunk is now **376.00 kB** of 380 kB `anyScript` warning budget (4 kB headroom). `/passives/tree`
  and `/atlas/tree` visually verified in headless Chrome (0 errors).
- **`minisearch` 7.2.0 -> 7.3.0**: two bugfixes only (discarded-doc scoring, prefix-view lookups).
- **`npm audit`**: minimatch 11 / `@isaacs/nonrecursive-glob-match` cleared in both repos (`dat-export` now 0).
  `exiledata-ui` is down to 3 high (`wrangler@4.177.0 -> miniflare@5.20261217.1 -> ws@8.23.1`, dev-tooling only).
- **`typescript` 7.1.2** still hard-blocked: `@angular/compiler-cli@22.3.4` and `@angular/build@22.3.2` still require
  `>=6.0 <6.1`; `typescript-eslint@8.79.0` still requires `<6.1.0`. `@types/node` stays `^24` in `dat-export`.
- Verification: `dat-export` `check` + tests pass; `exiledata-ui` `check` (147 UI + 147 worker + scripts) and full
  prod `build` (9,020 routes prerendered, `verify-build` clean) pass.

⚠️ **Don't verify a WebGL canvas with `gl.readPixels`.** Pixi renders without `preserveDrawingBuffer`,
so reading the default framebuffer after the frame is presented returns a blank buffer — my probe
reported `colours: 1, litPct: 0` for two trees that were rendering perfectly. Screenshot and look.

Related: [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [exiledata-ui-dev-server](exiledata-ui-dev-server.md), [pending-work](pending-work.md).

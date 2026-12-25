---
description: "Why exiledata-ui stays on ESLint + Prettier and did NOT move to oxc/oxlint/oxfmt (with the two conditions that would change that), plus TWO prettier traps: the .prettierrc `*.html` glob the experimental CLI silently gets wrong, and ⚠️ running `npx prettier <abs path>` from another repo's cwd, which uses printWidth 80 and PERMANENTLY explodes object literals."
type: project
updated: 2026-09-08
---

# Lint/format tooling speed

Tooling-speed pass on `exiledata-ui`, 2026-08-06. Lint+format in `npm run check` went **22.3s → 13.6s
cold / 3.7s warm**, no new dependencies. Three changes: one whole-repo `eslint .` (was three
processes), ESLint `--cache`, and prettier `--experimental-cli`.

## ⛔ oxc was evaluated and REJECTED — don't re-propose without checking these two gates

Checked live (oxlint 1.77.0, oxfmt 0.62.0). Both blockers are load-bearing *here* specifically:

1. **oxlint has no Angular template linting** — Angular is explicitly "no template linting yet" in
   oxc's own compatibility table. That's 54 `src/**/*.html` files under `templateRecommended` +
   `templateAccessibility` + 5 modern-idiom rules. The angular-eslint maintainer's position is that
   oxc parsing Angular-flavoured HTML is unlikely soon; a contributor got funded time in Mar 2026,
   nothing shipped. Angular *TS* rules can run via oxlint's `jsPlugins`, so the best case is
   oxlint-for-TS **plus** ESLint-for-templates — two linters, and you still pay the ESLint startup you
   were trying to delete.
2. **oxfmt has no Prettier-plugin support** → loses `prettier-plugin-tailwindcss` class sorting. In a
   Tailwind v4 repo with 54 class-dense templates that's a quality regression plus a one-time reflow
   diff across every template. It's also pre-1.0 and skips SCSS/CSS (LESS only), and keys Angular HTML
   off `*.component.html`, which is not this repo's naming (`*-page.html`).

**Revisit only when BOTH:** oxlint ships `@angular-eslint/template` support, AND oxfmt reaches 1.0
with Prettier-plugin support. They are prerequisites, not nice-to-haves.

## The real bottleneck was process startup, not linting

A fully-cached no-op `eslint` run still costs ~2.7s (loading eslint 10 + typescript-eslint +
angular-eslint + the flat config). `lint` was paying that **3×**, so collapsing `ng lint` +
`lint:worker` + `lint:scripts` into one `eslint .` was the single biggest win — bigger than caching.
The flat config already scopes by `files`, so one process covers all 284 files (206 ts, 54 html,
17 mjs, 7 js) and nothing was lost.

- **`--concurrency auto` is SLOWER here** — measured 9.4s → 10.0s. Don't add it.
- **`--cache-strategy content` costs nothing** (3.48s vs 3.42s warm = noise) and survives branch
  switches, which reset mtimes and would cold-start a `metadata` cache. Matches prettier's experimental
  cache, which is content-hashed too.
- Caches live in `node_modules/.cache/{eslint,prettier}/` — already gitignored; `npm ci` clears them.
- The whole-repo run newly covers 7 `.js` files nothing linted before, which is why `.wrangler/**` had
  to be added to the config `ignores` (`worker:dev` writes real `.js` bundles into `.wrangler/tmp/`).

## ⚠️ The `.prettierrc` glob trap (cost the most time to find)

Legacy prettier special-cases a slash-less `overrides.files` glob as a **basename** match; the
experimental CLI's globber does not. So `"files": "*.html"` matched every template under legacy and
**zero** under `--experimental-cli` — all 54 fell back to the `html` parser instead of `angular`, and
51 files came out silently reformatted (control-flow blocks lose their indentation). Fix is
`"**/*.html"`, correct under both. **This cannot be commented in place — `.prettierrc` is JSON**, which
is why it's recorded here.

## ⚠️⚠️ ALWAYS format via `npm --prefix C:/dev/exiledata-ui run format` — never `npx prettier <abs path>`

Found the hard way 2026-09-08. Prettier's config lookup here follows the **cwd**, not the file, so
running `npx --prefix C:/dev/exiledata-ui prettier --write C:/dev/exiledata-ui/scripts/x.mjs` from
another repo's directory finds NO `.prettierrc` and silently uses the **default printWidth 80** instead
of this repo's 120. `format:check` then still fails (the file is 80-wide, not 120-wide) and — the part
that actually hurts — **a second, correct 120-wide pass cannot undo it**: prettier preserves an object
literal's expansion whenever the source has a newline after `{`, so ~40 object literals stay exploded
forever. It turned a 20-line change into a 323-line diff. `npm --prefix … run <script>` sets cwd to the
prefix, so the repo scripts (`format`, `format:check`) are always safe; a bare `npx prettier` is not.
(`--prefix` on `npx` picks the binary, NOT the cwd.)
Hit again 2026-12-24 through `npm --prefix <ui> exec -- prettier <abs path>`: `exec` keeps the caller's cwd as well. It turned 484
added lines into 5,157. Way back: format, take HEAD's lines wherever a hunk differs only in whitespace or trailing commas, then prove
the code is unchanged by printing both versions with `objectWrap: 'collapse'` and comparing. Look at `git diff --stat` after formatting.

Other experimental-CLI deltas: caching is **on by default**, `--cache-strategy` was deleted (passing it
errors), `--config` renamed `--config-path`, parallel by default. Its cache reader treats a torn file as
a cold start, so lint-staged's concurrent glob groups sharing one cache file is safe.

`angular.json` still has its `lint` target, so `ng lint` works but now covers only `src/**` — it is no
longer what `npm run lint` runs.

Related: [dependency-upgrade-policy](dependency-upgrade-policy.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md), [exiledata-ui-dev-server](exiledata-ui-dev-server.md).

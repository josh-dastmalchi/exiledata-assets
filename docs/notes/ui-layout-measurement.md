---
description: "playwright-core is already installed in exiledata-ui — drive the running dev server to MEASURE layout (breakpoints, overflow, panel heights) instead of estimating from Tailwind classes. Includes the import + waitUntil gotchas."
type: reference
updated: 2026-12-11
---

# UI layout measurement

`exiledata-ui` has **`playwright-core`** in devDependencies (no `playwright`, no browser download). It
launches the system Chrome via `chromium.launch({ channel: 'chrome' })` (fall back to `'msedge'`), so
layout questions can be **measured against the running `ng serve`** rather than estimated from class
names. Use it whenever a breakpoint, an overflow, or a "does this fit" question comes up — estimating
text widths from Tailwind classes was how I nearly picked the wrong nav breakpoint.

Two gotchas that cost time:

- **Import it with `createRequire`, not a bare path.** A POSIX-style `/c/dev/...` specifier in an ESM
  `import` resolves to `C:\c\dev\...` and fails. This works:
  ```js
  import { createRequire } from 'node:module';
  const require = createRequire('file:///C:/dev/exiledata-ui/package.json');
  const { chromium } = require('playwright-core');
  ```
- **A bare `chromium.launch()` fails — there is no downloaded headless shell.** playwright-core wants
  `chromium_headless_shell-<rev>` (rev 1234 as of 2026-08-21; rev 1255 at playwright-core 1.65.2, 2026-12-11)
  and only a full **`chromium-1228`** build is on disk (still true 2026-12-11). Either use the documented `channel: 'chrome'`, or point at the build that IS there:
  `executablePath: 'C:/Users/redta/AppData/Local/ms-playwright/chromium-1228/chrome-win64/chrome.exe'`.
  For a WebGL page add `args: ['--use-gl=angle', '--use-angle=swiftshader', '--enable-unsafe-swiftshader']`
  so the tree canvases actually paint headless.
- **Never `waitUntil: 'networkidle'` against `ng serve`** — the HMR websocket never goes idle, so
  `page.goto` times out at 30 s every time. Use `'domcontentloaded'` + `waitForSelector` /
  `waitForFunction`, plus a short `waitForTimeout` to let fonts settle when measuring text width.

Write the probe to the scratchpad and run it with a bare `node` (leading token = allowlisted, see
[bash-permission-friction](bash-permission-friction.md)). Measure the *intrinsic* width of a nav with `scrollWidth`, then loop
`setViewportSize` over candidate widths and report the derived numbers — that turns a design argument
into a table.

⚠️ **Verify the CSS actually applied, don't just read the declared value.** Reading
`gridTemplateColumns` on a non-grid element returns `none`, which silently looks like "1 column";
`columnCount` reports the *declared* count even when the element renders differently. Confirm with
observed geometry — e.g. the number of distinct `getBoundingClientRect().left` values among the
children. That check is what caught the multi-column spill bug in `browse-shell.html`.

Related: [exiledata-ui-dev-server](exiledata-ui-dev-server.md) (the server this drives), [prefer-node-scripts](prefer-node-scripts.md),
[ui-container-grid-preference](ui-container-grid-preference.md).

---
description: "invoke npm/node with uppercase C:/ drive on Windows or vitest 4 errors \\\"reading 'config'\\\""
type: feedback
updated: 2026-09-04
---

# Windows drive casing / vitest

On this Windows box, invoke `npm`/`node`/`--prefix` paths with an **uppercase** drive letter
(`C:/dev/...`), not lowercase `c:/dev/...`.

A lowercase `c:/` makes Node/Vite resolve the same module under two differently-cased paths, so
`vitest` (v4) loads its runner twice — the runner set on one instance is invisible to the test file
loaded via the other. Every test then fails at the top-level `describe(...)` with
`TypeError: Cannot read properties of undefined (reading 'config')` (vitest issue #5251). It looks
like a version/config bug but is purely path casing — `npm --prefix C:/dev/exiledata-ui run test:worker`
passes, `c:/dev/...` fails identically across all files.

### ⚠️ It applies to `git -C` too — that is how it bites in practice (2026-09-04)

`git -C c:/dev/exiledata-ui push` FAILS the same way, and the failure is confusing because it is not
git that breaks: `.husky/pre-push` runs `npm run check`, which inherits the lowercase cwd, and vitest
fails exactly as above. So the push is rejected with a wall of worker-test failures in files you never
touched, while `npm --prefix C:/dev/exiledata-ui run check` passes immediately afterwards.

**The tell is in vitest's own header line:** `RUN v4.1.11 c:/dev/exiledata-ui/worker` (lowercase) on the
failing run vs `C:/dev/...` on the passing one. Check that before theorising.

Cost two rejected pushes on 2026-09-04, and I first mis-called it as a transient npx/cache race — a
"transient" that reproduces twice is not transient. **Use `git -C C:/dev/...` for every repo command**,
not just npm/node, and diff the drive casing between a passing and failing invocation before anything
else.

**Why:** cost ~30 min of false leads (pool/execArgv/vite-peer theories) during the exiledata build
consolidation before the real cause surfaced. **How to apply:** always uppercase the drive in Bash
tool commands; if a path-keyed tool misbehaves oddly, suspect casing first. Documented (binding) in
exiledata-assets/DEVELOPMENT.md gotchas. Related: [bash-permission-friction](bash-permission-friction.md), [local-dev-and-deploy](local-dev-and-deploy.md).

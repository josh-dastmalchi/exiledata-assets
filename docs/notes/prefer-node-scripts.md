---
description: "Write ad-hoc/tooling scripts in node/JS-TS, not python"
type: feedback
updated: 2026-12-11
---

# Prefer node scripts

When writing scripts (one-offs, tooling, data processing), prefer **node/JS/TS over python**.

**Why:** The user asked for this directly (2026-07-02). It also matches the repos' existing convention — all extraction/build tooling is node (`.ts`/`.mjs`), system node is v24, and node/npm are on the Bash allowlist so bare invocations don't prompt.

**How to apply:** Reach for `node -e`, a `.mjs`/`.ts` script, or an npm script rather than a `.py` file, even for quick data inspection. See [exiledata-extraction-tooling](exiledata-extraction-tooling.md) and [bash-permission-friction](bash-permission-friction.md).

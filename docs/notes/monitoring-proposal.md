---
description: "BACKLOGGED 2026-11-13 by the user ('keep this in mind but backlog it'): monitoring design for exiledata = /api/health (per-job freshness + deployed commit, 503 when stale) + one GitHub Action (deploy check on push, freshness check on a schedule). Open decision: GitHub failure emails vs a Discord/Slack webhook."
type: project
updated: 2026-12-11
---

# Monitoring proposal

Proposed 2026-11-13 after the missed deploy (ui `aa57caf` never got a Workers Builds run; see
[pricing-review-2026-11-13](pricing-review-2026-11-13.md)). User reviewed it and BACKLOGGED it; don't rebuild the design from scratch, start here.

**State today:** only `/api/valuation/status` (index.ts ~L894) exists, poe2scout harvest only. (Update 2026-12-11: still
true, nothing here is built. An `/api/health` route already exists (`worker/src/index.ts:98`, since 2026-07-05) but only
returns `ok`/`configured`/`time`, so design item 1 extends it rather than adding it.) cx ingest, cx-daily
rollup, flips `board_cache`, news ingest fail into `console.error` only (worker review #9, [worker-review](worker-review.md)).
Nothing records which commit is live. No `.github/` in exiledata-ui; repo is PRIVATE (Actions minutes count:
2000/month free).

**Design:**
1. `/api/health` (worker): per job last success, age, ok/stale vs its cadence (poe2scout ~hourly, cx newest hour,
   cx_daily, flips board age, news). HTTP 503 if any stale. Deployed commit baked at build (Workers Builds env,
   e.g. WORKERS_CI_COMMIT_SHA; verify the name). Also fix review #9's `getHarvestState` `SELECT *` + 200-char
   upstream body in `last_error`.
2. GitHub Action on push to main: poll `/api/health` until the live commit == pushed sha, fail after ~15 min.
   Catches no-build (the 2026-11-13 case), failed build, failed deploy. No secrets (public endpoint).
3. Same workflow on a schedule: GET `/api/health`, fail on non-200. Runs OUTSIDE Cloudflare, so it also catches the
   whole worker being down (the 2026-07-06 clobber outage, [retired-worker-disarmed](retired-worker-disarmed.md)). Hourly ~720 min/month;
   every 3 h ~240.
4. Optional: SessionStart hook one-liner, like `patch:status`.

**Rejected:** external uptime service (another account, overlaps 3); worker-sent email (can't report its own outage,
needs Email Routing).

**Open decision for the user:** alert channel = GitHub's failed-workflow email, or a Discord/Slack webhook (secret).

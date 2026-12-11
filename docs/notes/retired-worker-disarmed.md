---
description: "/c/dev/exiledata-worker is RETIRED and was still one command from clobbering production — same worker name, no [assets], same D1/R2/Workflow/cron. Disarmed 2026-07-31 (local commit 788068d, unpushed): renamed the worker, deploy + db:migrate:remote refuse, workflows/cron commented out."
type: project
updated: 2026-07-31
---

# Retired worker disarmed

Three documents (CLAUDE.md, DEVELOPMENT.md, a memory) all said "never deploy this" and it was deployed
anyway, taking the whole site down on 2026-07-06. **Documentation is not a guard.** Made mechanical
2026-07-31 — local commit `788068d`, deliberately NOT pushed (a retired repo doesn't need it; the config
is now inert either way).

## The outage signature — recognise it fast

The old config declared `name = "exiledata-worker"` (the SAME name as production) with **no `[assets]`
block**. Deploying it replaced the live worker with an API-only one, so every non-`/api` request fell
through to Hono and the whole site 404'd as `{"error":"not_found"}` **while `/api` kept answering**. That
reads like a routing bug rather than a bad deploy, which is what made it expensive. Recovery: push
`exiledata-ui` (Workers Build redeploys the consolidated worker, ~2min).

## It was worse than "one command away"

It also still pointed at the **same D1 `database_id`, same R2 bucket, same account-scoped Workflow name
(`valuation-harvest` — two scripts cannot both own it), and same hourly cron** as production. And the repo
has a live GitHub remote sitting commits ahead, so a `git push` could have triggered a build too, not just
`npm run deploy`.

## Four layers, each covering a different trigger

- **Worker renamed** to `exiledata-worker-retired-do-not-deploy` — the load-bearing one, because it covers
  a deploy triggered ANY way, including a git-based Workers Build. Removing the npm script alone would not.
- **`npm run deploy` and `npm run db:migrate:remote` refuse** via `scripts/retired.mjs` (exit 1, explains
  why). The migration one matters as much: same `database_id`, so it would apply this repo's migration
  history to the LIVE database.
- **`[[workflows]]` and `[triggers]` commented out.** Nearly missed: renaming stops the clobber, but a
  *renamed* worker built from this repo would still have claimed the account-scoped Workflow name and
  started an hourly cron writing into production D1. Now an accidental build is inert and unrouted.
- **README + wrangler.toml headers** record the signature above.

Verified: `deploy` exits 1; `wrangler deploy --dry-run` still parses with no Workflow and no cron in its
binding list; the name no longer matches `exiledata-ui/wrangler.toml`.

**Nothing was lost.** Its 2 unpushed commits (valuation-snapshot cache + weak-ETag fixes) are already in
`exiledata-ui/worker/src/index.ts`, in a strictly better form — the live version also applies the
weak-ETag comparison on the cold path, which the retired one doesn't. Original commands recoverable from
git history if a genuine rollback ever needs them.

Related: [local-dev-and-deploy](local-dev-and-deploy.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md).

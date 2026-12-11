---
description: "How to pull Cloudflare hosting stats - which of the TWO tokens does what, and the free-plan retention windows that cap every query"
type: reference
updated: 2026-12-11
---

# Cloudflare observability

Hosting stats need **two** tokens, both in `C:/dev/exiledata-ui/.env`. Run everything as one
`node --env-file-if-exists=C:/dev/exiledata-ui/.env <script>` (leading token `node`, never prompts).

- `CLOUDFLARE_API_TOKEN` (`cfat_` = **account-owned**): worker invocations, D1, R2, Workflows,
  Pages, Workers Scripts, and the Workers Logs telemetry query
  (`POST /accounts/{id}/workers/observability/telemetry/query`). Verifies at
  `/accounts/{id}/tokens/verify`, **not** `/user/tokens/verify`.
- `CF_ANALYTICS_TOKEN` (`cfut_` = **user token**, added 2026-09-09): zone analytics only.

**Why two:** account-owned tokens cannot hold `com.cloudflare.api.account.zone.analytics.read`. That
group is absent from the account-token editor entirely, and Account Analytics: Read does NOT cover it.
The signature of the missing grant is GraphQL `viewer.zones` returning an **empty array** while
`viewer.accounts` works and REST `/zones/{id}` still succeeds. It is a missing permission group, not a
zone-resource scope, so do not go hunting in the Zone Resources selector. Zone analytics needs a user
token from My Profile > API Tokens (Zone > Analytics > Read).

**Free-plan retention caps every zone query:**
- `httpRequestsAdaptiveGroups` (paths, cache status, per-request dimensions): **8 days** of retention
  and a **1-day maximum range per query**. Loop day by day; a 7d range is rejected outright.
- `httpRequests1dGroups` (daily rollup: requests, uniques, pageViews, bytes, threats, status map):
  **30 days**, queryable in one call. Use this for trends, adaptive only for drill-down.

⭐ **Workers Builds (`/accounts/{id}/builds/*`) REJECTS the account-owned token outright** — 401 code 12006
"Invalid token" on EVERY builds endpoint, even with Workers CI Read+Edit ticked (verified 2026-09-25; the
token verifies `active`). The user token gets 403 code 12004 "Forbidden" = accepted, permission missing. So
build logs need **Workers CI: Read on the USER token** (`CF_ANALYTICS_TOKEN`). The user remembers "one token":
the user token lives under My Profile, not the account token list. Endpoints: worker tag from
`GET /workers/scripts` (`.tag`), then `/builds/workers/{tag}/builds`, logs at `/builds/builds/{uuid}/logs`
(scratchpad script `cf-builds.mjs` did this).
Still denied on both tokens: Billing,
and RUM (`/rum/site_info/list`). Cloudflare Web Analytics **is** live on the zone (`/cdn-cgi/rum`
takes ~340 beacon hits/day), so real-visitor data exists in the dashboard even though the API is shut.

**The ZONE is Free even though the user is "on a paid plan"** (that's the account/Workers plan; the
zone API reports `Free Website`, rechecked 2026-12-08). So adaptive groups refuse `botScore`,
`botManagementDecision`, `ja3Hash`/`ja4`, `clientASNDescription`/`clientAsn`, `clientRequestReferer`.
They DO allow `clientIP`, `verifiedBotCategory`, `userAgentBrowser`, `clientDeviceType`,
`securityAction`. Bot-vs-human method that works without a bot score (2026-12-08): group by IP+UA,
then a browser-UA client is human if it sent a `/cdn-cgi/rum` beacon or loaded `assets.` images. The
tell for disguised crawlers is a Chrome major well behind current stable (Googlebot's UA shows
current stable) on thousands of IPs at ~1.5 pages each, with no beacon and no images. Result then:
~85% of requests bots, ~9-15% human.

⚠️ **`504`s on `/api/*` in zone analytics are usually NOT errors** (2026-12-10, during a Reddit spike):
the worker's `caches.default` lookups appear as their own zone rows with `requestSource:
"edgeWorkerCacheAPI"`, where a cache MISS logs as `504` and a `cache.put` as `204`. They made /api look
20-33% failing while every visitor got a 200. Always filter `requestSource: "eyeball"` before reading
error rates. Also: the free zone refuses `edgeTimeToFirstByteMs` and every latency field/quantile, so
use the account token's `workersInvocationsAdaptive` (cpuTime/wallTime are MICROseconds; cron-driven
work dominates wall p99) for latency. The site itself never invokes the worker (`run_worker_first` is
only `/api/*`), so worker request counts are /api + cron only.

Zone id for exiledata.com: `8d23554d6d7363994a95c3b50a8f47fb`. See [local-dev-and-deploy](local-dev-and-deploy.md).

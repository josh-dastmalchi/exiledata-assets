---
description: "SETTLED and EXECUTED: dynamic backend = Cloudflare Worker + D1 + R2 + Cron, not the .NET/Azure API (exiledata-api, built but never deployed). The one piece still UNBUILT is GGG OAuth / user filter upload, blocked on developer-API creds."
type: project
updated: 2026-12-11
---

# Backend hosting direction

Decided provisionally 2026-07-01, **executed and now the live architecture** — see [local-dev-and-deploy](local-dev-and-deploy.md)
for the shipped stack. This file exists for the DECISION and its revisit trigger, not for status.

**The decision:** dynamic features run on **one Cloudflare Worker + D1 + R2 + Cron Triggers**, not on
`exiledata-api` (the .NET 10 / SQL Server / DDD+CQRS backend that is built but was never deployed and whose
one finished slice, catalog reads, is superseded by the static prerender). Light path ≈ $0–5/mo and
near-zero ops; the heavy path (Azure Container Apps + Azure SQL) ≈ $15–50/mo and is only justified by wanting
server-authoritative C# filter compilation.

**Storage split (still the rule):** app data (saved filters, currency time-series) → D1, permanent and
updatable. **Historic patch catalogs → static versioned JSON**, with the `exiledata-extraction` git repo as
the durable archive. Patch history is not a database concern.

**Revisit trigger:** server-authoritative filter compilation or heavy cross-patch analytics becoming a hard
requirement. Then reconsider the Azure design — see `exiledata-api`'s PRODUCT.md / CODESTRUCTURE.md.

### Still UNBUILT — the user-account half

GGG **developer API access was never granted**, so none of this exists: login, per-user saved filters,
upload to the account's item filters. Design if it is ever unblocked: confidential client,
authorization-code + PKCE, scope `account:item_filter`, redirect `https://exiledata.com/api/auth/poe/callback`,
mounted same-origin at `/api/*` (never an `api.` subdomain — same-origin means no CORS and a first-party
cookie). `service:cxapi` (currency) is confidential-only + client_credentials. Secrets go in Worker secrets
or a gitignored `.env`, never into a session.

⚠️ **The Phase-0 code for this lives in `/c/dev/exiledata-worker`, which is RETIRED AND DANGEROUS** — do not
deploy it, do not treat it as the live worker. See [retired-worker-disarmed](retired-worker-disarmed.md). Worker code now lives in
`exiledata-ui/worker/`.
Update 2026-12-11: that Phase-0 code was carried into the live worker at the consolidation: `/auth/poe/login`,
`/auth/poe/callback`, `/me`, `/characters`, `/filters` (GGG proxy) are in `exiledata-ui/worker/src/index.ts`,
inert behind `isConfigured()` until the four secrets exist. What is still missing is the credentials and any UI.

⚠️ The currency work that grew out of this shipped as `/market`, NOT as the `/exchange` section described in
the original plan — `features/exchange/` was folded into `features/valuation/` on 2026-08-05. See
[currency-arbitrage-feature](currency-arbitrage-feature.md). The one durable gotcha from that build: a CSR-shell `_redirects` destination
must be **extensionless** (`/index.csr`, not `/index.csr.html`) or Pages canonicalises the `.html` into a 308
and the Angular router fails with "Cannot match any routes: index.csr".

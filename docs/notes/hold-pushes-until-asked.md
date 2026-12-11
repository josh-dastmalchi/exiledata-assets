---
description: "Don't commit/push during iteration — a push to exiledata-ui main deploys live; wait for explicit go. And once pushed, DON'T poll/watch the deploy."
type: feedback
updated: 2026-07-29
---

# Hold pushes until asked

During a multi-step UI refinement, do NOT commit or push after each change. Keep editing and
verifying locally, and only commit/push when the user explicitly says to.

**Why:** a push to `exiledata-ui` `main` triggers a live Cloudflare deploy (outward-facing, hard to
reverse). The user pushed back after I treated one "commit and ship what we have, then we'll iterate"
as standing permission to push every subsequent refinement — it wasn't. Approval for one ship does
not extend to the next.

**How to apply:** a single "commit and ship" authorizes THAT snapshot only. For the refinement round
that follows, batch the edits locally and ask before pushing (working directly on `main` is fine —
the user doesn't want a branch, just hold the push). See [local-dev-and-deploy](local-dev-and-deploy.md).

## Once pushed, do NOT watch the deploy

**Push and move on.** Don't poll `exiledata.com` (or a Pages URL) waiting for the build to land, and
don't report a deploy as verified-live. The user has said this twice — "we can continue while that
poll runs, we don't need to block on deploys" and then, more plainly, **"we don't need to watch the
deployments."** A Workers Builds deploy took ~5.5 minutes of pure polling on 2026-07-29; that is
wasted turns for something the user can see themselves.

**Verify BEFORE the push instead** — `npm run build` (prerender) plus the local dev server is the
real check, and it is the check that can actually fail usefully. After `git push`, say what shipped
and stop. Exception: a *deploy command I ran myself* (e.g. `npm --prefix …exiledata-assets run
deploy`) whose own output reports success/failure — read that output, but still don't poll the zone
afterwards.

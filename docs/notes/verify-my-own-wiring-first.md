---
description: "When the user says they can't see a change, check what I actually wired and WHERE before blaming their browser, a stale bundle, or caching — twice now it was my own mistake"
type: feedback
updated: 2026-12-11
---

# Verify my own wiring first

When the user reports they can't see a change I just made, **check my own work first** — specifically
*where* I put the thing, not just whether the code compiles.

**Why:** on 2026-07-30 the user couldn't find the new `/campaign` page. I attributed it to a stale
browser bundle and suggested a hard reload. They opened an incognito window, it still wasn't there, and
told me plainly: *"you keep failing to deploy changes locally. then you blame my browser. but it is
you."* The actual cause was mine — I had put the Campaign link **inside the Guide dropdown** instead of
making it a top-level nav item, so it genuinely was not where they were looking. The page rendered
fine; the navigation was wrong. Reaching for a caching explanation cost them a round trip and put the
blame on their setup.

**It happened again the same day, one layer down.** The user reported rows on `/quests` flashing in and
disappearing. I diagnosed it as a `toSignal(..., { initialValue })` hydration mismatch, rewrote
`CampaignService` and four pages, and said **"Found it and fixed it."** It wasn't the cause — the real one
was a stale dev-server module graph still serving a component I had DELETED
([exiledata-ui-dev-server](exiledata-ui-dev-server.md)). The user had to come back a second time with the actual DOM, which named
it instantly (empty `<app-quest-card>` hosts — markup the server no longer emits).

**The lesson isn't "the rewrite was wasted"** (it was a genuine latent inconsistency and is better now).
It's that **"found it and fixed it" requires having OBSERVED the fix work.** I could not see the browser,
so the honest claim was "here is the one structural difference I can measure; try it." Verified-by-reasoning
is not verified.

**How to apply:**

1. **Verify placement, not just existence.** "The page returns 200 and the HTML contains the text" does
   not mean a user can *find* it. Check the nav/route/menu level I actually used against where a user
   would look. For the site nav (now `NAV_MENUS` in `ui/site-nav.ts`, was `navMenus` in `browse-shell.ts`),
   a top-level item is its own menu entry — an `entries[]` item is a dropdown child, two levels down.
2. **Never open with "it's your browser / stale cache."** If I genuinely suspect staleness, prove it
   myself by fetching the running server and diffing against the source, then say what I found.
3. Real staleness has one specific known cause here, worth checking before speculating: editing
   bootstrap/startup config (`app.config*.ts`, `app.routes.server.ts`, `angular.json`, `package.json`, …)
   requires a **full `ng serve` restart**; `npm run dev:status` names the file (prints RESTART NEEDED).
   Component, template and `app.routes.ts` edits are picked up live (the old routes-need-a-restart rule was
   retired 2026-09-05). See [exiledata-ui-dev-server](exiledata-ui-dev-server.md) and the DEVELOPMENT.md table.
4. When it turns out to be mine, say so in one sentence and fix it. Don't dwell.
5. **Ask for the DOM early.** One paste of the rendered element ended a long investigation in seconds,
   because it contained markup the server provably no longer emits. When a symptom is visual and I can't
   see it, the rendered DOM is the cheapest decisive evidence there is — ask before theorising.
6. **Never write off an IDE diagnostic as "transient".** 2026-07-30: I put backticks inside an HTML comment
   in an Angular inline `template:` — which is a JS **template literal**, so the backticks TERMINATED the
   string. The PostToolUse hook reported `@Component argument must be an object literal` immediately; I
   decided it was a mid-edit parse artifact and moved on, and it cost a failed `ng serve` build plus a
   restart to clear the cascading `NG2012 … must be standalone` errors it produced in every importer.
   The diagnostics arrive AFTER the write, on the final file — they are not a race. Read them.
   (Corollary: in an inline template, no backticks and no `${` — write "display:contents", not the
   backticked form.)
7. **A diagnostic that reports "absent" can itself be the bug.** My first check claimed the hydration
   payload was missing from the page; the keys were just `/`-escaped and my string match missed them.
   Sanity-check a negative against a case known to WORK (the bestiary page) before believing it.

See [campaign-quests-feature](campaign-quests-feature.md) for the change this happened on.

---
description: "Never publish Artifacts; put visual demos in the app as a temp page under exiledata-ui/public/"
type: feedback
updated: 2026-12-11
---

# No artifacts, ever

Never use the Artifact tool. Not for palette studies, not for mockups, not for reports, not ever.

**Why:** the user works in the live app and wants visual work reviewed there, in the real
environment, not on a separate hosted page. Publishing to claude.ai also puts the work somewhere
they did not ask for it to go. They stated the rule twice, unprompted and absolutely ("never make
artifacts, ever").

**How to apply:** when a visual needs showing, add a **temporary page to the site** instead. The
lightest form is a standalone `.html` in `c:\dev\exiledata-ui\public\` — `ng serve` serves that
folder at root, so it needs no route in `app.routes.ts`, no component and no build config. ⚠️ A NEW
`.html` at the root of `public/` needs an `ng serve` restart before it serves (seen 2026-12-10; the
DEVELOPMENT.md table), so restart after creating it; see [exiledata-ui-dev-server](exiledata-ui-dev-server.md). Reference the self-hosted fonts
directly (`/InterVariable.woff2`, `/fontin-smallcaps-webfont.woff2`) rather than inlining them.
Then start the servers myself and give the user the URL.

⚠️ Anything in `public/` is copied into the build output and **would ship on deploy**, so say so when
handing the page over and remove it before committing. This is enforced, not just advice:
`npm run build`'s postbuild `scripts/verify-build.mjs` **rejects the build** if any prerendered page
references `localhost` or `REPLACE_ME`, which is exactly what a temp preview page contains. Park it
in the scratchpad rather than deleting it, so it can be restored with one copy if the user wants to
compare again. See [theme-ground-and-chrome](theme-ground-and-chrome.md).

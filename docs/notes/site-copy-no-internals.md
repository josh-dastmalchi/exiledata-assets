---
description: "Site text says what the player cares about, never how we got the data (trade crawl, harvest, dat, extraction, reveal sources). Applies to labels, headings, tooltips, empty states."
type: feedback
updated: 2026-12-11
---

# Site copy never names our data pipeline

User, 2026-12-11, after I proposed "Awaiting trade data" as the homepage group label for 1.0 uniques with
no page yet: *"never write our internal mechanisms of how we got data into the site's text. write what a
user cares about."* They chose **"Unrevealed"**, then dropped the group entirely: the dat's unique stash
category places each such unique under its item type, so no special label was needed at all.

**Why:** a player doesn't know or care that unique mods come from a trade crawl, that tables are
extracted, or that a reveal was hand-typed. Pipeline words read as jargon at best and as a broken site at
worst. The label should say what the thing IS to a player (unrevealed, new, changed, not yet in the game).

**How to apply:**
- Applies to every rendered string: headings, group labels, badges, tooltips, empty states, page blurbs,
  and any text copy-catalog bakes into the served data.
- Banned in site text: trade / crawl / harvest / scrape, dat / table / extraction / resolver, "game files",
  "data source", reveal *sources*, build numbers. Say instead what it means for the item or page.
- Code comments, console output and these notes are developer-facing and may say anything.
- Goes with [no-site-disclaimers](no-site-disclaimers.md): when data is incomplete, gate it out or name it
  plainly for the player rather than explain why.

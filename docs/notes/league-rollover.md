---
description: "What a NEW LEAGUE breaks that an ordinary patch doesn't — the pricing poller's league pick, the empty-economy window, the homepage anchor, and POE_LEAGUE. First done 2026-09-04 for 0.5.5 Forbidden Rites. ⭐ Includes why the cx league filter RELAXES when poe2scout is down (an outage and a launch are correlated) — don't tighten it back."
type: project
updated: 2026-12-11
---

# League rollover

A league launch is not just a bigger patch — four things break that a hotfix never touches. First
handled 2026-09-04 for **0.5.5 "Forbidden Rites"** (build 4.5.5.1 / 4.5.5.1.2, Steam manifest
1226447983491591063). Also see [dat-schema-drift](dat-schema-drift.md) for the schema side, which was the real blocker.

### 1. ⚠️ `IsCurrent` is NOT unique on poe2scout
At the 0.5.5 launch **four** leagues were flagged current at once: Forbidden Rites, HC Forbidden Rites,
**and both Runes of Aldur variants** (the previous league keeps running). The old
`leagues.find(l => l.IsCurrent)` picked correctly only because poe2scout happens to sort newest-first —
a reorder would have silently priced the whole site against a hardcore or last-season economy. Now
`pickCurrentLeague()` takes the first **softcore** current league, with tests for the exact launch-day
payload. Same list also drives `currencyExchange.ts`'s public-league filter.

### 1a. ⚠️ ...and it can be ZERO: the fallback then picks the OLDEST listed league
Seen 2026-12-11 (1.0 launch day): the 0.5.x leagues ended ~2026-12-07 and poe2scout flagged **no** league
current and did not list the 1.0 league at all. `pickCurrentLeague` then falls to `leagues[0]`, which in
poe2scout's order is **Runes of Aldur**, so /market (valuation snapshot AND `cx_leagues.is_primary`) priced
and labelled the long-dead league. Second effect: the cx allowlist is poe2scout's list, so once 1.0
trading opens its CX rows are FILTERED OUT (and the R2 archive is written filtered) until poe2scout adds
the league. Check `https://api.poe2scout.com/poe2/Leagues` and `/api/currency/leagues` at every launch.
**FIXED same day (ui `8d70684`, pushed, with the flips gate below):** `pickCurrentLeague` returns null when nothing is current; the cx harvest then
runs `no_current` mode (pattern-only filter, primary = `pickNewestCxLeague`, the newest softcore league by
first day/hour in `cx_leagues`, so it self-heals a polluted `is_primary` and flips to the new league on its
first stored hour); `discoverHarvest` falls back to `cx_leagues.is_primary` and publishes an EMPTY snapshot
for a league poe2scout doesn't list (it 400s "Invalid league."). The rederive Workflow no longer writes
`is_primary = 0` everywhere when nothing is current. Table in `worker/README.md` ("When poe2scout is down").

**Market audit the same day, between leagues (all leagues ended 2026-12-07 ~22:00 UTC):**
- Zero `provenance: exchange` rows in the snapshot is EXPECTED for an ended league: `loadExchangeValues`
  drops exchange values once the league's newest hour is >6h old, so poe2scout's frozen last prices stand.
  Runes of Aldur's are junk (Chaos 137 ex on 4 listings); Forbidden Rites' are sane.
- FIXED same day: `buildFlipsBoard` served the league's newest stored hour WHATEVER ITS AGE (and the UI never
  shows the hour), so an ended league or a stalled ingest showed days-old flips as live. Now empty past
  `EXCHANGE_VALUE_MAX_STALENESS_SEC` (6h), with NO ETag (sharing the hour's ETag would 304 to the old board).
  The `board_cache` row is still served as-is, which is fine only because the cron rebuilds it every tick.
- Launch gap: /market shows the league-start notice until poe2scout LISTS the new league, even though the
  GGG exchange has its data from the first hour (flips need poe2scout's canonical prices too).
- Checked and fine: history endpoint, outlook (no hubs past ~day 40 = hidden by design; `pending` day 0),
  category page, the Workflow's empty-category path.

### 1b. ⭐ poe2scout being DOWN and a league LAUNCHING are correlated, so the cx filter relaxes
Added 2026-09-08 (ui `77ac86e`). Point 2 below is the evidence: poe2scout served nothing for the first
hours of Forbidden Rites. So the cx ingest must not treat its league list as a hard dependency — its
actual data source is GGG's CDN, and poe2scout only supplies the public-league allowlist plus the
default league. `resolveLeagueContext` now falls back to `cx_leagues` (which every prior tick wrote)
and **drops the filter to the payload's own `(PL…)` private-league code**, admitting leagues poe2scout
never listed. ⚠️ **Don't "fix" that back to a strict stale allowlist**: the archive is written FILTERED,
so a league launching during an outage would be dropped from R2 too — unrecoverable, not just missing
from D1. A stray private league without its code is a few junk rows a DELETE fixes. Flags are not
written on that path (COALESCE keeps the last known `is_current`/`is_primary`), and the harvest result
carries `leagueSource` so the `[cx]` log says which mode ran. Full table in `worker/README.md`.

### 2. The economy starts EMPTY, and that blanks the site
poe2scout served **no item categories at all** for Forbidden Rites for the first hours, so the harvest
published a 0-item snapshot that overwrote the previous league's — killing /market, /market/:category
and the filter generator's price tiers simultaneously. Two fixes:
- **Anti-clobber in `finalizeHarvest`**: a zero-row harvest never overwrites a populated artifact **of
  the same league** (checked via `head()` on a new `count` in customMetadata). Scoped to the same league
  deliberately — a league flip legitimately starts at zero and must still publish. D1 meta/harvest_state
  are written either way, so `/valuation/status` still reflects what ran.
- **`LeagueStartNotice`** (`features/valuation/`) on /market, /market/:category and /filter — "this
  league has just started", gated on the snapshot having actually LOADED and being empty, so neither the
  prerender nor the in-flight moment claims it.

### 3. ⭐ A LEAGUE IS NOT A MAJOR VERSION
The homepage "New Since" widget anchored on the last clean `X.Y.0`. Forbidden Rites is a full event
league shipped as **0.5.5**, a point release — so the widget would have kept advertising the PREVIOUS
league and rolled up none of the new content. `copy-catalog.mjs` now anchors on a curated
`LEAGUE_LAUNCHES` map (`0.5.0` Runes of Aldur, `0.5.5` Forbidden Rites), falling back to the old
heuristic with a warning. **Adding the new league there is the one manual step each launch.**
Update 2026-12-11: a missing entry for a MAJOR version (`1.0`, `1.0.0`) now FAILS the build instead of
warning (ui `1ecc4e6`); a major is always treated as a launch. The ordered launch checklist is now
`exiledata-extraction/LEAGUE-LAUNCH.md` (ext `1cf02d1`), whose step 6 covers this entry.
Two follow-ons that were only visible after fixing it:
- The title said "Patch 0.5" for a 0.5.5 anchor; it now keeps the full version unless it ends in `.0`.
- Forbidden Rites added **no gems, uniques or ascendancies at all**, so the roll-up rendered an EMPTY
  titled panel. `Base Items` is now a featured section (capped at 24 names, true count in the heading),
  and the component renders nothing when no featured section has content.

### 4. `POE_LEAGUE` in `dat-export/.env`
Points the unique trade crawl at a league. Update it — but note `sync:ui`'s `[staleness]` line correctly
said **no re-crawl needed** for 0.5.5 (the dat added/removed no uniques, and mods don't vary by league).
A league change alone is NOT a reason to spend 2–3h re-crawling; only changed availability is.

### 5. ⚠️ The patch NOTES needed a parser fix — I wrongly reported they needed none
`/api/patch` and `/api/news` are live scrapes of the forum LISTING and the news feed, and both picked up
0.5.5 and the Forbidden Rites videos on their own. I took that as "league notes: no work needed" and
said so. **That was wrong, and it was the one user-visible defect of the whole rollover:** the thread
BODY parser only knew the ordinary post layout, and a league launch is posted as a `newsPost`, so
`/notes/0.5.5` rendered the first forum REPLY — "nice!" — as the entire patch notes. Full account and
the fix in [patch-notes-feature](patch-notes-feature.md).

**Carry this forward:** at a league launch the notes pipeline has TWO halves with different failure
modes — the feeds (listing/news, self-updating) and the thread-body parse (`npm run notes`). Checking
the feeds says nothing about the bodies. **Open `/notes/<new version>` and read it** before calling
notes done; a content update should be hundreds of bullets across ~10 sections, never a handful.

### 6. The new league's currency needs a currency VIEW (found 2026-12-14, 1.0 Conquerors)
The game puts most mechanic currency in the plain Currency stash tab, so a new league's currency lands
under **General Currency** with no error. `copy-catalog.mjs` now groups a General-tab base by its currency
EXCHANGE category (`EXCHANGE_VIEW` -> `currencyView`), and warns `General currency includes exchange
category(s) with no view` when a category isn't mapped. At a launch: if that warning names the league, add it
to `EXCHANGE_VIEW` + `CURRENCY_ORDER` + an `itemRoute` in `app.routes.ts`, and 301 the moved
`/items/currency/<slug>` pages in `public/_redirects` (diff the currency slices before/after for the list).

### Things that genuinely needed NO work
No hardcoded league name anywhere in the UI — the league is displayed from the snapshot throughout.

### ✅ Sacred Bloom / Viridian Wildwood — CLOSED 2026-09-04
`Sacred Bloom` had no detail page: it and `Simulacrum` are the only two `AtlasCurrency` bases, and that
class has no browsable item view. `resolve-ritual.ts` now emits a `wildwood` block and /ritual renders a
Viridian Wildwood section — the item (effect + directions + flavour), the atlas content line with a link
to `/atlas/content`, and the `WildwoodWisp` keyword (the feature's only published number: 30% increased
Tribute within 3 metres). Three sources, none of which alone says what the mechanic is.

⚠️ **This is deliberately ONE item, not the Ritual item roster coming back** — that was cut by the user
on 2026-08-06 and stays cut. The justification is specifically "it has nowhere else to live", and the
model's doc comment says so, because the obvious "fix" (add a currency view for a 2-item class) is the
wrong one. `item.route` is expected to be ABSENT.

---
description: "Pre-release reveals (SHIPPED 2026-09-23, ui a60da12): hand-authored exiledata-ui/reveals/reveals.json merged by copy-catalog into the real outputs so revealed uniques/ascendancies/mechanics render like extracted data. Auto-retires when gameVersion reaches `patch`."
type: project
updated: 2027-01-01
---

# Pre-release reveals

Built and pushed 2026-09-23 (ui `a60da12`) for the PoE2 1.0 pre-launch reveals; shipped with an EMPTY
reveals.json, so /reveals shows its empty state until the first entry lands.

- **Source:** `exiledata-ui/reveals/reveals.json` (schema in its `_readme`). Read with `fs`, NOT `read()`, so
  `sync:ui` never touches it. Images go in exiledata-assets `Reveals/<patch>/*.webp` (so assets deploy first).
- **Uniques:** new ones are injected into `uniqueList`/`uniqueMods` BEFORE the roster collapse, so they get
  the full unique path (slice, detail page, prerender, search, tips, /uniques grid). A name already in the
  game data WITH MODS = CHANGED (a mod-less datamined row = NEW; its live row is reused, not duplicated,
  and stays unflagged so the filter is unaffected; family-root check uses live names only; a changed
  reveal on a different baseType ships that base's stat block as `revealed.base`): live entry kept, `revealed.mods` built with the same `toItemMods`/`parseWeaponMods`,
  rendered side by side (the detail body is `@defer (hydrate never)`, so no toggle is possible).
  Revealed rows are EXCLUDED from filter-catalog + valuation-art (a revealed glove would flip the live
  "shared drop base" flag).
- **Ascendancies:** changed = live tree kept + a revealed-changes panel (changed/new/removed by node
  name); new = `RevealedAscendancyView` (image stands in for the tree; prerenders). Classes sidebar merges
  them from `RevealsService`; `classes/:ascendancy` prerender reads reveals.json too.
- **Mechanics:** `/reveals/:slug` (SectionShell + MechanicOverview); hub at `/reveals`; nav "Upcoming Reveals".
- **Retirement:** `versionBefore(provenance.gameVersion, reveals.patch)` false = nothing applies and
  copy-catalog prints a revealed-vs-shipped verdict per unique. Verified by setting patch to 0.5.5.
- **Known gap:** hand-typed lines have no keyword underlines (that markup comes from the trade crawl).

- **2026-11-10 (uncommitted at time of writing): SCRAPED half + skills/bases.** `node scripts/scrape-reveals.mjs [url]`
  drives Edge over GGG announcement pages (client-rendered; a plain fetch gets only <title>) and reads every hover
  popup STRUCTURALLY into reveals/scraped/<page>.json; GGG's markup tags keywords with OUR KeywordPopups ids, so
  links come free (unknown ids like Stealth are dropped to text). Art -> exiledata-assets Reveals/<patch>/. Logic in
  scripts/reveals-lib.mjs (+tests). Hand reveals.json wins by name; gained `skills[]` (screenshot gems, compact
  shape), `bases[]`, `pages`. Hub renders skills/supports/currency/example rares via RevealPopup; ascendancy pages
  list `skillsFor(name)`. Homepage panel now lists ANNOUNCED ascendancies over the files' placeholders.
  ⚠️ Example items on the page can be RARES (new bases), not uniques. Revealed uniques use 1.0 BASE numbers
  (`revealedBaseStats`: hand bases[] first, then popup fields NO mod touches; popups show FINAL values; a unique's
  requirements are its own, never the base's). Base pages keep live numbers. A class with announced NEW
  ascendancies drops the files' placeholder ascendancies (Duelist: Deathmarked/Gladiator/Champion hidden).

- **2026-11-10 (later; SHIPPED AND PUSHED as ui `e315746`): LAYOUT CHANGED, supersedes the paths above.**
  `reveals/reveals.json` is now ONLY patch settings. Hand entries live in `reveals/sources/<source>.json`
  (header `revealedAt` required, `source`, `note`; entries inherit them). A hand entry with a scraped
  entry's name PATCHES it per field (`overlaySkill`/`overlayUnique`), no longer replaces it (that had
  cost Cyclone its icon/art/source). Shapes are `reveals/*.schema.json` (editor autocomplete) and
  copy-catalog FAILS on a schema error via `schemaErrors` (own subset interpreter, no ajv). `pages` map
  is gone: a scraped file keeps its own `revealedAt` across re-scrapes. Doc: `reveals/README.md`.
  The 1.0 reveal livestream was 2026-11-07 (user-confirmed); `sources/livestream.json` carries it.
  In the same commit: (a) RETIREMENT: once gameVersion reaches `patch`, copy-catalog
  writes `reveals/retirement-report.md` (uniques, skills at the revealed gem level, base numbers +
  implicits, ascendancy nodes; a single revealed roll inside the shipped range = unchanged), then
  `npm run reveals:retire` moves report + sources/ + scraped/ to `reveals/archive/<patch>/`. Dry-run it
  by setting `patch` to the current version (then restore and delete the report). (b) the scraper prints
  added/removed/changed since the last scrape and names hand patches the page caught up with; NOT run
  against the live page that day. (c) search.json carries revealed skills/supports/currency/bases
  (`route: '/reveals'` + `fragment`), kept OUT of `searchRecords` so the patch-notes/changelog linkers
  never link an unreleased name; RevealsPage scrolls to the fragment itself (no anchorScrolling).
  Deliberately NOT built: hover tips and side-by-side on live gem/base pages for revealed skills/bases.
  OPEN: `scraped/fullrelease.json` entries are dated 2026-11-10 (the SCRAPE date); asked the user
  whether the page went up with the stream on the 7th, no answer yet. If so, set that file's
  `revealedAt` (it survives re-scrapes). Known report noise: "50% reduced X" vs a shipped
  "(-25–25)% increased X" reads as two unmatched lines.

At the 1.0 launch `reveals.json` was `patch: "1.0"`, `releaseDate: "2026-12-11"`, plus
`unreleasedItemClasses` / `unreleasedActs`, and `sources/` also held `item-previews.json` and
`patch-notes-1.0.0.json` (the 1.0.0 notes' unique changes, ui `e3369b4`). Those reveals are retired:
`sources/` and `scraped/` now sit under `reveals/archive/1.0/` with the retirement report. Retirement is a
step of `exiledata-extraction/LEAGUE-LAUNCH.md` (read `reveals/retirement-report.md`, then
`npm run reveals:retire`); what it took is in [reveals-retirement-1-0](reveals-retirement-1-0.md).
⭐ Before retiring, read [reveals-retirement-1-0](reveals-retirement-1-0.md): the workarounds retirement
leaves behind, the issues hit, and the user's ask that the homepage keep its 1.0 panel's look after retirement.

**Why:** user wants reveals displayed "just like extracted data"; images only where data can't be faked.
**How to apply:** add reveals by editing the JSON only (a source file, or a patch entry for a scraped
one).

- **2026-11-12, user's call:** `RevealNote` ("Revealed for 1.0 / Announced by GGG on <date>... Read the
  announcement") was DELETED from every page as unhelpful. The same day the user also had removed the
  date chips on reveal badges, the per-card notes ("From the reveal livestream. At gem level 1."), and the
  big portrait on new-ascendancy pages (a duplicate of the page icon). Don't re-add any of them. What
  still marks revealed content: New/Changed badges, "Revealed changes for 1.0" / "Revealed skills"
  headings, the "Current" vs revealed split on changed uniques. 1.0's name is "Conquerors of Wraeclast"
  (`releaseName`), shown on the homepage panel and the /reveals heading.

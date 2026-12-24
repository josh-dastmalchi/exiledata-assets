---
description: "/notes official GGG patch notes ingest + entity-linking + coverage QA. ⚠️ 2026-09-04: GGG uses TWO post layouts — a CONTENT UPDATE is a newsPost row, and parsing only content-container read the first REPLY, so every league launch shipped as \\\"nice!\\\"/\\\"Bald5\\\". Fixed + regression-tested."
type: project
updated: 2026-12-24
---

# Patch-notes feature

Synthesize GGG's official PoE2 patch notes into ExileData. BUILT end-to-end 2026-07-23, UNPUSHED
(3 repos). (Update 2026-12-11: long since shipped and live; from 1.0.0 the notes also come from
pathofexile2.com, see [patch-notes-moved-to-poe2-site](patch-notes-moved-to-poe2-site.md).) Complements the bottom-up dat diff ([patch-diff-feature](patch-diff-feature.md)) — it does NOT replace it.

**Why two things at once:** (1) user-facing `/notes` = notes shown VERBATIM with entity names
auto-linked to our detail pages; (2) an internal QA oracle — read GGG's prose to check our
data-derived change detection caught the right set/amount.

**Key discovery:** we already scraped the patch-notes subforum (id 2212) in
`exiledata-ui/worker/src/feeds.ts` `parsePatchThreads` — but only the LISTING (version/title/date/url),
never thread bodies. This feature extends that to bodies.

## ⭐⭐ 2026-09-04 — GGG USES TWO POST LAYOUTS. Every league launch parsed to a forum REPLY.

**The single worst bug this project has shipped to users, and it was invisible for months.** An
ordinary patch-note thread wraps the OP in `<td class="content-container">`. A big **CONTENT UPDATE**
is posted as a NEWS ITEM instead — `<tr class="newsPost">` → `<td colspan="2">`, with **no
content-container on that row at all**. Anchoring only on content-container therefore skipped the whole
announcement and took the first `content-container` on the page, which belongs to the **first reply**.

So the site showed, as the complete patch notes for every league launch:

| thread | shipped as | actually |
| --- | --- | --- |
| 0.5.5 Forbidden Rites | **"nice!"** | 198 bullets / 10 sections |
| 0.5.0 | 8 stray bullets | 904 |
| 0.4.0 The Last of the Druids | "Bald5" | 854 |
| 0.3.0 The Third Edict | "first the worst" | 693 |
| 0.2.0 Dawn of the Hunt | "nice" | 820 |

Fix: anchor on whichever of the two post markers appears FIRST. Verified surgical — reparsed all 251
archived threads: **5 improved, 0 regressed, 246 byte-identical**. Total 3111 → 6577 bullets.

**Two more things the newsPost layout carries that are NOT note content**, both now stripped: an
embedded `<style>` block (tags are stripped downstream but their TEXT is not, so the CSS became the
first bullet), and the forum's own nav — a "Table of Contents" duplicating the headings below it, and a
"Return to top" link per section. ⚠️ **"Return to top" needs a PREFIX strip, not an exact match:** where
GGG appends a revision to the same post it runs into the next text with no `<br>` between
(`"Return to top Updates for 4/9/26"`), which an exact-match filter leaves embedded.

### How it stayed hidden — the process lesson, not the parsing one

- **`patchnotes.ts`'s only guard is `bulletCount === 0`.** "nice!" is one bullet, so it sailed through.
  A thread titled `*Patch Notes` that yields a handful of bullets and NO headings is the real smell.
- **I SAW IT AND MOVED ON.** Early in the 0.5.5 session I parsed the thread by hand, got exactly
  `"nice!"`, wrote "the parse picked up a reply, not the OP", worked around it for my own reading, and
  never went back. The user found it on the live site. **When a tool returns something absurd, that IS
  the bug — chase it then, or write it down; do not route around it.**
- Nothing tested the newsPost markup. There is a regression test now.

**Pipeline (extraction → UI):**
- `exiledata-extraction/dat-export/patchnotes-parse.ts` — pure `parseListing` + `parsePatchNotesBody`
  (OP = first `<div class="content">` after the first post marker — `<tr class="newsPost">` OR
  `<td class="content-container">`, whichever comes first; `<h2>`/`<h3>`=title, `<strong>` or `<hN>`=
  section heading, `<ul><li>` nestable=bullets). `.test.ts` via `node --test`, covering BOTH layouts.
- `patchnotes.ts` (`npm run notes`) — fetch each thread body, archive raw HTML to
  `data/patch-notes-raw/<threadId>.html` (drift-free re-parse), emit consolidated `data/patch-notes.json`
  (one file, split later — mirrors catalog-changes.json). Incremental: reuses archive unless `--refetch`.
  Paginates the subforum (`/page/N`) until a page adds nothing → FULL history: 54 versions
  (0.5.4c → 0.1.0), 238 threads, 3083 bullets. (`--limit N` caps for testing.)
- `patchnotes-coverage.ts` (`npm run notes:coverage`) — QA cross-check → `data/patch-notes-coverage.reconcile.json`
  (+ `.md`), mirroring `unique-mods.reconcile.json` convention (advisory, hand-triaged, never a gate).
  Buckets: notesMentionUndetected (verb-gated, non-bugfix, type must match heading section — kills boss-
  mechanic false hits) / detectedNotesSilent (featured Uniques/Gems itemized, bulk count-only) / countSanity.
- `sync:ui` copies patch-notes.json → `exiledata-ui/data-src/`.
- `exiledata-ui/scripts/entity-linker.mjs` (pure, `npm run test:scripts`) — `buildDictionary` +
  `segmentProse`: whole-token longest-match, type precedence, single-word cap gate + stop-list, drop
  ambiguous. `normalizeName` kept IN SYNC with patchnotes-coverage.ts.
- `copy-catalog.mjs` builds the dict from `searchRecords` (+ ascendancies via new `ascLinkRecords`) and
  emits `public/data/patchnotes/<version>.json` + `index.json` with linked segments.
- UI feature `src/app/features/notes/` (notes.models, notes.service, patch-prose renderer [sibling of
  KeywordLine — RouterLink nav, not glossary scroll], notes-sidebar, notes-page). Routes `/notes` +
  `/notes/:version` (prerender param in app.routes.server.ts). **Sidebar master-detail** (BrowseShell
  `[customSidebar]` + NotesSidebar lists every version; main pane = selected version, or intro on bare
  /notes). **No top-level nav** — entry point is the homepage Patches widget (`home/patch-widget.ts`):
  its "All patch notes" link → `/notes` (per-row links stay on the GGG thread, the live feed). 
  (Update 2026-12-11: superseded by the 2026-08-04 merge below; `/notes` now has a top-level `Patches` nav entry.)

**Verified:** extraction tests + typecheck pass; `npm run build` prerendered 5681 routes; /notes/0.5.4b
shipped 46 baked entity links. Glossary-term linking DEFERRED from v1 (entity detail links only).

## 2026-08-04 — MERGED with the data changes into one `Patches` section (ui `520e5d3`)

`/changes` is **RETIRED**. `/notes/:version` now renders GGG's prose and then our dat-derived diff for
that same version; the nav has ONE `Patches` entry where it had `Patch Notes` + `Data Changes`.
**The `/notes/*` URLs were kept deliberately so the merge cost NO redirects.**

⚠️ **The instructive part:** a comment in `site-nav.ts` had DEFENDED the two sibling entries, arguing they
"need telling apart". A label cannot fix that — a reader asking "what changed in 0.2.1?" has no way to know
GGG's prose and our diff are two answers to their one question. **When two nav entries need a comment
explaining how to choose between them, the fix is usually to merge them, not to relabel.**

- The diff survives as the embedded `app-catalog-changes` component (`changes-page.ts` →
  `catalog-changes.ts`, `ChangesPage` → `CatalogChanges`) with a `version` input.
  **Matching on the transition's `to` side is what makes the halves line up**: notes are per-VERSION, the
  dat diff is per-TRANSITION, and the version a change shipped in is the `to`.
- Transitions are labelled by the version changes **landed in** (`0.2.1`), not `0.2.0 → 0.2.1` — that
  relabel is what made the two halves structurally identical and the merge obvious.
- A version with **no dat counterpart** says "No catalog data changed in this patch" rather than showing an
  empty box. Most hotfixes are client-only (the reconciler reports `no counterpart` for 0.4.0e–k,
  0.2.0b–h, …), and "we compared the data and nothing moved" is exactly what the official notes CANNOT say.
- Coverage is asymmetric and always will be: notes for **56** versions, dat transitions for **21**.
- ⚠️ Retiring `/changes` left a DEAD LINK on every item/gem/unique detail page (`EntityHistory`'s version
  badge) and **two repo-wide greps missed it** — see [grep-blind-to-nul-files](grep-blind-to-nul-files.md). Badge now links
  `/notes/:version`.

See [unique-retunes-feature](unique-retunes-feature.md) for the mod-retune half of that page.

## 2026-12-10: reading aids modelled on vaal.tools (SHIPPED: ui 951c440, ext a550925, assets fda2d80)

- `/notes` index now SHOWS the latest version under the section intro (was "Select a patch").
- Sections are NESTED `<details>` (user's call: ALL start collapsed, Expand all / Collapse all on
  top) from heading levels the parsers record (`<hN>`=N, `<strong>`/bold paragraph = last hN + 1);
  copy-catalog turns them into a relative `depth`, lifting the FIRST "Updated Patch Notes" heading to
  top level (GGG filed it under Bug Fixes in 1.0.0). Contents = markdown-style nested bullet list
  (user asked for that look), closed by default. A `#fragment` opens the section's ancestors.
  1.0.0 repeats headings in its revision block, hence `-2` ids.
- Revealed ascendancy pages show every GGG screenshot: reveal source `images: []` after `image`,
  pointing at the `patchnotes/1.0.0/` mirrors (no duplicate files).
- Search: words AND-matched, `<mark>` highlight, scope This patch / All patches, `?q=&all` shareable.
  All-patches reads `/data/patchnotes-search.json` (fetched on first use; kept OUT of `patchnotes/`
  because the prerender route enumerates that dir).
- Mechanic keywords link via KeywordLine (copy-catalog: label must equal the term's name form,
  capitalised, n≥3, share≥0.8, deny `Gain`; FIRST mention per bullet only).
- GGG's post images are mirrored by `patchnotes.ts` to assets `patchnotes/<version>/*.webp` (1920 wide)
  and link to GGG's original. `--refetch-posts` re-reads edited community posts.
- Cost: /notes/1.0.0 prerender 100 → 125 KB brotli (live vs new).

## 2026-12-24: one-word map names

Many maps have plain words for names (Forge, Swarm, Rupture, Hive), and the capital-letter gate linked GGG's other
uses of those words to them ("Heat of the Forge"). In `entity-linker.mjs` a one-word /atlas/maps name now links only when
"Map" follows, when it is the whole bullet, or when its sentence mentions a map and it is not the tail of a longer
name ("Breach Stronghold"). Campaign places (Kingsmarch, Utzaal) are invented words and need no test.
"Act N" links to /campaign/act/N through records added to the dictionary in copy-catalog.

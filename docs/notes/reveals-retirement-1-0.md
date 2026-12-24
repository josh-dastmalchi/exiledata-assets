---
description: "✅ RETIRED 2026-12-24; kept as the checklist for the next patch's reveals. 1.0 reveals retirement (written 2026-12-11, before the 1.0 extraction): ⚠️ revealed uniques must stay per unique until a trade harvest sees them (gate + retire-keeps-uniques BUILT 2026-12-11); every workaround and issue the reveal period produced, what `reveals:retire` does NOT clean up (grantedBy links, revealed gem/unique URLs, revealed keywords, tree-additions), and the order to retire in"
type: project
updated: 2026-12-24
---

# 1.0 reveals retirement: workarounds and issues to clear

**✅ Done 2026-12-24.** Everything is in `exiledata-ui/reveals/archive/1.0/` and `sources/` + `scraped/` are gone. Left: delete
`exiledata-assets/Reveals/1.0/` once that UI is live (step 5 below). `reveals.json` keeps its 1.0 settings: they do nothing, and the
next patch overwrites them. Lessons for next time:
- **Enter a renamed unique under its NEW name.** Two of 116 were typed under the old one, so no crawl could ever match them and they
  sat as "awaiting a crawl" beside their own crawled pages for 13 days. Any unique still waiting once its patch is fully crawled is
  probably a rename: search the notes for "Has been renamed to" and "(previously".
- `npm run check` fails on `check-nul` until the moved files are staged (it reads `git ls-files`).

Written on 1.0 launch day while the 1.0 patch was downloading, so nothing reveal-related is lost when
`npm run reveals:retire` archives `reveals/sources/` and `reveals/scraped/`. The feature itself is
[reveals-feature](reveals-feature.md); the runbook step is `exiledata-extraction/LEAGUE-LAUNCH.md` §5.

## What retirement does and does not do

Automatic once `provenance.gameVersion` reaches `reveals.json` `patch` (`1.0` == `1.0.0`): copy-catalog
stops merging reveals, writes `reveals/retirement-report.md`, and every `revealsActive` gate lapses
(`UNRELEASED_ACTS`, `unreleasedViews`, the reveal search entries, the "announced ascendancies hide the
placeholders" rule). `reveals:retire` only MOVES files. It does not touch any code below, and it leaves
`exiledata-assets/Reveals/1.0/` alone.

## ⭐⭐ Revealed uniques must outlive the version gate (user, 2026-12-11)

A unique's MODS come only from harvesting trade (`unique-crawls/` -> `unique-mods.json`); the dat gives
the name and base, not the mods. So at 1.0 extraction the all-or-nothing `revealsActive` gate
(`copy-catalog.mjs:424`) breaks uniques until a crawl sees them:

- **NEW uniques** (Nightwalker, Fidelio, Belmund's Bane, Molten Tenet, The Biting Gale, Thunderstep, ...)
  have no crawled mods, and copy-catalog keeps only uniques with mods or granted skills
  (`liveUniqueNamesWithMods`, `copy-catalog.mjs:2633`). They drop off the site entirely: page, /uniques
  grid, search, homepage New Uniques. Their granted skills (Shadowstep, Curtain Call, Batwing Brume) come
  from the crawl too (`grantedByUnique`), so those go as well.
- **CHANGED uniques** (the 97 from the 1.0.0 notes) have the same problem the other way round: the newest
  crawl is 0.5.5, so they show PRE-1.0 mods as current, while the reveal holds the notes-applied 1.0
  version. User confirmed 2026-12-11: changed uniques get the same per-unique treatment.
- A crawl right after launch won't fix it: early-league buckets are thin or empty (wait 1 to 2 weeks,
  [unique-crawl-pipeline](unique-crawl-pipeline.md)), and rare uniques can take longer still.

**Decision: revealed uniques stay as TEMPORARY DATA per unique, until a harvest observes that unique.**

**BUILT 2026-12-11 (uncommitted at writing):** `derive:unique-mods` stamps each entry's `observedIn` (the
bucket version that really saw it; a carried snapshot keeps the older value). copy-catalog applies a
unique's reveal after the patch until `observedIn` reaches it, as live data (no `revealed` flag), and logs
"N still shown from the reveal, M handed over". The report gives those uniques the verdict "awaiting a
crawl" and carries a `<!-- still-from-reveal: [...] -->` line that `reveals:retire` reads: it archives
copies of everything and leaves only those uniques' entries in `sources/` and `scraped/`; a second run
after the crawl archives the rest (as `retirement-report-uniques.md`). At extraction 116 were pending.
Zerphi's Serape's reveal said "Torment Jacket"; the 1.0 dat names that base row (`FourBodyDexInt11`)
"Reckoner Jacket" while its runemastered variant is "Runemastered Torment Jacket", so the source entry was
corrected to Reckoner Jacket (confirmed by `Expedition2VerisiumCrafts`, which ties Zerphi's to that row).

**Revealed lines linked to the 1.0 mods (BUILT 2026-12-11, uncommitted at writing).** A reveal shown after
the patch used to render GGG's text: one ROLL off an example item ("+23 to Evasion Rating"), or the
notes' typos ("-20% increased Light Radius", "Has (1–3) Charm Slot"). Mod ids don't name their unique
(see [poe2-1-0-extraction](poe2-1-0-extraction.md)), so `linkRevealedLines` (ui `reveals-lib.mjs`, tested)
matches by TEXT: same wording with numbers taken out, every revealed number inside the mod's range. When
several wordings fit, it narrows in this order: exact revealed range, the unique's own pre-patch line, a
row 1.0 retuned FROM that line, a row 1.0 added, exact text, a row no crawled unique uses. It still keeps
the line as revealed when more than one wording is left. copy-catalog swaps each matched line for the mod's line + keyword
segments (after the patch only), and logs "lines from the game's mods: 591 of 655 (17 fit several, 47 fit
none)". ⚠️ The retune step is load-bearing: Ligurium Talisman's reveal repeated "+(25–35) to Spirit", 1.0
made that row (`UniqueIncreasedSpirit6`) (30–35), and containment alone linked an unrelated (20–40) row.
The 17 ambiguous are mostly new weapons where several 1.0-added rows fit one roll; the 47 unmatched are
lines GGG reworded or retuned after the reveal (Kaom's Roots' cap 10 -> 15). Both stay as revealed until the crawl.

The original design list, for reference:
1. A per-unique gate replacing `revealsActive` for uniques: apply the reveal while no crawl bucket at
   or after the reveal's `patch` has actually OBSERVED the unique. A targeted bucket's carried-forward
   snapshot (`carriedFrom`) is not an observation. `unique-mods.json` today carries only file-level
   provenance, so the derive must emit per-unique observation (version crawled, carried or not), or
   copy-catalog must read the bucket manifests.
2. After the patch, a still-applied reveal is the unique's CURRENT data, not a preview: show it as the
   live version (no Current-vs-revealed split, no New/Changed badge). It also rejoins the loot-filter
   catalog and valuation art: revealed rows were kept out only because they couldn't drop yet, and after
   launch they can. Those need the unique's name and base (in the 1.0 dat), not its mods. (My call, the
   user had no preference; revisit if a filter or price page misbehaves.)
3. `npm run reveals:retire` must NOT archive the unique entries while any are still uncrawled. Today it
   moves all of `sources/` + `scraped/`. Either keep unique entries in place (retire everything else), or
   have copy-catalog read them from `archive/1.0/`.
4. The retirement report's unique verdicts are meaningless until crawled: "what shipped" for a unique
   IS the crawl. Read the unique half of the report after the first full 1.0 crawl, not at extraction.
5. When a harvest sees a unique, copy-catalog drops its reveal and logs revealed-vs-crawled, so the
   handover is visible per unique. Once every revealed unique is crawled, the unique entries can retire.

## Code that keeps leaning on reveals after retirement (check each, ui repo)

1. **Passive tree "Grants Item" options** (`variant-choices.ts` `itemSkills`, `choice-option.ts`): the
   item -> skill link comes ONLY from a reveal's `grantedBy` (Maligaro's Perfection -> Maligaro's
   Extraction, `sources/patch-notes-1.0.0.json`). After retirement the option card loses its skill.
   Replace with a data join (the 1.0 unique's granted skill, `grantedByUnique` in copy-catalog) or the
   link silently disappears.
   ✅ DONE + SHIPPED 2026-12-11: it is a BASE item, not a unique. `resolve-skilltree` now lists every
   granted name (`grants`), and copy-catalog writes `skilltree/granted-items.json` from the base's
   `inherentSkills` + our gem record (no cost line). Reveals were already inactive by then, so the card
   and the 26 option-skill links had gone blank on the 1.0 data; this restored them.
2. **Tree skill links** (`variant-choices.ts` `skillRoutes`, `stat-text.ts`, `passives-tree-page.ts`
   calls `reveals.load()`): live catalog first, reveal page as fallback. After 1.0 data lands every
   1.0 ascendancy skill should resolve from the catalog; any that still doesn't is a NAME mismatch
   between reveal and shipped data. The `reveals.load()` call can go once nothing needs it.
   ✅ DONE + SHIPPED 2026-12-11: `skillRoutes` removed; all 92 granted names resolve from the catalog
   via `granted-skills.json`. The tree page no longer loads reveals; ascendancy-detail still does, for
   its revealed-ascendancy panels.
3. **Revealed gem pages**: 26 new skills/supports got real `/items/gem/<slug>` pages via `popupToGem`
   (GGG props verbatim as `revealedProps`). If a shipped name differs from the revealed one, that URL
   drops out of the build. Same for NEW revealed uniques (e.g. Molten Tenet "formerly Infernoclasp", The
   Biting Gale "formerly Kingsguard", Thunderstep) and `/classes/<new-ascendancy>` /
   `/reveals/<mechanic>` pages (`app.routes.server.ts` enumerates both from reveals.json). **Diff the built
   sitemap against the live one** and add a 301 (route + `_redirects` line, see
   [flat-feature-routes](flat-feature-routes.md)) for every lost URL.
   `revealedProps` rendering in `gem-detail`/`gem-tip` becomes dead code once no gem carries it.
4. **Revealed keywords** (`keywords[]` in source files, first was "Surprised"): they joined the glossary
   only while active. Check 1.0 `KeywordPopups` has each one, or its underlines vanish.
5. **tree-additions** (Duelist placeholders): copy-catalog already ignores entries for classes the
   export ships (ui `ae3656a`); re-run `resolve:tree-additions` on the 1.0 bundle so the file empties
   itself. Duelist3 was still unnamed in the 1.0.0 preview export.
6. **Act 5 / unreleased classes**: `HIDDEN_ACTS` is derived (acts with no areas), so Act 5 appears once
   1.0 has its areas; `UnreleasedNote` lapses with the reveals. KEEP `CLASS_SLUG_OVERRIDES.TrapTool:
   'trap'` (copy-catalog) and reveals-lib's `CLASS_ALIASES`: those are permanent, not reveal-only.
7. **Payload**: `/classes` inlines the full `reveals.json`; it shrinks to the empty file at retirement
   (don't slice it, per [local-build-heap-oom](local-build-heap-oom.md)). Keep `reveals-meta.json` +
   `loadMeta()` and the verify-build size gate for the next patch's reveals.
8. **Deferred to 1.0 by the user**: the Abyssal Pact link, and the Sword Slash skill link missing from
   the 1.0 panel. Do these with the 1.0 data.

## ⭐ The homepage's 1.0 look must survive retirement (user, 2026-12-11)

The user likes how the homepage's "Patch 1.0: Conquerors of Wraeclast" panel looks now and wants the
post-release homepage to keep it. ⚠️ Retirement SWAPS panels: `upcoming.json` goes empty
(`UpcomingReleaseSummary`, `features/home/upcoming-release-summary.ts`, renders nothing), and 1.0 is then
shown by the league roll-up instead (`SinceMajorSummary`, `since-major.json`, anchored on the
`LEAGUE_LAUNCHES` 1.0 entry). Both share `PatchCards`, `PatchList` and copy-catalog's `patchCards()` /
`decorate()`, so the cards, icons, grouping and collapsed Updated lists carry over. These do NOT
(checked in copy-catalog + both components on 2026-12-11):

1. **Separate New Skills and New Support Gems.** The roll-up merges them into one flat "New Skill Gems"
   list ("share no breakdown, so they stay flat"), losing the support grouping by attribute/Lineage that
   the upcoming panel's New Support Gems gets. Split the roll-up's Gems section the same way.
2. **New Item Classes** (Swords, Daggers, Traps) and **New Quests** (Act 5): upcoming-only sections from
   `unreleasedItemClasses` / `unreleasedActs`. The roll-up has neither; only the campaign CARD survives
   (it reads the notes). **User, 2026-12-11: DROP New Quests (the campaign card covers it); KEEP New
   Item Classes**, so the roll-up gains it from the catalog diff (classes new since the anchor).
3. **New Currency** and **New Bases**: upcoming lists them from the reveals. The roll-up has Base Items
   capped at 24 (route-only) and no currency section. **User: KEEP both**, so the roll-up gains a New
   Currency section and its bases should match what the upcoming panel showed (revisit the 24 cap).
4. **Header date + "out now" chip**: upcoming-only. The roll-up shows the title alone.
5. **Updated lists lose reveal-only entries**: the roll-up's Updated sets come only from what the 1.0.0
   notes LINK. Livestream changes the notes never link drop out (they're joined in from `updAsc` /
   `updSkills` / ... only while reveals are active). Compare counts per card before vs after.
6. **New Ascendancies label**: upcoming shows "Name (Class)"; the roll-up's come from the Ascendancies
   changelog. Check the portraits still resolve (card art is looked up by route in the search records).
7. The roll-up adds struck-through renames (Infernoclasp -> Molten Tenet), which upcoming lacks: keep.

**User's rule (2026-12-11): everything the upcoming panel shows today stays on the post-release
homepage, except New Quests.** That covers items 1 to 6 above, not only 2 and 3.

Method: before retiring, screenshot the homepage (both panels, cards + each list expanded); after the
1.0 data lands, build and compare section by section. Keep the user's homepage wording rules
([homepage-patch-cards](homepage-patch-cards.md): "Updated" never "Changed", no counts beyond the cards'
titles, no source breakdown) and the reveal-period removals (no announcement notice, date chips on
badges, per-card notes).

## Issues hit during the reveal period (lessons for the next patch's reveals)

- **Build OOM** (2026-12-08, ui `e3369b4` -> fixed `eb2120e`): item/modifier/quest pages loaded the full
  549 KB reveals.json, inlined into 2763 prerendered pages. No deploy succeeded for a day. Per-entity
  pages read `reveals-meta.json` now; verify-build gates total and per-file inlined size.
- **`scrape-reveals.mjs --no-assets` nulls every art/icon path** (rewrites the scraped file whole) and
  ships every reveal art-less. I misread the ◆ placeholders as "no icon". Restore with git checkout.
- **A hand entry used to REPLACE a scraped one by name**, which cost Cyclone its icon/art/source. Fixed
  to a per-field overlay (ui `e315746`).
- **GGG popups show FINAL values**: revealed uniques needed 1.0 base numbers (`revealedBaseStats`), and a
  unique's requirements are its own. Shaded Mask and Winged Dagger's 1.0 numbers had to be divided back
  out of the uniques shown.
- **"Example items" on the announcement page can be RARES** on new bases, not uniques (needed `magic` /
  `rare` frame rarities).
- **The 1.0.0 notes misfile**: Candlemaker's two bullets sit under Byrnabas; applied to Candlemaker.
  Byrnabas's Cold/Lightning variants needed `pools` as an ARRAY (schema said object; first real use).
- **`modsForClass` took a class's mod domain from its first base**, a Breach graft weapon for Daggers and
  Two Hand Swords, so `/modifiers/two-hand-sword` showed the wrong pool (fixed `de848d6`).
- **The prerender server can't answer a request for a missing file**: `history/items/<view>.json` is now
  written even when empty (surfaced by the unreleased Daggers/Traps views).
- **Unknown GGG keyword ids** (e.g. Stealth) are dropped to plain text; hand-typed lines get underlines
  only via `keywords[]`.
- **Reveal search entries must stay out of `searchRecords`**, or the patch-notes/changelog linkers link
  unreleased names.
- **Tree export vs bundle timing**: GGG's tree export shipped a day before the game update, so
  tree-additions could not be regenerated in that window (hence the "ignore released classes" rule).
  Dance with Death is reworked in the notes but absent from the preview export. The user confirmed 2026-12-11
  that GGG removed it from live 1.0, so it now 301s to /passives.
- **Retirement report noise**: "50% reduced X" vs a shipped "(-25–25)% increased X" reads as two
  unmatched lines; a single revealed roll inside the shipped range counts as unchanged.
- **Never answered**: whether `scraped/fullrelease.json` went up with the 2026-11-07 stream (its entries
  carry the 2026-11-10 scrape date). Moot after archive. Herald of Chayula's "Active" tab and Molten
  Forge's own tab were never shown (needed screenshots).
- **User's UI calls (2026-11-12), carry to the next reveals**: no RevealNote, no date chips, no per-card
  notes, no duplicate portrait on new-ascendancy pages.

## Retirement order

1. 1.0 extraction lands (`versionLabel` 1.0.0), `npm run catalog` writes `retirement-report.md`. Read
   it: every "changed" line is either GGG changing it after the reveal or a transcription error worth
   knowing about.
2. Screenshot the current homepage, then close the roll-up gaps in the section above so the homepage
   keeps its 1.0 look when the upcoming panel disappears.
3. Build the per-unique gate (revealed uniques section) BEFORE the 1.0 data lands in a deploy, or every
   new unique vanishes from the live site.
4. `npm run reveals:retire` (keeping the unique entries), then work through the list above (items 1 to 5 at least), real build,
   sitemap diff vs live, 301s for lost URLs.
5. Push the UI. Only AFTER it is live, delete `exiledata-assets/Reveals/1.0/` and deploy assets (a
   deletion inverts the usual assets-first order). Keep `patchnotes/1.0.0/` images: the revealed
   ascendancy `images[]` pointed at them, but they are the patch notes' own mirrors.

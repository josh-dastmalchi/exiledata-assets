---
description: "Historical unique-item mod retunes, derived by joining the trade crawl's unique->mod link to the archived dat's mod-value history. SHIPPED 2026-08-04. The core idea: the LINK is current-state only but the VALUES are historical, so the join gives 21 transitions of retune history with no crawl. Tier 3 (structural gains/losses, notes-sourced) deliberately skipped."
type: project
updated: 2026-12-11
---

# Unique retunes feature

`resolve:unique-retunes` (exiledata-extraction) → `data/unique-retunes.json`, surfaced on
`/notes/:version` and in each unique's `Patch history`. SHIPPED 2026-08-04.

## The idea, and why it works

Which mods belong to which unique is **not** in the client dat (unique bases carry `Implicit_Mods:[]`,
there is no Words→Mods table), so the LINK must come from the trade crawl. But the mod **definitions** are
absolutely in the dat: `affixes.json` holds **7987** mods with `generationType: 'unique'`, ranges included.

**The two halves have different history limits, and that asymmetry is the whole feature:**

| | source | history |
|---|---|---|
| mod VALUES | archived dat, already diffed in `catalog-changes.json`'s `Affixes` section | **21 transitions, back to 0.1.0** (~465 `Unique*` changes) |
| the unique→mod LINK | one trade crawl | **current state only** |

So: read the retune out of the dat's own history, attribute it via today's link. Result **279 uniques /
494 real retunes** with no crawl at all. Textbook entry: `UniqueStrength9` went `+(5–15) to Strength` →
`+(10–20)` in 0.1.0→0.1.1. It reproduces GGG's own notes exactly (Kaom's Heart +1000→+1500, Headhunter
20s→60s, Hammer of Faith (200–250)%→(250–300)%).

⚠️ **Trade history is UNRECOVERABLE.** Listings are live and league-scoped; there is no historical
endpoint. The opposite of the dat, whose 21 transitions exist only because the patch CDN let us backfill
~570 bundles. **Every patch not crawled is lost forever** — treat `archive:unique-mods` as a standing
per-patch obligation, gated by the dat-based staleness check. Aligning crawls to patch boundaries would
also kill the `modSpan` ambiguity below.
Update 2026-12-11: NOT a per-patch obligation. User, 2026-08-26: *"we only need to crawl uniques when a
patch lands that contains changes to uniques."* Run `staleness:unique-mods` and let it decide; after a
crawl, `npm run crawl:post` regenerates the retunes (see [unique-crawl-pipeline](unique-crawl-pipeline.md)).

⚠️ **PoB cannot backfill it and would lie.** `PathOfBuilding-PoE2/src/Data/Uniques/*.lua` has 71 commits
since 2025, so it looks like a history — but the log is dominated by PoB's own transcription fixes ("Fix
level requirements…", "Fix formatting of 'Waistgate Heavy Belt'"). A diff of it cannot separate "GGG
retuned this" from "a contributor fixed a typo months later". **Never use a curated third-party dataset's
git history as a change history for the game.**

## The join

Match the crawl's rendered `fixed[]` lines against the dat's unique-generation mod `lines[]`. Rules live in
`unique-retunes-match.ts` with 6 tests, because the normalisation is load-bearing and fragile:

⚠️ **Naive exact text match resolves 38.7%. Normalised, 89.3%.** Three systematic differences: the crawl
**drops the leading `+`** the dat keeps, carries a `(Local)` marker the dat omits, and en-dash vs hyphen
ranges. Don't "simplify" that normaliser without re-measuring. Result: 48.4% to exactly one mod row, 40.9%
to a same-text candidate set, 10.7% unmatched (mostly the known `invertNegativeMagnitudes` case — crawl
`(-60–-40)% increased Duration of Bleeding` vs the dat's positive "reduced" wording — plus embedded
newlines).

**The honest limit, stated in the data:** the link is current-state only, so every dat event carries
`claim: 'mod-currently-on-unique'`. The truthful reading is *"this mod, which the unique has today, changed
in 0.2.0"* — never *"the unique was retuned in 0.2.0"*. Events before a unique existed are suppressed using
the changelog's own `Uniques` existence section (31 of them), following renames backwards.

## ⚠️ Three noise classes — each would have shipped as a fake buff

Found only by READING real output, not by reasoning about it:
1. **`wording`** (48) — before/after differ only in case/punctuation. Headhunter's "When you Kill" →
   "when you kill" is a capitalisation edit, not a buff.
2. **`suspect: 'empty-side'`** (5) — one side rendered NO lines. That is a stat-translation gap in that
   archived snapshot, **not** a mod appearing or vanishing: the dat cannot express add/remove at all.
3. **Ambiguous fan-out** — rows sharing identical text AND values (Prism Guardian hits `UniqueDexterity18`
   and `26`) emitted one event each, reading as two retunes. Now one event with a `candidates` array.

Plus the crawl diff's own noise: 11 entries whose only difference was a stray empty-string line (Atziri's
Contempt was the tell). Compare non-empty lines as sets.

## What the dat CANNOT see, and the notes harness

A unique **gaining or losing** a mod is invisible by construction: a gained mod just appears in today's
link map with no event, a lost one isn't in the link map at all. Only two sources show structure — the
crawl diff (`source: 'crawl'`, authoritative but starts at 0.5.4b) and GGG's patch notes.

**`patchnotes-coverage.ts` is the harness, and it made this verifiable rather than plausible.** Wiring the
retunes in as a second detection source for the Uniques section dropped `totalUndetectedMentions`
**116 → 46** (0.1.1: 105→43, 0.2.1: 8→3, every other version 0). **All 46 survivors are structural** —
Arvil's Wheel "no longer has 40–60% increased Block chance… now provides +40–60 to maximum Life",
Blackgleam "now adds 3–5 to 6–9 Fire Damage". Exactly the predicted residue.
- Retunes feed bucket 1's `detectedNames` only, NOT `detectedBySection` — folding them into the per-section
  sets would silently redefine `detectedNotesSilent`. Unannounced retunes get their own field.
- The inverse signal `detectedNotesSilent` = **1535** detected changes the notes never mention. That is the
  case FOR the feature: GGG routinely omits unique retunes.

❌ **Tier 3 SKIPPED by the user 2026-08-04** — hand-authoring the ~46 structural bullets into an overlay.
Don't start it unasked; the residue stays unexplained, which is expected.

## Surfacing (exiledata-ui)

`copy-catalog.mjs` groups the events **once** and feeds two consumers — the `/notes/:version` merge and the
per-unique `Patch history`. ⚠️ **Sharing that grouping is required, not tidiness:** the noise filtering must
be identical in both or a unique's detail page and its patch page disagree about the same patch. 379
entries over 14 transitions; 387 uniques have history.

⚠️ **A transition can have retunes but NO Uniques section** — the dat's Uniques section only appears when
the ROSTER changed, and a patch can retune mods without adding or removing a unique. Appending to an absent
section silently dropped entries, and it hit the worst case: 0.1.0→0.1.1 has no Uniques section and holds
the chain's largest batch (130). Synthesize the section when missing, for the INDEX and the DETAIL file
alike — the index's counts drive the collapsed row, so bump both or they disagree.

⚠️ **Crawl spans don't align to patch boundaries** (`0.5.4b→0.5.4d` covers two dat transitions). Filed
under the matching `to` with a `modSpan` label rather than guessing a patch.

⚠️ **Per-unique history: SORT by transition before reversing.** Retunes are appended in a second pass, so a
bare reverse interleaved "added in 0.2.0" with "rebalanced in 0.2.1". And `from` must come from the dat
transition, not the event (a crawl event's `from` is its bucket, up to two transitions back).

Provenance fields (`modSource`/`modClaim`/`modSpan`/`modAmbiguous`) ship in the data but **nothing renders
them** — the "observed" vs "mod history" badge was removed as noise (user, 2026-08-04). Don't re-add unasked.

Related: [unique-crawl-pipeline](unique-crawl-pipeline.md), [uniques-feature](uniques-feature.md), [patch-diff-feature](patch-diff-feature.md), [patch-notes-feature](patch-notes-feature.md),
[grep-blind-to-nul-files](grep-blind-to-nul-files.md).

---
description: "Archive-first unique crawl. 2026-12-23: 1.0.1 bucket (517 observed, 23 carried), Anoint in Blood pool bound, Unborn Lich pin mod, audit-pools judges the newest wording. 2026-12-16: NEW crawl:post gate `audit-published --strict` (a listed unique with no page or unreviewed varying lines fails the run); Pale Sovereign's Demand bound via the Affinities table; Tabula Rasa published via overlay `noMods`; Byrnabas/The Vertex/The Fallen Formation bound; Serpent's Egg (hatch) + The Watcher in the Dark (veiled desecrated suffix) bound, crawl:post clean; dat swept, no more Demand-style losses; unique tooltips list the base's granted skill (`baseByUnique`, from listings); 1.0.0b bucket crawled (Sash, Atsak's skill); base moves in patch history (`kind: 'base'`); rune tiers verified same mods as base tier, and their Runeforging rung now shows one-of base variants + the unique's own implicits + its mods; implicit/explicit split follows trade's `fixedStats` category (charm slots were explicit); unique relics wired (`/items/relics`, /uniques/relics). 2026-12-14: 1.0.0 bucket gap-filled (`--version=1.0.0`: archive names its bucket after versionLabel) + 1.0 cultivated sweep DONE. 2026-12-13: 1.0.0 bucket COMPLETED (491 observed on 1.0, 22 carried; new `--no-cultivated-fallback`); recon pools hand-fixed for 1.0 rewords. 2026-12-12: listed-only partial crawl via `--carry-from`; limiter fixed (no penalties from in-game searches; read limits from headers, GGG changes them). ⭐ 2026-09-05 BUILT AND RUN: the 0.5.5 bucket exists (targeted, 25 crawled + 444 carried, 4 min): per-policy limiters (full crawl 1.9 h → ~45 min), `archive --since --plan` targeted re-crawl (0.5.4d→0.5.5 = 25 uniques not 469), failures now exit 1, search-time mutated:false, Sunsplinter's permutation pools + a shattered-stat guard. ⚠️ AND the big one: `item.mutated` is a CAPABILITY flag, not a history flag — the derive keyed on it for two patches and Hateforge shipped 2 of 5 mods. CRITICAL RULES: reduceItem is a DENYLIST; derives read both trade shapes; staleness is DAT-based; a value retune IS in the dat. `npm run crawl:post` now runs the whole offline tail. Left: /uniques/changes (unbuilt), staleness as a hard gate."
type: project
updated: 2027-01-01
---

# Unique crawl pipeline

## 2027-01-01: review of the network side, 4 findings; 1 to 3 BUILT (ext `89f58f5`, not pushed), 4 open
**Built the same day (user "yes"), `npm run check` and `npm test` green, design doc updated.** No crawl is due
from it: the 1.0.1 bucket was a near-full crawl (517 of 540 observed on 1.0.1), so the weak join never decided
what got carried, and 1.0.1 -> 1.0.1.3 changed no unique mod.
- `crawl-targets.ts`: `linesByMod` joins on the current dat + `patches/<from>/resolved/affixes.json` + every
  changelog before/after in the span; multi-line `fixed` entries are compared line by line; `flipNegative`
  bridges "(-60–-40)% increased" to the dat's "(40–60)% reduced" (crawl side only, `normLine` untouched because
  retunes measures against it). New `plan.unattributed` (changed or removed mods with no carrier), refused by
  `archive --since` unless `--accept-gaps`. Pool members (via `pools[].ref` -> pool-sources) and cultivation pool
  ids are set aside with a note, as is a change that moves no printed text. The changelog format did NOT change.
- Replay with the per-patch snapshots: 1.0.0b -> 1.0.1 targets all 4 affected uniques, 0 unattributed;
  0.5.4d -> 0.5.5 0 unattributed (the four bleed-duration mods needed `flipNegative`). ⚠️ A replay must take
  its link map from `patches/<from>/resolved/unique-mods.json`; the live `data/unique-mods.json` is already
  post-patch and flatters the old join.
- `resolve-unique-mods.ts`: the cultivated fallback fires only for names in vaal-cultivation.json
  (`wantsCultivatedFallback`; `--cultivated-fallback=all` = old behaviour, for right after a content patch;
  `--no-cultivated-fallback` unchanged). `searchDegradingFilter` drops the `mutated` filter only when the
  unfiltered probe succeeds. `api()` errors carry trade's `error.message`.
- NOT verified against the live API (no crawl was run): the two search-side changes are unit-tested only.

The findings as measured:
Read `trade-limiter.ts`, `crawl-targets.ts` and the archive half of `resolve-unique-mods.ts`. Measured, not just read:
1. **`--since` misses most retuned uniques (crawl-targets.ts `carriersOfMods`).** It joins the previous crawl's `fixed`
   lines to a changed mod's CURRENT lines from affixes.json, and `normLine` keeps numbers, so a value retune or reword
   never matches its own carrier. Replayed with the pre-patch unique-mods.json from git: 0.5.5 -> 1.0.0 attributes 51 of
   165 changed mods (113 uniques) where a join on the changelog's `before` lines gets 116 (161 uniques); 1.0.0b -> 1.0.1
   gets 2 of 5 (1 unique) against 5 of 5 (4: it misses Atsak's Sight, Igniferis, Winter's Bite). Patch-note names have
   been hiding this. Two more in the same place: a REMOVED mod is never joinable (the changelog keeps only id + label
   for it, and it is gone from affixes.json, so the "removed IS attributable" comment is false: 13 at 1.0.0), and the
   "some changed mods matched no carrier" note compares a count of uniques to a count of mods (52 unmatched at 1.0.0,
   note silent). Fix: join on `before` + `after` lines, have catalog-diff keep `before.lines` on removed affixes, and
   list every unattributed changed mod as a gap.
2. **The cultivated fallback search has never rescued a unique.** No fresh snapshot in any of the six buckets carries
   `mutatedFallback`, while every empty result pays a second search (268 on 1.0 launch day, which is what ran the cap
   out). Gate it on the 48 authored cultivable uniques (vaal-cultivation.json) or make it opt-in.
3. **Any HTTP 400 on a search turns the `mutated:false` filter off for the rest of the run** (`searchUnique`), and
   `api()` drops the error body, so the cause is never checked; the empty-result fallback goes with it. Not reproduced
   (needs a row trade rejects for another reason, such as a stale roster name). Fix: if the unfiltered retry also 400s,
   turn the filter back on, and put trade's error message in the thrown error.
4. **Limiter ghosts are keyed by window period alone**, so two scopes with the same period (fetch: account 6/4 s and ip
   12/4 s) overwrite each other and the last header read wins. Harmless today; reconcile with the larger count.
Checked and fine: per-policy limiting, header adoption, penalty handling, the long-window spread, resume and carry
logic, the failure retry pass. Sequential requests are not a cost (the limiter binds, not the network). Scratch replay
scripts were not kept.

## 2026-12-23: 1.0.1 bucket
- **How:** `archive --only=<530 names> --carry-from=1.0.0b`, leaving out the 10 never-listed uniques (Thunderstep now drops, so
  it was crawled). About 50 min for 527, then GGG's long search window ran out (a 41 min wait), so it shipped without the
  last 3. To finish a stopped crawl, run it again with `--only=<file holding []>`: a carry-only pass that makes no
  searches. A full crawl costs nearly the whole window.
- **Completed later the same day:** `--version=1.0.1 --only=<the 3> --refetch-carried --carry-from=1.0.0b` (`--version`
  because the label had moved to 1.0.1.3). Zerphi's Genesis and Serape (Reckoner Jacket): same mods, now observed on 1.0.1.
  Serape (Scalper's Jacket), the old base, has no listings and stays carried. Final: 517 observed, 23 carried.
- **Manifest count bug fixed:** a resumed partial crawl counted only the snapshots THAT run carried (it wrote 539/1).
  `archive` now counts the whole bucket.
- **Anoint in Blood** (new) rolls one of 17 `UniqueTabletConquerors{Special,AdditionalPacks}*` mods: ref `anointInBlood`,
  rendered with the tablet wording ("Map contains", not "Area contains").
- **The Unborn Lich:** 1.0.0 swapped the Bleeding half of `UniqueKulemakSpellPhysicalDamageBleedChance_1` for (40-50)% Pin
  Buildup. The mod is a recon-snapshot member, so it was edited there by hand.
- **audit-pools bug fixed:** it kept the OLDEST wording of a stat but counted it as seen on the current patch, so
  Loreweave's reworded ignite spread failed `--strict`. It now judges the newest wording.
- **Legacy base rows (ui `copy-catalog.mjs`):** the filter needed a row observed on the CURRENT patch, so a carried unique
  printed both bases' mods. It now falls back to rows with any known `observedIn`. Expect exactly 7 dropped rows.

## 2026-12-16: what the 1.0.0 bucket still lacks, Pale Sovereign's Demand, and the `audit-published` gate
- **User, 2026-12-16: the 11 never-listed uniques probably don't exist in the live game; don't crawl them**
  (Blessed Bonds, Demigod's Virtue, Forbidden Gaze, Forgotten By Time, Merit of Service, The Deepest Tower,
  The Remembered Tales, The Road Warrior, The Wailing Wall, Wylund's Stake, Thunderstep). `--since --plan`
  still lists them under "previous crawl found no listings": use `--only=<file>` to leave them out.
- ⚠️ **Correction: 4 of the "11 legacy base-move rows" were never base moves.** Hand of Wisdom and Action
  (Furtive Wraps), Seeing Stars (Plated Mace), The Surrender (Stone Tower Shield) and Voll's Protector
  (Ironclad Vestments) have had 0 listings on that base in EVERY bucket since 0.5.4b, and the changelog
  never names them: phantom roster rows with no live item. They publish nothing (no crawl record, so
  copy-catalog skips them as "no mod data"). The 7 real 1.0 moves (Pragmatism, Midnight Braid, Umbilicus
  Immortalis, Irongrasp, Zerphi's Serape, Beetlebite, Killjoy) were observed on the old base in 0.5.x and are
  dropped by `legacyUniqueBases`.
- ⭐ **Base moves are in patch history now (user "yes", 2026-12-16).** The dat has NO unique->base link
  (the roster's bases come from trade) and there is no per-patch roster, so the dat changelog can't see a
  move. `resolve-unique-retunes` emits `kind: 'base'` events from the crawl: a key `added` in a crawl
  diff whose same-name sibling record lingers unobserved (`observedIn` null/older) is a move; a base
  RENAME leaves no record and is not matched, phantom rows have no record. Exactly the 7 at 0.5.5 -> 1.0.0.
  copy-catalog `retuneFields(g)` puts it in the same row as that patch's mods ("1.0.0 · BASE Explorer
  Armour -> Maji Platemail") on detail pages AND /notes. Dated by the first bucket seeing the new base.
  Also fixed the shared `wordDiff`: a run of changes bridged only by whitespace now reads as one removal
  + one addition, not interleaved words (it garbled every reworded mod line too: Byrnabas 1.0.0).
- **Rune tiers (trial searches 2026-12-16): no crawl needed, BUT the pages under-show them.** Trade lists
  them as their own base type ("Runemastered Tribal Mask", 4-13 listings each). EXPLICIT mods and ranges are
  identical to the base tier on all 6 probed (Vertex, Hand of Wisdom and Action, Seeing Stars, Voll's
  Protector, Waistgate, The Knight-errant). What differs is the BASE, implicits included, and that is all in
  base-items.json:
  - 30 of 216 Runemastered base groups add an implicit the plain base lacks (The Knight-errant's Runemastered
    Mail Sabatons: "5% increased Movement Speed", user-flagged).
  - 10 bases have SEVERAL Runemastered variants with different implicits (Heavy Belt x4: Life Recovery
    applies to Runic Ward / Runic Ward Regeneration / Ward overflow / Flask charges per second; also Torment
    Club x6, Crucible Tower Shield x4, ...). Which one a copy gets looks RANDOM: Waistgate's recipe names
    VerisiumUnique1, its (trade-sourced) roster row VerisiumUnique4, and its listings carry 2 and 3 (user
    flagged "multiple runemastered versions").
  - User correction 2026-12-16 of my "only the base differs". ⭐ FIXED same day (user "yes"): the
    Runeforging rung on a unique page now renders the item at that tier through `app-item-mods`: the tier
    base's implicits, a "One of: A / B / ..." line when the tier rolls one of several same-named
    `<root>VerisiumUnique<n>` bases (`implicitVariants`, from catalog-lib `runeVariantImplicits`; plain
    `Verisium<n>` rows are different bases, not variants), the unique's OWN implicits (`ownImplicits`:
    Waistgate's charm slot carries up), then the base tier's granted skills + explicits, reused on the page
    (`rungMods` in item-detail.ts) rather than shipped twice. 8 rungs have variants, 4 carry own implicits.
    (Implicits did already show on priced rungs before this; I misreported that. The real gaps were the
    variants, the own implicits and the explicits.) The rung's weapon block also folds the unique's local
    mods now (`upgradeStats.weaponMods`, parseWeaponMods against the rung's own weapon block; 54 rungs,
    Mjölner Runemastered 54-91 -> (189–243) to (319–410)). Shipped in ext c4f34a5, ui 56f0bc5.
  - ⭐ **Implicit vs explicit now follows trade's category (2026-12-16).** Root cause of Waistgate's charm
    slot rendering as an explicit: copy-catalog `toItemMods` split `fixed[]` by EXACT TEXT against the
    base's implicit lines, so an implicit the unique itself brings (belt `BeltImplicitCharmSlots*`, mods of
    generation type unique) fell to explicit. The derive already kept trade's category in `fixedStats[i].id`
    (`implicit.` / `explicit.` prefix, index-parallel to `fixed` in all 520 records), so `toItemMods` reads
    that now, text match only as a fallback when the arrays don't line up. Fixed 51 lines on 46 uniques (26
    belt charm slots, tablet "Adds ... to a Map / N use remaining", weapon and jewellery implicits) and 5 the
    other way, where an explicit duplicated a base implicit's text and was promoted (Blistering Bond's second
    Fire Resistance, Bijouborne, Birthright Buckle, Surefooted Sigil, The Burrower).
  - **Raw `#` on The Knight-errant fixed (2026-12-16).** Its "Alternating every 5 seconds: #% increased
    Armour / #% increased Evasion Rating" is ONE stat shown twice; `renderMod` filled one `#` per magnitude,
    so the second shipped as "#%". A single-magnitude mod now fills every `#`. It was the only `#` line in
    unique-mods.json; the reveals retirement report confirms the shipped line now matches the reveal.
  The cheapest Runemastered Vertex copies are all cultivated.
- **1.0.0b bucket (2026-12-16):** two passes, because `--since` + `--only` does not carry targets left out
  of `--only` (The Hallowed Monarch would have dropped off the site): A `--since=1.0.0 --only=<4 patch-note
  uniques>`, then B `--carry-from=1.0.0 --only=<Dervish, Sash> --refetch-carried` (crawls those two AND
  carry-fills the 16 empty targets). Results: The Gnashing Sash has real 1.0 mods (charm slots 1-3 -> 1-2);
  Atsak's Sight lost its stray granted skill (listings show none); Prism of Belief's pool audited clean on
  100 listings; The Dancing Dervish still unlisted (keeps 0.5.5 mods).
Of the 25 non-fresh snapshots, 11 are LEGACY rows for a unique that moved base and is fresh on the new one
(Beetlebite, Irongrasp, Killjoy, Midnight Braid, Pragmatism -> Maji Platemail, Umbilicus Immortalis, Zerphi's
Serape, Hand of Wisdom and Action, Seeing Stars, The Surrender, Voll's Protector): not gaps. Real gaps, 14:
The Dancing Dervish + The Gnashing Sash (0.5.5 mods shown), Thunderstep (reveal mods shown), Guiding Palm (on
site, no listing), and 10 with no page at all (Blessed Bonds, Demigod's Virtue, Forbidden Gaze, Forgotten By
Time, Merit of Service, The Deepest Tower, The Remembered Tales, The Road Warrior, The Wailing Wall, Wylund's
Stake). (Aerisvane's Wings + The Dancing Mirage are not gaps: GGG renamed them at 1.0.0 to Pledge of Absolution and Vow of Naoma, both crawled.) The 278 roster rows with no snapshot are
all Runemastered/Runeforged tiers, which `archive` skips by design (~L1293). Rerun the scratch classifier idea
(fresh / carried / empty / same-name-fresh-elsewhere) rather than trusting these names later.
- ⚠️ **Also check derived mods, not just listings.** Pale Sovereign's Demand (Diamond) was crawled fine (20 of
  56 listings) but derives `fixed: []`, `pools: []`, so copy-catalog drops it: the ONLY such unique of 519.
  Every listing is exactly one Lesser + one Moderate "Grants <name> Affinity" (40 lines, 30 distinct). The dat
  has the pool: `UniqueConquerorJewel{Lesser,Moderate,Greater}Affinity1`, stats
  `unique_jewel_conquerors_demand_{lesser,medium,greater}_affinity_selection` (1-19 / 1-59 / 1-19) indexing the
  `Affinities` table (97 rows = 19+59+19, `AffinityTier` -> AffinityTiers Lesser/Medium/Greater, Stat1-7 the
  bonuses). We extract none of the Affinity* tables, so affixes.json renders the mods as "Grants (1–19)".
  BUILT same day (uncommitted): `Affinities` + `AffinityTiers` in config.json; `resolve-pool-sources`
  `lesserAffinities`/`moderateAffinities`/`greaterAffinities` (index = Nth row of the tier, 40/40 listings
  agree, checked against each mod's 1..N range); overlay Lesser 1 + Moderate 1 + Greater 0..1 (user:
  Greater is an optional third line). audit-pools: 30/30 observed match. Page verified on ng serve.
- ⭐ **NEW GATE `audit-published --strict`** (crawl:post step 9, before sync): fails when a LISTED unique
  derives no mods (NO PAGE) or an un-reviewed one has varying explicit lines (PARTIAL; counted directly,
  not via `poolHint`, which is 0 when the varying line sits on a minority of listings). Clear a finding
  by binding it in the overlay `mods`, or, for a unique that genuinely has no mods, overlay
  `noMods: true`: derive keeps its record and copy-catalog's `toItemMods` returns `{}` (a page with an
  empty mod block) instead of `undefined` (dropped). Tabula Rasa uses it (user, 2026-12-16: "should get a
  page with no mods"); verified at /items/body-armour/tabula-rasa. All 7 of its listings carry 6 jewel
  sockets, which no tooltip of ours renders (sockets are shown for no item).
  Before this, both losses only showed as a count (`N un-reviewed poolHints`, copy-catalog's
  `skipped N with no mod data`, which mixes in never-listed uniques) or audit-pools' non-failing
  "pool candidates" list. First run flagged exactly 6. Tabula Rasa is cleared (noMods). Three are bound
  (`resolve-pool-sources` affixGroup refs, one line each, audit-pools clean on the 1.0 listings; pages
  verified): Byrnabas (`UniqueByrnabas{Cold,Lightning}Variation*`, ref `byrnabasVariation`), The Vertex
  (`UniqueGlobal{Gem,Equipment}AttributeRequirements*`, `vertexNoRequirements`; its fixed "Has no Attribute
  Requirements" is real, a separate local line) and The Fallen Formation (`UniqueFallenFormation*`, 3 ally
  bonuses, `fallenFormationAura`). The last 2 are bound too, so **crawl:post runs clean end to end**:
  - Serpent's Egg HATCHES: an unhatched copy has the trade `incubatedItem` field (`theme: "egg"`, level 35,
    0 of 1000) and no line; a hatched one gains one of the 5 `UniqueHatchedSerpentsEgg*` "+(1–2) to Level
    of all <Fire/Cold/Physical/Lightning/Chaos> Spell Skills". Overlay count 0..1, ref
    `serpentsEggHatched`; audit-pools clean on 35 listings back to 0.5.4b. (Its Vaal cultivation pool is
    the 3 charge mods, unrelated; the user's other-site paste was an unhatched copy.)
  - The Watcher in the Dark has a VEILED suffix (`UniqueWatcherVeiledSuffix1`, domain 27) revealing one of
    11 domain-28 `UniqueWatcherVeiled*` mods (spawn tag `watcher_abyss_suffix`), shown on trade as a
    `desecrated` line (the other site's "desecrated mod reveal"). Rendered from raw Mods rows like Undying
    Hate's; ref `watcherDesecrated`, count 1.
  - When the gate stops crawl:post, run `sync:ui` by hand or the UI keeps the OLD unique-mods (the
    Byrnabas/Vertex/Fallen pages looked unbound for exactly this reason).
- **Sweep for more Demand-style losses (2026-12-16): none left.** Swept the raw Mods table for the three
  shapes: `Unique*Veiled*` slots and their reveal tags (Heart of the Well, Grip of Kulemak, Watcher), unique
  mods with index/selection/seed/hash stats (Affinities, the vivisection keystone index, timeless seeds,
  granted-notable hashes) and conditional families (`UniqueHatched*`, etc). Every one is bound in the overlay;
  the 5 extra timeless seeds (Vaal/Karui/Maraketh/Templar/Eternal) belong to no PoE2 unique (only Heroic
  Tragedy and Undying Hate exist). Scratch script: rerun the same three queries after a patch.
- ⭐ **Unique tooltips now list their BASE's granted skill (user, 2026-12-16: "yes").** Before, base
  `inherentSkills` rendered only on the base page, so The Watcher in the Dark lacked "Grants Skill: Abyssal
  Pact" (Rotwood Oar; level 18-20 by item level) and Dusk Vigil its Firebolt. `resolve-granted-skills` now
  emits `baseByUnique` ("<name>|<baseType>" -> base skills that unique's LISTINGS show; 32 on 1.0.0) and
  copy-catalog `backfillGrants` puts them FIRST in `granted.fixed` (in-game order), only onto an existing
  record, and never credits the unique on /skills (byUnique still excludes base skills). ⚠️ Evidence,
  not the dat, on purpose: a unique can grant its own skill IN PLACE of the base's (Grasp of Undeath drops
  Galvanic Field, Shattered Moon drops Shard of Winter; 0/10 listings) and no stat marks it. Also: one base
  NAME can be several rows with different skills (Shrine Sceptre 6a/6b/6c/Unique1 = Purity of
  Fire/Ice/Lightning, Impurity), so key by what the listings show, not by name alone. The desecrated header
  symbol check now accepts a singular "Desecrated Modifier" pool (the Watcher's).
- ⭐ **Relics are wired (2026-12-16, user: "add a new relics page to the uniques list").** Before this the
  5 crawled unique relics were dropped as an "unwired class". copy-catalog now has `TRIAL_ITEM_VIEWS`
  (`/items/relics`, nav category "Trials"), `CLASS_ITEM_VIEWS` = atlas + trial views drives the
  classId <-> slug lookups (`UNIQUE_VIEW_SLUG` is derived from it), and a `relics` section in /uniques.
  item-tooltip shows relics' drop level as "Item Level" like waystones/tablets (unique rows carry only
  `category`, so it matches that too, which also dropped a stray "Requires: Level 65" from tablet uniques).
  The Remembered Tales (Coffer) has no listings yet, so 5 of the 6 unique relics show.

## 2026-12-14 — 1.0.0 bucket gap-filled + 1.0 cultivated sweep DONE (ext `893d353` bucket + `9dbb0dc` cultivated/derived, ui `789d671`; ext commit split because lint-staged's prettier call overflows the Windows command line past ~80 files)
**Result:** `archive --version=1.0.0 --refetch-carried --refetch-empty --carry-from=0.5.5 --rate-margin=0.3
--no-cultivated-fallback` (~40 searches, 604 s waiting, no penalties): 16 more uniques observed on 1.0, 24 still
carried from 0.5.5 (nothing listed), 25 empty. `archive-cultivated --version=1.0.0 --rate-margin=0.3`: 47 searches,
495 listings across 39 uniques, 14 of 48 not listed. `crawl:post`: 519 uniques with mods, 510 re-observed on 1.0,
diff 0.5.5->1.0.0 +78/-9/~162; reveals: 3 still shown from the reveal (Aerisvane's Wings, The Dancing Mirage,
Thunderstep), 113 handed over. PoB reconcile rebuilt: 14 backfill / 76 range-drift / 93 crawl-only.
- ⚠️ `audit-cultivation --strict` STOPPED crawl:post once: Rathpith Globe's 1.0 pool gained two mods new in the
  1.0 dat (`UniqueMutatedVaalMinionDamageAndCritPerLife1`, `...DamageOverTimeAndDecayPerLife1`, hybrids carrying
  "Lose 4% of maximum Life per second"). Added to `vaal-cultivation.source.json` (provenance `sweep` records it).
  The audit also offered Soul Tether's `LifeDegenerationPercentGracePeriod` for the "lose 4%" line: wrong, it's
  the hybrids' shared line. Expect the same after every content patch: new `UniqueMutatedVaal*` ids = pool growth.
- Reveals retired 2026-12-24. Aerisvane's Wings and The Dancing Mirage were old names, see [pending-work](pending-work.md).
- ⚠️ **`archive` names its bucket after `config.json` `versionLabel`.** Once the label moved to `1.0.0.7` (a
  hotfix with NO unique changes), a "targeted" `--refetch-carried --refetch-empty` run opened an EMPTY
  `unique-crawls/1.0.0.7/` and started a full 536-unique crawl (~2.5 h at `--rate-margin=0.3`). User: no full
  crawl when nothing changed. **Fix: pass `--version=<bucket>`** (here `1.0.0`) to `archive` and
  `archive-cultivated`; `crawl:post` follows the crawl manifest, which the aborted run never touched. Open idea
  (unbuilt): default `archive` to the current bucket when the dat's Uniques delta is empty.
- The aborted run's useful snapshots were COPIED into 1.0.0 before deleting the folder (user's call): only
  uniques the gap-fill would search anyway (1.0.0 missing / carried / empty) that came back with listings,
  `gameVersion` set to the bucket's. 5 of 184: Belmund's Bandolier, Belmund's Bane, Cradle of Blood (missing),
  Controlled Metamorphosis, Eshtera's Path (were carried from 0.5.5). `archive` rebuilds `_trade-stats.json`
  from fresh templates over every snapshot in the bucket, so copied ones need no hand-merged templates.
- ⚠️ **Stopping the background `npm run archive:*` task does NOT stop the crawl on Windows**: npm's `node`
  child kept crawling ~10 more min. Find it by command line (`Get-CimInstance Win32_Process` for node.exe whose
  CommandLine has `resolve-unique-mods.ts archive`, run from inside a `node` script) and `process.kill` it, then
  confirm nothing is still writing to the bucket.
- `resolve:uniques` roster 838 -> 843. Aerisvane's Wings and The Dancing Mirage are still NOT in trade2's item
  list (Runeforge upgrade steps), so no crawl can reach them; PoB is their only source.

## 2026-12-13 — 1.0.0 bucket COMPLETED (one-search re-crawl of the carried/empty/missing)

User: "almost everything should be listed by now", so no enumerator pass. `resolve:uniques` (806 -> 838 trade
rows), then `archive:unique-mods -- --refetch-carried --refetch-empty --carry-from=0.5.5 --rate-margin=0.5
--no-cultivated-fallback`: 531 roster rows, 37 min (2234 s waiting), NO penalties, 39 empty (37 re-carried).
`crawl:post`: 513 uniques with mods, **491 observed on 1.0, 22 carried**; diff 0.5.5->1.0.0 +72/-9/~162.
Reveals: 88 shipped as revealed, 120 changed, **4 still await a crawl** (Belmund's Bane, Aerisvane's Wings,
The Dancing Mirage, Thunderstep). The sync log says "crawl differs from the reveal" for nearly all of them;
the report's own counts (`exiledata-ui/reveals/retirement-report.md`) are the ones to quote.
- NEW `--no-cultivated-fallback` (ext): an empty non-cultivated search normally costs a SECOND, unfiltered
  search (to keep cultivated-only uniques); this skips it. Use it on a filled market; a cultivated-only
  unique then stores empty and `--carry-from` carries it.
- ⚠️ **audit-pools failed on two RECON pools that 1.0 changed** (recon pools are trade-harvested text, so a
  reword is invisible to the dat): Heart of the Well's ES-to-Stun/Ailment-Threshold members were reworded
  under new stat ids, and The Unborn Lich's "(148–178)% increased Spell Damage with Spells that cost Life"
  became "(71–81)% more ..." (`desecrated.stat_2473828449`). Edited the three members in
  `recon-snapshots/*.json` BY HAND (no 1.0 listing carries the old ids). ⚠️ Re-running
  `make-recon-snapshots.mjs` from the old `.cache/recon` harvests would revert this: re-harvest first.
  Heart of the Well DOES have a dat grouping (`heart_unique_jewel_prefix/suffix` tags, 34+34 mods, domain
  28), contradicting resolve-pool-sources' "no clean DAT grouping" comment; affixes.json doesn't carry
  those mods, so binding it like Grip of Kulemak needs that first. Not done.
**Still owed:** `archive:cultivated` for 1.0, then `reveals:retire` (now safe: only 4 reveals left).

### 2026-12-13 (later): Cradle of Blood imported BY HAND, then DISCARDED 2026-12-14 (user: "we'll pick it up in the scan")
New 1.0 unique (Anemic Flask) NOT in our trade roster (`data/unique-items.json`), so `archive` never searched it.
A hand-written snapshot from a user-pasted 4-listing trade2 fetch worked end to end, but the user dropped it
uncommitted in favour of the next crawl. ⚠️ **The next crawl only finds it if `resolve:uniques` has added it to
the roster first**: check `unique-items.json` for Cradle of Blood before archiving. ⭐ **Method, if a user-supplied
fetch is wanted again:** derive reads every snapshot FILE in the bucket, not the roster, so a snapshot written in
`archive`'s exact shape (`reduceItem` denylist, `total`/`sampled`, `manualImport: true`) flows through
`crawl:post`; the only extra need is merging any missing stat templates into the bucket's `_trade-stats.json`
from live trade2 `data/stats`.

## 2026-12-12 (later) — listed uniques FINISHED, all PUSHED (ext `a0dd815` code, `854c457` + `96f00b6` data · ui `b66585e` + `928de93` · assets `a6cbd6a`)

Resumed the listed-only crawl with the fixed limiter:
`archive:unique-mods -- --only=<crawl-only.json> --refetch-carried --refetch-empty --carry-from=0.5.5 --rate-margin=0.5`.
29 crawled, 5 empty, 6 re-carried, 308 s waiting, **NO penalties** (the limiter fix held; the user may have
been trading). GGG had RELAXED the search limits back to `3/5s, 8/10s, 15/60s, 60/300s, 600/10800s` (launch
day was 30/300s, 600/21600s): never hard-code them, the limiter reads headers. `crawl:post` all 10 steps
clean: 476 uniques with mods, diff 0.5.5->1.0.0 = +35/-9/~110, **297 observed on 1.0, 179 carried**.
Reveals report: 74 shipped as revealed, 89 changed, 4 not in data, 6 nothing to compare, 49 awaiting a crawl.
- 8 roster uniques still have NO snapshot anywhere (new 1.0, unlisted): Alpha's Howl, Ashcaller, Collapsing
  Horizon, Daresso's Defiance, Hand of Weeping Black, Hyrri's Ire, Midnight Braid, Pragmatism.
- ⚠️ Some CARRIED uniques diff as "changed" only because 1.0 trade rewords their lines (Drillneck
  "Surpassing chance", Uhtred's Chalice "maximum Charges"): wording, not a retune. A re-crawl clears it.
- Unrendered stat ids in the reveals report (Seed of Cataclysm `explicit.stat_1133346493`, The Brass Dome
  `implicit.stat_1415421363` + `explicit.stat_1978899297`): probably new 1.0 stats missing from our trade
  `data/stats` copy. Not fixed.
- The scratch `crawl-only.json` (281 `{name, baseType}`) lived in the session scratchpad; regenerate it with
  the enumerator rather than relying on it.
**Still owed:** full `--refetch-carried --refetch-empty` crawl once endgame uniques get listed, then
`crawl:post`, `archive:cultivated` for 1.0, then `reveals:retire`.

## 2026-12-12 — 1.0.0 bucket PROCESSED as a PARTIAL crawl (since committed, see above)

**State:** the listed-only crawl reached 221/281, then hit the 6 h search cap (16494 s wait) and the user
said pause and process. NEW `archive --carry-from[=<ver>]` (PARTIAL mode, ext): every roster unique with no
1.0.0 snapshot, or an EMPTY one, takes its 0.5.5 snapshot stamped `carriedFrom`/`observedIn` (+ `emptyAt`
when it replaced a 1.0 empty); fresh snapshots with listings are never touched. Run as a carry-only pass:
`archive --only=<file containing []> --carry-from=0.5.5` (no searches). Result: 268 fresh + 220 carried =
490/504; the 14 left are new 1.0 uniques with no data anywhere (warned, exit 0; they were never on the site).
Manifest says `mode: partial`; derive emits a `carriedNote`. `crawl:post` then ran clean: 475 uniques with
mods (was 471 before the carry), diff 0.5.5->1.0.0 = +35/-10/~201 (273 re-observed, 202 carried), synced
to `exiledata-ui/data-src` + `public/data`. NOT yet: `archive:cultivated` for 1.0, `reveals:retire`, commits.
**To complete the bucket later:** `archive:unique-mods -- --refetch-carried --refetch-empty` (re-crawls the
carried + empty snapshots; fresh ones are skipped), then `crawl:post`.
- ⚠️ **The strict audits failed on PRE-1.0 listings vs 1.0 pools** (pools re-resolve from the current dat;
  GGG reworded/dropped Loreweave's and Grip of Kulemak's lines, and Rathpith Globe / Quecholli / Zerphi's
  Genesis cultivated lines from the 0.5.5f sweep). Both `audit-pools` and `audit-cultivation` now fail
  `--strict` only on mods seen at the CURRENT bucket's version; older-only misses print as "seen only
  before 1.0.0 (changed by a patch since?)". A re-crawled unique is checked as before.
- ⭐ **Limiter fixed so penalties don't recur** (trade-limiter.ts). Root cause of the 30-min penalties:
  requests the server counted but we didn't make (the user's in-game searches) were padded at the window's
  START, so they expired at once and a post-wait request walked into a still-full window. Now they're kept
  apart, assumed RECENT in short windows (<= 300 s), spread across a LONG window on first sighting (a prior
  run's hours), and re-synced up AND down on every response. And `--rate-margin` no longer touches long
  windows (`capFor`: >= 3600 s stays at >= 90%): 0.5 had halved the 600/6 h budget, which caused the 4.6 h wait.

## 2026-12-11 — 1.0.0 crawl started on launch day (FULL, not targeted), then PAUSED

**PAUSED by the user, same day:** 268 of 469 searches returned 0 listings (the in-game market was empty
too; the league had just opened). User: listing items needs a character to reach roughly Act 4 (their
recollection), so a new league has NO listings for its first stretch, however popular. Each empty result costs a SECOND search (the unfiltered cultivated
fallback), so the run hit the 600-per-3h search cap and was about to wait 2h11m. Stopped; the empty
`unique-crawls/1.0.0/` bucket was deleted (all 268 snapshots empty), manifest untouched. Left in place:
`POE_LEAGUE` = Conquerors of Wraeclast, and `data/unique-items.json` refreshed to 777 (uncommitted, ext).
**RESUMED 2026-12-12 as a LISTED-ONLY crawl** (user: "only low level things will be listed, target those").
⭐ Method for a young league: ENUMERATE the market first, then crawl only what's listed. A league-wide
`rarity: unique` search (no name), sliced by `req_filters.lvl` until each band totals <= 200, with asc +
desc pages fetched, names every listed unique: 45 searches + 225 fetches found 2414 listings / 273 uniques.
Bands that can't split (level 0: 392, level 16: 269) stay partial; the script reports them. Scratch script
(not committed): `enumerate-listed-uniques.mjs` in the session scratchpad. Then the NEW
`archive --only=<json [{name, baseType}]>` (ext, resolve-unique-mods.ts) crawls just that list; the bucket
stays partial and the run exits 1 by design. Crawled 281 (271 listed + 10 level-16 roster uniques).
⚠️ Trade's own roster lagged the market: The Honoured Dead and The Leviathan were LISTED but not in trade2
`data/items`, and `resolve:uniques` grew 777 -> 806 in a day. ⚠️ GGG TIGHTENED the search limits at 1.0:
`5/10s, 15/60s, 30/300s, 600/21600s` (0.5.5: 60/300s, 600/10800s); the limiter adopts them from headers.
Fetch 429s still hit at one fetch per 3.3s, so the enumerator needs a slower fetch pace or header-driven limits.
⚠️⚠️ **In-game trade searches share the crawl's budget** (user confirmed 2026-12-12: they searched in game
while it ran). The limiter learns of outside requests only from the NEXT response's `-state`, so at the
default 0.9 margin it drew a 30-min search penalty, then a 60 s one every 2-3 searches, and was stopped
at 163/281. NEW `--rate-margin=<0..1>` (ext): use 0.5 whenever the user may be playing/trading; the run
resumed at 0.5. Starting a crawl right after the enumerator also tripped a fetch penalty (its 225 fetches
were still in the 300 s window): leave 5 minutes between them.
**Full resume** once the market has filled in: `resolve:uniques`, then a full `archive:unique-mods`, count empties
BEFORE `crawl:post`, then `reveals:retire`. Lesson: on a fresh league, probe a handful of common uniques
(`--limit=5`) before a full run; an all-empty start burns the 3h search cap twice as fast.

- `--since 0.5.5 --plan` refused targeted mode: 926 `Unique*` affixes ADDED (a content patch always does
  this, per the split below), so it's a full crawl (`archive:unique-mods`, no flags). `POE_LEAGUE` is now
  `Conquerors of Wraeclast` (trade2 `data/leagues` gives the exact id).
- ⚠️ **The trade roster grew AFTER our 1.0 resolve**: `unique-items.json` had 771, live trade had 777
  (Nightwalker, Midnight Braid, Agnar, Greentusk, Seske's Spoon, Shiversting). Run `resolve:uniques` right
  before any launch-window crawl. The archive loads the roster at startup, so a refresh mid-crawl needs a
  second (resuming) `archive` run to pick up the new rows. Fidelio and Belmund's Bane were still not on trade.
- ⚠️⚠️ **Don't `crawl:post` a thin bucket.** `derive-mods` reads ONLY the newest bucket and skips a unique
  whose snapshot has no usable mods (`resolve-unique-mods.ts` ~L1533); copy-catalog then drops uniques
  without mods. On launch day many uniques have 0 listings (Ab Aeterno did), so deriving would pull
  UNCHANGED uniques off the site. Count the empties first; re-run with `--refetch-empty` later in the league,
  or carry the previous snapshot forward: now built as `--carry-from` (see the 2026-12-12 section).

## 2026-09-05 — FIRST TARGETED CRAWL RUN (ext `7f6d63b` + `5c47551` bucket + `c3a90d2` data · ui `b1a3228`)

**0.5.5 bucket exists: 25 crawled + 444 carried, ~4 min wall clock (186 s of it rate-limit waiting), exit 0,
no failures, every roster unique has a snapshot.** Staleness now says "archive up to date (0.5.5/Forbidden
Rites)". The 18 uniques that were empty in 0.5.4d came back empty AGAIN — two independent observations, so
treat them as genuinely unlisted, not an outage.

**Data won: 3 uniques improved, all 3 of the overlay readme's DEFERRED entries that had listings** —
Rathpith Globe 3→5 mods, The Vertex 3→5 (poolHint 2→0), The Adorned poolHint 2→0. All three were
cultivated-only in 0.5.4d. The 4 crawled for a patch-note/affix reason came back IDENTICAL, which is the
useful negative result. **Sunsplinter is NOT fixed by crawling** — see below.

### ⚠️ Two traps the first real run exposed (both now fixed)

1. **`unique-mods.changes.json` was OVERWRITTEN per diff, silently destroying patch history.** Running
   `diff 0.5.4d 0.5.5` erased the committed 0.5.4b→0.5.4d entry and the 26 structural events it fed into
   unique-retunes (279 uniques → 271). **A crawl bucket can only be taken DURING its own patch, so an
   overwritten transition is unrecoverable.** The file now holds ONE ENTRY PER TRANSITION and accumulates
   (`parseDiffHistory` migrates the legacy shape; `mergeDiffEntry` replaces only the same pair; both pure +
   tested). Its only consumer is resolve-unique-retunes.ts — it is NOT synced to the UI.
2. **A sampling fix diffs as a game change.** Rathpith Globe and The Vertex "gained" two mods each, which
   would have published an invented 0.5.5 patch note. The diff now flags `suspect: 'basis'` when either
   side was `mutatedOnly` (mods derived from cultivated items), drops it from the headline count, and
   retunes skips it. Also: `summary.carriedForward`/`observed`, because a carried snapshot diffs as
   "unchanged" only because it is the same bytes — an assumption, not a measurement. The derived
   provenance of a targeted bucket now carries `mode/carriedFrom/crawled/carried` for the same reason.

### ✅ Sunsplinter SHIPPED (ext `c2fc251` · ui `2ec1b85` + `2d1fbf0`) — and the old notes were wrong twice

Bound as **two `count: 1` pools** via dat-derived member sets (`elementalGemLevelSpread`,
`maxElementalResistSpread` in `resolve-pool-sources.ts`, the `affixGroup` pattern Atziri's Splendour
uses); the 6-row completeness is the evidence the family is whole, and a `warnOnce` fires if either stops
being 6. Detail page now shows the Evasion line + two complete 6-member pools. **Verified in the browser.**

⭐ **The generalised guard: `classify` now reports `shattered`** — a stat present in ≥90 % of listings whose
keyed mod never clears the threshold — and `derive-mods` warns loudly with ids/counts/ranges. **This was
the only loss class here that produced NO output at all.** It reports and never repairs, and says so in the
message. Suppressed once a unique has an overlay entry (same convention as `poolHint`). Verified against
real data: catches all 6 of Sunsplinter's stats, and correctly CLEARS Adonia's Ego (its `poolHint: 1` is a
genuine varying mod, not this bug — so Adonia's Ego is the one DEFERRED entry still genuinely open).

⚠️ **Found while looking at the page: multi-line pool members rendered as one run-on line.** The dat joins
a mod's lines with `\n` and `<li>{{ mem }}</li>` collapses them, so each alternative read as one
three-clause sentence. Fixed with `whitespace-pre-line` + `gap-y-2` (the gap BETWEEN alternatives must
exceed the line spacing INSIDE one). Latent since Loreweave/Grip of Kulemak; only obvious once a pool was
6-of-6 multi-line. **Building it and looking at it is what caught this — the JSON was already correct.**

### (superseded, kept for the diagnosis) Sunsplinter: the old notes were WRONG twice over

`classify` keys mods as `statId + magnitude range`. Six of Sunsplinter's seven stats appear in 20/20
listings but report the ROLLED value as a POINT range (1..1 / 2..2 / 3..3), so one stat becomes three keys
with counts like 13/6/1 and none clears the 90 % threshold. All six drop out of `fixed`; `poolHint` becomes
6. **The site shows 1 of 7 mods. Re-crawling cannot fix it** (it reproduces in every bucket, 0.5.5
included), so the overlay readme's "DEFERRED — need regenerated `fixed`" is a misdiagnosis.
**And the old fix note ("merge point rolls into the OBSERVED range 1–3") is also wrong.** Every listing is
a PERMUTATION: exactly one each of +1/+2/+3 spread over Fire/Cold/Lightning, twice. The dat says so
outright — `UniqueAdditionalElementalGemLevels1..6` and `UniqueMaximumElementalResistances1..6`, all 3!
permutations. Rendering `(1–3)` would state a different, wrong item.
**Correct fix (UNBUILT, ~1 h):** two `affixGroup(/^UniqueAdditionalElementalGemLevels/)` /
`(/^UniqueMaximumElementalResistances/)` sets in `resolve-pool-sources.ts` (same pattern as Atziri's
Splendour), a Sunsplinter overlay entry with two pools of `count: 1`, `complete: true`, and drop it from
the readme's DEFERRED list. Plus a general guard: **warn when a stat id is present in ≥90 % of listings but
no modKey clears the threshold** — that is the silent-drop signature and today it prints nothing.

## 2026-09-05 — BUILT (ext `fd15c80` code + `d4da1b1` data · ui `506b86b` — all PUSHED 2026-09-05)

Everything in the assessment below is now implemented, plus one thing the assessment did not know about.
Canonical write-up: `UNIQUE-CRAWL-DESIGN.md`'s 2026-09-05 section. New modules: `trade-limiter.ts`,
`crawl-targets.ts` (both unit-tested; suite 77 → 112 tests).

### ⚠️⚠️ `item.mutated` is a CAPABILITY flag, not "this listing was cultivated"

**The pipeline keyed its cultivation filter on the wrong field for two patches, and it was wrong in BOTH
directions at once.** Measured on the live API and both archived buckets:
- `item.mutated` is true on 280 listings across **exactly 22 uniques** in 0.5.4d, and all 22 are
  cultivation-CAPABLE (all appear in `vaal-cultivation.json`). **No snapshot in either bucket is mixed** —
  a unique's listings all carry it or none do — and trade's own `mutated:true` search returns ZERO for
  those uniques. The 0.5.4b bucket has no such field at all, so the old test was a silent no-op there.
- The real signal is **per-mod `flags:{mutated:true}`**, present in both trade shapes (131 mods in 0.5.4b,
  108 in 0.5.4d). Such items are also `corrupted`, and `mutated:true` returns exactly them.

So `deriveOne` discarded every listing of the 22 capable uniques (hence all 22 falsely `mutatedOnly` and
warned about every run) while letting most genuinely cultivated ones through. **Hateforge shipped 2 of its
5 mods** on the live site because 19 of its 20 listings were cultivated. Fixed via `isCultivatedListing`
(exported + tested); after the fix, 7 uniques have cultivated listings excluded and only 3 are genuinely
cultivated-only (Rathpith Globe, The Adorned, The Vertex). `reduceItem`'s own comment had already recorded
that 3.29.0 moved these flags inline per mod; the derive was never moved with it.

⭐ **THE LESSON: a filter that silently does nothing looks exactly like a filter that works.** This only
surfaced because I checked whether the NEW search-side filter actually bound instead of assuming it did
(Coward's Legacy: 860 unfiltered / 855 with `mutated:false` / 5 with `mutated:true`). The first sign was
an absurd result — a search that excluded cultivated items returning items that reported `mutated: true`.
**That contradiction WAS the bug; chase it rather than explaining it away.**

### What shipped

- **`trade-limiter.ts`** — one `Limiter` per policy (search / fetch / data), seeded with the measured
  defaults, **replaced by the advertised `x-rate-limit-*` rules on the first response**, at a 90 % margin,
  and **reconciled against the server's `-state` counts** so a re-run doesn't start out believing every
  window is empty. Models the 600/3 h search cap. Confirmed live: it adopts `3/5s, 8/10s, 15/60s, 60/300s,
  600/10800s` (search) and `6/4s, 12/4s, 16/12s, 100/300s, 1000/10800s` (fetch).
- **`crawl-targets.ts` + `archive --since [<ver>] [--plan]`** — `--plan` is OFFLINE and needs no cookie.
  Targets = dat Uniques delta ∪ carriers of changed/removed `Unique*` affixes ∪ patch-note-named uniques ∪
  the previous bucket's empty + cultivated-only snapshots. Everything else is copied forward stamped
  `carriedFrom`; the manifest entry gains `mode:"targeted"`. **0.5.4d→0.5.5 = 25 uniques, not 469.**
  Two refusals: an unspanned range is `covered:false`, and an **ADDED `Unique*` affix is a GAP** (a gained
  mod is not attributable offline) needing `--accept-gaps`. Measured across all 23 transitions this splits
  perfectly: content patches (0.2.0/0.3.0/0.4.0/0.5.0) added hundreds, every hotfix added none.
- **Robustness:** failures collected + retried once + listed + **exit 1**, bucket diffed against the
  roster; `--refetch-empty`; deepen-to-20 only on POOL-category variance (was firing on 118 of 451);
  stat templates re-fetched every run (the cache had no expiry, so a new bucket rendered old wording).

### Verified by running it, not by reading it
A controlled `--since --limit=3` run produced a real bucket (3 crawled + 425 carried + manifest + stats
union + the exit-1 gate), then was deleted and the manifest restored. **`--limit` deliberately refuses to
carry forward a target it didn't reach** — that would silently bake a stale snapshot in.

---

## 2026-09-05 — crawl-speed assessment (superseded by the section above; kept for the measurements)

**Where the time goes (0.5.4d bucket, 469 eligible uniques):** 451 searches + ~590 fetches (10 ids per fetch; 118 uniques
deepened to 20) ≈ 1040 requests. `throttle()` applies ONE hardcoded rule set to every request (`[3,5] [8,10] [15,60]
[45,300]`), so the 45/300 s rule binds → ≈ 1.9 h. Network time is irrelevant; it is pure waiting.

**1. Search and fetch are SEPARATE rate-limit policies, and the code pools them.** Live headers 2026-09-05 (one probe each):
- search `x-rate-limit-policy: trade-search-request-limit` · account `3:5:60` · ip `8:10:60, 15:60:120, 60:300:1800, 600:10800:3600`
- fetch `x-rate-limit-policy: trade-fetch-request-limit` · account `6:4:10` · ip `12:4:60, 16:12:60, 100:300:300, 1000:10800:1800`
- `x-rate-limit-ip-state` / `-account-state` give the CURRENT counts per window (`1:300:0` = 1 used, window 300 s, 0 s penalty).
Fetches never touch the search budget. One limiter per policy, rules AND state read from the headers (not guessed), leaves
451 searches at 60/300 s ≈ 38 min with fetches fitting in the gaps. Also model the 600-per-3 h search cap (a re-run inside
3 h of a full crawl can trip it; the code's comment guessed "60:300" and never knew about it). Keep a margin (~90 %).
`data/filters` and `data/stats` carried NO rate-limit headers.

**2. A TARGETED re-crawl set is derivable** (contradicts the old "value retunes are invisible in the dat" line in `staleness`
and in this memory): `catalog-changes.json`'s **Affixes** section records every `Unique*` mod change (unique-retunes.ts
already joins it). Target set = dat Uniques delta ∪ uniques carrying a changed `Unique*` affix (join is TEXT-based via the
crawl link, 89.3 % attributable, so state the gap) ∪ uniques named in the patch notes. For 0.5.5: 0 new uniques; 6 changed
affixes, ALL wording only (bleed-duration text ×4, "Melee Damage against Heavy Stunned", "Spell Critical"), one carrier
matched (Nazir's Judgement); notes name Chernobog's Pillar, From Nothing, Prism of Belief → ~4 searches instead of 469.
**Semantic cost the user must decide:** untouched uniques would be COPIED FORWARD into the new bucket (stamp
`carriedFrom`), so their `total`/league availability is stale. Today a bucket = a full live snapshot.

**3. trade2 has a `mutated` misc filter ("Cultivated Vaal Unique", true/false).** Searching `mutated:false` removes the
280 cultivated listings (5 % of the sample) and the 22 `mutatedOnly` uniques at ZERO extra requests. `corrupted:false` also
exists; DON'T use it (some uniques trade mostly corrupted). Full misc filter list: identified, fractured_item, corrupted,
sanctified, twice_corrupted, mutated, veiled, desecrated, crafted, foreseeing, mirrored. `trade_filters.collapse:true`
collapses listings by account (more distinct sellers per page).

**4. Robustness gaps in `archive`:** (a) a row failing after 4 retries is logged `!` and SKIPPED; the summary neither counts
nor lists failures and exits 0 (that is how the 503 window silently cost 15 uniques) → collect, retry once at the end, list,
exit 1; (b) a 0-listing result is written as a snapshot and never retried on resume (18 empties in 0.5.4d) → `--refetch-empty`;
(c) `templates()` caches `.cache/trade-stats.json` forever once fetched (absent today, so harmless now) → refresh every
archive run; (d) the deepen-to-20 `varies` trigger fires on corruption implicit/enchant differences, not just pool mods
(118/451 deepened) → compare pool categories only (`isPool`).

**5. Not code: crawl timing.** Forbidden Rites was 3 days old; The Burden of Shadows had 3 listings. An early-league crawl
bakes in thin samples and empties; wait 1 to 2 weeks. Never crawl Standard for sample depth: it holds LEGACY rolls.

**6. Bucket size, corrected:** the 22.8 MB is the 2-space pretty-print (9.6 MB compact); `extended` is 0.6 MB (only `hashes`
now), `explicitMods` 4.5 MB, `properties` 1 MB. Adding `extended` to the denylist (old backlog note) buys nothing. Git
compresses either. Separately: the extraction repo had 597 MiB of LOOSE objects and zero packs (`gc.auto` default, never ran);
a manual `git gc` would pack + delta the two buckets. Out of the crawl's scope.

**Still true:** `staleness` is warn-only in `sync:ui`, no hard gate; `/uniques/changes` unbuilt; staleness for 0.5.5 says no
re-crawl due (0.5.4d → 0.5.5, 3 transitions, 0 unique changes). Roster (trade static data, 0.5.5) = 469 eligible, 0 missing
from the 0.5.4d bucket, 29 INCOMPLETE placeholders skipped.

### Round 2 (same day): derive side, granted-skills, downstream use

**7. ⚠️ DATA BUG, offline fix: Sunsplinter (Array Buckler) publishes 1 of its 7 mods.** Trade reports six of its stats
("+N to Level of all Fire/Cold/Lightning Skills", "+N% to Maximum Fire/Cold/Lightning Resistance") with the ROLL as
`min==max` (1..1 / 2..2 / 3..3) rather than the range, so `modKey` (id + range) sees three different mods per stat, none
reaches the 90 % threshold, all six fall out of `fixed` and become `poolHint: 6`. Same in both buckets, and `data-src` mirrors
it, so the site shows only the Evasion line. It is the ONLY explicit-mod case in either bucket (scan: stat ids present in
≥90 % of clean listings with differing ranges); Heart of the Well's desecrated tiers are the other hit and are overlay-handled.
Fix in `classify`: when a stat id is fixed-present and every reported range is a point, merge into one mod with the
OBSERVED range (1–3) and flag it (`observedRange`), since the true range may be wider than the sample shows. Re-derive, no crawl.

**8. Sample size is free up to 10 and 10 is right.** One fetch carries 10 ids, so sampling 3 or 10 costs the same request.
Convergence on 0.5.4d clean listings (429 uniques): first 1 listing reproduces the full-sample fixed set for 385, first 3
for 420, first 5 for 424, first 10 for 427 (the two left are Erian's Cobble and Hateforge, both overlay). No derive-side
change to the sample; the deepen-to-20 second fetch only matters for pool review.

**9. `listedTotal`, `sampled`, `mutatedOnly`, `mutatedSampled`, `poolHint` are read by NOTHING downstream** (grep of
exiledata-ui `src/`, `scripts/`, `worker/`: zero hits; copy-catalog reads `fixed`, `fixedSegments`, `flavourText`, and the
key). So a targeted crawl's carried-forward snapshots have NO user-visible cost; the objection in item 2 is archive-internal
only. 134 uniques have `listedTotal: 10000` (the trade API caps `total`), harmless because unused.

**10. The post-crawl chain is six manual steps, unscripted.** SKILL.md documents `archive:unique-mods` → `derive:unique-mods`
→ `derive:grants` → `resolve:granted-skills` → `diff:unique-mods <prev> <cur>`, and `resolve:unique-retunes` + `sync:ui` are
not even in that list; `resolve-all.ts` excludes all of them by design. `crawl` = archive + the two derives only. One
`derive:all` (or `crawl:post`) script that runs the whole offline tail in order, with `diff` auto-picking the previous
manifest version, removes the operator-order failure mode. `resolve-granted-skills.ts` still reads the GITIGNORED
`.cache/granted-skills/` intermediate that `derive-grants` writes (hence its shrink guard, and the 70 → 0 incident); reading
the archive bucket directly would delete both the cache and the guard's reason to exist. Its provenance also carries a
`warningLegacy` field that duplicates the main warning text verbatim.
Update 2026-12-11: the chain script is BUILT as `npm run crawl:post` (`dat-export/crawl-post.ts`, ext `01d331c`):
derives, granted skills, auto-picked diff, retunes, pool sources, cultivation, both audits `--strict`, then sync:ui.
`resolve-granted-skills.ts` still reads `.cache/granted-skills/` (its `GRANTS_CACHE`).

**11. Doc drift to fix with the code:** SKILL.md line ~189 and `staleness`'s own message both say a mod-VALUE rebalance is
invisible in the dat (see item 2: it is in the changelog's Affixes section). The `pool`/`recon` tools are manual and cheap
(≤ 45 requests per pool run); nothing to change there.
Update 2026-12-11: fixed. SKILL.md (catalog-extraction, ~L226) carries a 2026-09-05 correction, and the staleness
message now says a value retune IS visible in the dat (`resolve-unique-mods.ts` ~L1968).

---

## 2026-07-31 — the staleness check is now DAT-BASED, and it says NO re-crawl is due (ext `a4f8bd6`)

**A version-label bump is NOT evidence of a stale crawl.** `staleness` compared labels, so the
data-neutral 0.5.4d→0.5.4e hotfix (whole client-data delta = one internal `MapEverUsedForFogBankOrigin`
flag, zero unique changes) nagged for a **2–3h network crawl that would have re-fetched identical data**.
It now walks `data/catalog-changes.json` over the archived→current span and reports three DISTINCT answers:
- **covered, no Uniques delta** → "no re-crawl needed", exits 0 even under `--strict` (the current state:
  archive 0.5.4d vs catalog 0.5.4e, 1 transition, 0 unique changes)
- **covered, delta** → names them (`added: The Master's Reach`, `renamed: X → Y`), exit 2 under `--strict`
- **not covered** (unknown version / chain gap / no changelog) → says so and still asks for a re-crawl.
  **"Can't tell" must never be reported as "nothing new"** — that's the failure mode the tests pin down.
Why this is exact: `catalog-diff` derives Uniques by **EXISTENCE** from `UniqueStashLayout`→`Words`.
**Two limits it states rather than hides:** a mod-VALUE rebalance on an existing unique is invisible in the
dat (read the patch notes for retunes), and a LEAGUE change is reported separately because trade listings
are league-scoped while mods are not. `uniqueDeltaFromChangelog` is exported + pure with 5 tests
(48 total), since this decision gates hours of manual work. Depends on `npm run changelog` having run.

**⇒ The "unique re-crawl is due" item that sat in the backlog all day was a FALSE ALARM.** Don't re-crawl
for 0.5.4e; do it when the check names actual uniques, or when patch notes retune one.

⚠️ **CONFIRMED BY THE USER 2026-08-26**, after I listed the crawl as pending merely because a patch had
landed: *"we only need to crawl uniques when a patch lands that contains changes to uniques. we do not
need to do it every single patch."* A patch landing is not a task — **run the staleness check and let it
decide.** ([pending-work](pending-work.md) used to call this a per-patch standing obligation; that framing is gone.)

**SHIPPED + COMMITTED (2026-07-14, commit `69df49a` in exiledata-extraction).** Full 0.5.4b crawl done:
497 snapshots archived (plain JSON, NOT gzip — git compresses/deltas + stays diffable; `.prettierignore`
covers `unique-crawls/`), derive-mods → 456 uniques / **432 with fixedSegments**, derive-grants +
resolve:granted-skills → 70 skills (up from 41). Full design + status:
`exiledata-extraction/UNIQUE-CRAWL-DESIGN.md`.

**What's built** (in `exiledata-extraction/dat-export/`, all typecheck+eslint+`node --test` green):
- `segments.ts` `transferLinks(rendered, markup)` — moves `[id|label]` keyword links from a trade
  listing's `explicitMods[].description` onto the ranged plain line (GGG's label == the plain word, so
  left-to-right label matching is robust to per-listing value churn; fails safe → undefined). Tested
  against real Atziri lines in `segments.test.ts`.
- `resolve-unique-mods.ts` split into commands: **archive** (network → reduced-raw plain-JSON snapshots
  `unique-crawls/<gameVersion>/*.json` + per-bucket `_trade-stats.json` + `manifest.json`),
  **derive-mods** (offline; classify+render + `fixedSegments` index-parallel to `fixed`; overlay-merged;
  shrink-guarded), **derive-grants** (offline; reads grants from the SAME snapshots →
  `.cache/granted-skills/*`; old network `grants` crawl DELETED), **diff <a> <b>** →
  `data/unique-mods.changes.json`, **staleness** (`--strict` gates build). `crawl` = archive+derives;
  `assemble`/`grants` kept as offline aliases. Auth (POE_COOKIE/POE_LEAGUE) required only for network cmds.
- npm scripts: `archive:unique-mods` (network), `derive:unique-mods`, `derive:grants`,
  `diff:unique-mods`, `staleness:unique-mods` (offline). `unique-crawls/` committed; ~8 MB/patch plain.
  Version auto-detected from dat provenance (`0.5.4b`). To re-crawl a new patch: `archive` (needs cookie)
  then the two derives + `resolve:granted-skills`.

**UI `fixedSegments` wiring — DONE (2026-07-13, exiledata-ui commit `5826819`, pushed).** `sync:ui`
refreshed `data-src/{unique-mods,granted-skills}.json`; copy-catalog `toItemMods` splits `fixedSegments`
alongside `fixed` into top-level `implicitSegments` + `explicit.otherSegments` (guarded: a segment is
dropped when `invertNegativeMagnitudes` rewrites the line — flatten(seg) must === display line — falling
back to plain); `collectLinkIds` now also walks `uniqueMods` so unique link ids land in `keyword-tips.json`;
`ItemMods.explicit` gained `otherSegments: LineSegments`; `ItemModsView` pads the explicit group's `segs`
index-parallel to its combined `[prefix,suffix,other,pools]` lines. **418 uniques render keyword tooltips;
all 239 distinct link ids resolve to a tip; verified in prerendered detail HTML (amber term spans).**
Shared `item-mods.ts` means item CARDS get it too.

---

## 0.5.4d refresh + hard-won rules (2026-07-26, ext `58b4305`, ui `9d5ac81`)

**The archive MUST be a denylist, never a keep-list.** `reduceItem` listed 12 fields to KEEP. GGG's
**3.29.0** turned `implicitMods` into a top-level `ItemMod[]` (same shape as `explicitMods`) and
retired `extended.mods` — the keep-list didn't name it, so a full 0.5.4d crawl archived **zero
implicits** and every unique silently lost its base implicit. **A field that was never archived cannot
be recovered by re-deriving — only by re-crawling (2–3h).** Now inverted: 11 named drops, everything
else kept. Don't reintroduce a keep-list.

**Derives read BOTH trade shapes**, switching on per-category presence (not a version flag), so old
buckets still derive byte-identically. Verified: re-deriving 0.5.4b changed exactly 2 of 456 entries
(both intended overlay edits). GGG's developer docs describe the **Public Stash** schema, not trade2
(docs type `enchantMods` as `string[]` and `ItemMod` as description+flags only, while trade2 returns
`hash`/`mods[].magnitudes`/`extended.hashes`) — use the changelog for *direction*, a live response for
*shape*, and parse defensively.

**Other fixes:** raw stat hashes no longer publish (31 blank/raw-id lines were LIVE; relics self-fixed
via new `sanctum.*` templates; `renderMod` falls back to listing text only when every magnitude is
min==max) · diff compares lines as a SET (GGG reordered belt implicits → 10 phantom "changes") ·
`archive` skips the 29 `INCOMPLETE` placeholders (they 405 every crawl) · `resolve-granted-skills`
gained a shrink guard after silently writing 70 skills → 0 from an empty gitignored cache ·
`sync:ui` now prints `[staleness]` · the `unique-crawls/` prettier-ignore had to move to
`dat-export/.prettierignore` (both `format:check` and lint-staged run with cwd=dat-export, so the
repo-root pattern never bound).

**Operational:** a GGG-side 503 window silently cost 15 uniques on the first pass — **always diff
snapshot count against the roster before deriving**. Bucket is ~21.8 MB (over the doc's 10–15 MB);
consider adding `extended` to the denylist next patch, its `hashes` duplicate the per-mod `hash`.
Final: 469/469 archived, 450 uniques with mods, 438 with tooltips, 0.5.4b→0.5.4d `+0/-6/~24`.

**LEFT TO DO:** (1) **`/uniques` LIST-page tooltips** — the detail page + cards are done, but the
`/uniques` browser renders `uniques.json`'s plain `mods` strings (line-clamp-2), which carry NO segments;
adding them means emitting segments into `uniques.json` and rendering keyword-line under truncation (low
value, deferred). Update 2026-12-11: DONE in effect. The `/uniques/:section` browser renders each unique
through `app-item-tooltip` (ItemModsView, same as the detail page), and the served `public/data/uniques.json`
carries `otherSegments` on 453 uniques. (2) `/uniques/changes` page from `unique-mods.changes.json` (needs a 2nd patch bucket).
(3) wire `staleness` into CI. See [equipment-page-revamp](equipment-page-revamp.md), [uniques-feature](uniques-feature.md),
[gem-tooltip-stat-coverage](gem-tooltip-stat-coverage.md), [spirit-reservation-gap](spirit-reservation-gap.md).

---
_Original plan below (superseded by the above)._

**Full design: `exiledata-extraction/UNIQUE-CRAWL-DESIGN.md`.**

**Root problem** (in `dat-export/resolve-unique-mods.ts`): the crawl fuses network + transform —
`crawlUnique` fetches trade listings and immediately `classify()`s, persisting only the derived
`fixed`/`fixedStats`/`pools` to a **gitignored, machine-local** `.cache/unique-mods/`. The raw
listings are dropped. So (1) every new field needs a re-crawl (tags, keyword markup, granted-skill
levels all hit this); (2) `grantsCrawl` re-crawls the WHOLE roster a second time just for
`item.grantedSkills` — a field the mod crawl already fetched and discarded; (3) no durable archive,
no patch history, no patch-drop staleness signal.

**Immediate trigger:** unique mod lines have no keyword tooltips because the trade
`item.explicitMods[].description` markup (`[Intelligence|Intelligence]`, `[Presence]`, `[HitDamage|Hit]`)
is stripped at render time. The markup IS in the crawl — it's an early-transform loss, not missing data.

**Agreed design — archive-first, patch-versioned:**
1. **Raw archive** — one crawl writes a *reduced-raw* snapshot per unique into `unique-crawls/<gameVersion>/`
   (append-only; a new patch = new bucket = the history). Keep explicitMods+description(markup)+hash+mags,
   extended.mods (implicit/enchant), grantedSkills, requirements, properties, flavourText; drop price/
   account/tokens/socket-art. Stamp {gameVersion (dat provenance), league (trade), crawledAt}. **Storage:
   commit gzipped now (~10-15MB/patch), migrate raw→R2 later if it grows.**
2. **Derive (pure, no network)** — `derive-mods` → `unique-mods.json` (+ emit `fixedSegments` by keeping
   the `[id|label]` markup through render); `derive-grants` → the granted-skills byUnique map (levels
   kept). **Delete `grantsCrawl`** — grants derive from the same archive.
3. **Diff** `<vA> <vB>` → added/removed uniques + per-unique mod deltas → a `/uniques/changes` page
   (mirror the existing `/passives/changes` semantic diff).
4. **Staleness** — compare archive's gameVersion/league to current (dat provenance / trade league);
   warn at build time now, CF Cron later. Crawl stays manual (needs trade cookie).

**Migration:** one manual re-crawl (trade cookie) populates the durable archive AND = patch snapshot #1
AND unlocks tooltips + granted-skill levels AND halves future crawl load.

**Downstream UI wiring once `fixedSegments` exist:** copy-catalog `toItemMods` carries `*Segments` for
implicit/explicit.other/corrupted; `catalog.models.ts` `ItemMods.explicit` gains `otherSegments`;
`item-mods.ts` passes `segs` to the explicit render group (today it omits them). Then `/uniques` + item
detail get glossary tooltips on unique mods. See [equipment-page-revamp](equipment-page-revamp.md), [uniques-feature](uniques-feature.md).
Also audit other trade-backed resolvers (resolve-granted-skills.ts) for the same discard-too-early smell.

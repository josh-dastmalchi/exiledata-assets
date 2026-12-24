---
description: "Unique random-mod pools BUILT (overlay-authoritative + DAT member sets). Vaal Cultivation SHIPPED 2026-08-26 (48 uniques, 191 pool members, no crawl needed) - the dat DOES carry the mutation rule via Incursion2MutatedUniqueModsClient. 2026-11-16: every pool complete (Against the Darkness = UniqueJewelRadius), cultivated sweep + lossless pool + audits built, `npm run crawl:post` after any crawl; all pushed."
type: project
updated: 2026-12-24
---

# Unique pools & Vaal cultivation

## 2026-12-24: unique lines, requirements and history after the accuracy audit

- **A unique's text is the game's, not trade's.** A trade template has one fixed wording and a scope tag ("(Local)"); the game
  words a line by its value. `unique-lines.ts` takes the listings' text and writes the ranges back in, using a copy that did not roll 1
  (plural). It falls back to the template when the listings cannot settle it.
- **Requirements are the unique's own**, read from the listings (`requirementsOf`: lowest level seen, then the attributes most
  uncorrupted copies agree on). The base's drop level was wrong on 97 pages. The game prints no level below 5 and no attribute
  below 8, and a "% increased Attribute Requirements" mod rounds down.
- **Several hidden-at-zero mods** are promoted together when EVERY loose mod can roll 0 (Erian's Cobble), and a common range wins
  over a wider second one of the same stat (Loreweave with a Ventor's Gamble).
- **History drops our own sampling:** `comparableLines` ignores a line half of the other bucket's copies carry, and pool rolls. A dat
  retune is dropped when the 0.5.x crawl already had the "after" range. "Added" and "changed" in one patch = only "Added".
- **Two bases can share a name** (Thunderstep, Calgyra's Arc, Sorrowshroud): `unique-base.ts` picks the row by
  `Expedition2VerisiumCrafts.OriginalBaseType`.
- **Weapons can hide elemental damage** in an implicit without text (Cultist Bow, Fury of the King): `weapon.elements` in
  base-items.json; `damageMin/Max` is physical only.
- **Keystone pool = ids starting `passive_keystone_`** (38). The table also holds Atlas and Genesis Tree keystones.
- **Spawn weights are an ordered list, first match decides**, and a 0 can block. `affixes.json` keeps the list as `spawnOrder`
  where that matters; the site tests per base (`canRoll`). Bow went from 172 to 144 mods.

## 2026-11-16 (final): every unique pool is complete; PUSHED (ext `01d331c`, ui `b41f9b4`, deploys live)

- ⭐ **`npm run crawl:post`** (`dat-export/crawl-post.ts`) = the whole offline tail after a crawl, in order,
  stops on first failure, both audits `--strict` BEFORE sync:ui. Use it; never run the steps by hand.
- **Pool members key by stat id + RANGE now** (`reconPool`). Two traps it fixed: (a) a listing can report a
  mod's magnitudes as a multi-range BLOB and renderMod realigns by the rolled value, which FAILS when the
  unique scales rolls (Unborn Lich's "(60–80)% increased Desecrated Modifier magnitudes"); 5 Lich lines were
  live with another mod's range. (b) one stat id can be two mods at different ranges (Heart of the Well
  Cooldown 2–3/10–18, Skill Effect Duration 3–8/10–15; Lich Spirit 35–50/40–60). HotW 70 → 72, Lich 25.
  `audit-pools` now checks trade-enumerated pools by exact id+range (falls back to the exact line because
  trade RE-HASHES stat ids between patches).
- ⭐ **Against the Darkness = dat `UniqueJewelRadius*` (23).** (Since 2026-12-24 affixes.json has the prefix, plus `radius`.) It rendered radius mods WITHOUT the
  "Small/Notable Passive Skills in Radius also grant" prefix, which is why every text search said "not in
  the dat" ([dont-declare-data-absent](dont-declare-data-absent.md) again). Small vs Notable = **`Mods.RadiusJewelType`** (1 Small,
  2 Notable, 3 other). FOLLOW-UP DONE (same day, uncommitted at time of writing): the column is now in
  config.json's Mods columns and resolve-pool-sources reads it from the RAW table (`read('Mods')`), NOT
  via affixes.json, so the diffed Affixes section gains no field (no phantom-diff, see [patch-diff-feature](patch-diff-feature.md)).
  Re-extracted to scratch first: 187/188 tables byte-identical, Mods differs only by the new column.
  Update 2026-12-11: committed and pushed as ext `f4ddeda` (on origin/main).
- ⭐ **Megalomaniac = `passives:instillable`** (874 = every PassiveSkill a BlightCraftingRecipe produces,
  read from the dat in resolve-pool-sources). Its notables are ENCHANT lines ("Allocates [Notable]",
  `enchant.stat_2954116742|<graphId>`); all 70 distinct ones on 40 listings have a recipe, < half of all
  notables do. Overlay: count 2–3, name "Instillable Notable", template "Allocates [Notable Passive]".
  Every archived listing has exactly 2, but 3 IS real (user, 2026-11-16): the crawl sorts price-ascending,
  so the cheap 2-notable copies fill the sample. ⚠ General lesson: a cheapest-first sample can never
  show a pool's UPPER count bound; don't tighten a max from "never observed" alone. `audit-pools` now
  counts an enchant line as a pool mod when it fits that unique's pool template (isPool skips enchants).
  UI: `poolInline` prefixes a templated line with its count when ≠ 1; item-detail shows "N possible"
  (memberCount) for a pool with no listed members.
- `unique-retunes.json` had not been regenerated since `91b56c5` (uniques dated by obtainability), so 32
  stale retunes at 0.1.1/0.3.0 were live. Fixed by the first crawl:post run.

## 2026-11-16 (trade-cookie work): COMMITTED, NOT pushed

Update 2026-12-11: pushed with the final section above (ext `b5b7d19`, `1248214` are on origin/main).

- ⭐ **`npm run archive:cultivated`** (network, ~47 searches, ~6 min) → `dat-export/unique-cultivated/<ver>/`;
  **`npm run audit:cultivation`** (offline) compares to the authored pools. First run 0.5.5f: 974 listings,
  all 48 roster uniques seen, none outside the roster, audit clean after adding ONE omitted mod each to
  Greed's Embrace, Corona of the Red Sun, Glimpse of Chaos, Serpent's Lesson, Quatl's Molt (191 → 196).
  League-wide `mutated:true` now totals 10000+ (was 92 in Sept), so the per-unique pass is always needed.
  Re-run both after a patch that touches Vaal uniques.
- ⭐ **`pool` is now LOSSLESS for multi-mod pools**: one `count` group "at most K-1 of the known ids".
  Verified: Heart of the Well at most 4 of 70 → 10000, at most 3 → 0 (= complete against live listings);
  Unborn Lich rebuilt from scratch in 3 searches (24 live members vs 25 committed; left as is). `--lossy`
  = old NOT-frontier. A 70-filter count group is accepted by trade2.
- **`probe "<name>" [key=true|false|any] [--stat=id:min:max] [--count-max --count-ids]`** for testing what
  a filter does. Findings: Grip of Kulemak's bare listings (2 fixed mods only; 4 of 20 today) are NOT
  veiled / desecrated / unrevealed, and `pseudo_number_of_*_mods` returns 0 for uniques in both directions,
  so NO trade filter separates them. **RESOLVED (user + archive): Grip rolls 0 to 4 MODS** (the old
  "2 to 7" counted trade LINES; hybrids are two lines; all 40 archived listings decompose to 0, 3 or 4).
  Overlay fixed, committed (both repos 3 ahead, unpushed). ⚠️ A pool `count` is MODS, never lines.
  Its art has 5 states `Art/2DItems/Rings/Uniques/TokenOfPassage01-05` (in ItemVisualIdentity), one per
  mod count; only 01 is in exiledata-assets. Showing the variants is UNBUILT (offered to the user).
  "PassageUnique" = Token of Passage, the ring's internal name.

## 2026-11-16 (end of session): first commits: ext `3d58959`, ui `511e87a`

- Also in those commits: **Split Personality** = pick-one of 6 class starts (`^UniqueJewelSplitPersonalityClassStart`,
  ref `classStarts`); **Controlled Metamorphosis** = ring size, 8 names from the stat description of
  `local_jewel_variable_ring_radius_value` (ref `jewelRingSizes`). ⚠️ I REPLACED its authored
  "1 to 3 Notable Passive" pool: 0 of 40 archived listings carry a notable. **User confirmed it is right:
  the 2-3 notable jewel is Megalomaniac** (the old binding was a mix-up between the two Diamonds). Audit now reports 0 un-reviewed uniques.
- NEXT (need the trade cookie, do before 1.0 on 2026-12-11): Grip bare-listing probe (~3 searches), the
  48-search `mutated:true` cultivated sweep, the `count`-group lossless enumeration test.
  Update 2026-12-11: all three DONE before 1.0 (ext `b5b7d19` sweep + lossless pool + probe, `1248214` Grip).

## 2026-11-16 (later): offline fixes BUILT in exiledata-extraction (the "uncommitted" notes below are stale)

- Grip bound to `^PassageUnique(Kurgal|Amanamu|Ulaman)` (92, user-confirmed all three liches); its recon
  snapshot deleted. Loreweave's `Kulemak` exclusion dropped (52 → 67): those are Loreweave's copies of
  Grip's mods, 4 were on archived Loreweave listings.
- Loreweave `UniqueLoreweave*BigRange` (29 ids) = the same mods at a widened range when a Ventor's Gamble
  is involved. User, 2026-11-16: a Loreweave **costs 60 unique rings to make and rolls 3 ring mods** (user-confirmed; pool count 3 is right); how many Ventor's it
  takes for the wide range is unknown, so the copy claims no count. Emitted as
  `loreweaveRings.alternative { label: "With Ventor's Gamble", byMember }`; copy-catalog `resolvePool`
  turns it into `ResolvedPool.memberAlt` and item-detail renders it as a muted line under the member.
  Built + synced to exiledata-ui, verified on the dev server, uncommitted in both repos.
  Another site's "95 potential mods" = 67 members + 28 wide texts. Eventide Petals' -3..3 line: confirmed real.
- ⭐ `npm run audit:unique-pools` (`audit-pools [--strict] [--verbose]`): overlay pools vs every archived
  listing, zero searches. **Run it before any `pool` recon and after any pool-source change.** Now clean.
  Still open from its output: Split Personality (un-reviewed, class-start pool), Controlled Metamorphosis
  varies by "Only affects Passives in <size> Ring" (an unauthored second pool?), Grip 16/40 bare listings.
  Update 2026-12-11: all three resolved in the sections above (class-start pool, `jewelRingSizes`, Grip 0 to 4 mods).
- `classify` promotes a hidden-at-zero mod to fixed only when it is the sole non-fixed pool-category stat
  (`zeroHidden`). Hit Adonia's Ego and Eventide Petals ("Ice Crystals ... (-3–3)%", 12/20: lower than a
  uniform -3..3 roll predicts, flagged to the user as unconfirmed).
- ⭐ Cultivation eligibility IS in the dat: the orb's own text is "Replaces up to 2 modifiers on a Corrupted
  [UniqueCulture|Vaal Unique] / Replaces other Uniques with a Corrupted Unique of the same Item Class", plus
  ClientStrings `ItemErrorIncursionReplaceUniqueCorruptedNonVaal`, `ItemErrorIncursionAlreadyMutatedUniqueMods`.
  So the roster should equal UniqueOrigins Vaal (48), but only 39 of our authored 48 are Vaal culture: 9
  authored are not (Seed of Cataclysm, Plaguefinger, Bloodbarrier, Serpent's Lesson, Serpent's Egg, Belly of
  the Beast, Cornathaum, Shackles of the Wretched, The Flesh Poppet) and 9 Vaal ones are unbound (Arakaali's
  Gift + 8 not on trade). **RESOLVED by the user 2026-11-16: the 9 non-Vaal ones CAN be cultivated (they
  searched trade) and Arakaali's Gift CANNOT. So culture is NOT the roster; the authored roster stands.
  Never reconcile it to UniqueOrigins.** Recorded in `vaal-cultivation.source.json` provenance.

## 2026-11-16 scanner review: the findings behind the above (offline only, no live probes run)

- ⭐ **Grip of Kulemak's pool IS in the dat: `^PassageUnique` = 92 `item/unique` affixes** (Kurgal 32,
  Amanamu 30, Ulaman 30; 12 are two-line `Hybrid` mods). 56/56 committed recon members and 48/48 mods ever
  archived match it by text. The committed `gripKulemak` recon pool (`complete: true`) is short and partly
  wrong: 7 members sit in the 0.5.4b bucket but not in the pool, ~17 more were never seen on trade, and 12
  carry a wrong range/sign (trade splits a hybrid into two stats and the recon rendered the shared
  magnitudes: "1 to Maximum Endurance Charges", "1% increased Cast Speed"). Fix = an `affixGroup` in
  `resolve-pool-sources.ts`. Open with the user: one pool of 92, or per-lich?
- Grip's sample went bare: 0.5.4b = 20/20 listings rolled, 0.5.4d/0.5.5 = 16/20 with only the 2 fixed mods.
  Hypothesis (unverified): `veiled:false` stopped excluding unrevealed copies at the 3.29.0 shape change.
- Cultivation has no evidence loop since the search sends `mutated:false`: only 11 of 48 roster uniques were
  ever observed cultivated (36/40 observed mods match the authored pool, 3 are keystones, 1 real miss on
  Rathpith Globe: "Non-Channelling Spells have #% increased Critical Hit Chance per 100 maximum Mana").
  Arakaali's Gift is Vaal culture but not in the roster; 9 roster uniques are not Vaal culture.
- Unreviewed since July: Split Personality (publishes 0 mods; count-1 class-start pool), Adonia's Ego (not a
  pool: a `-1..1` range hidden when it rolls 0; rule = a non-fixed mod whose range includes 0 is fixed).
- Heart of the Well / Unborn Lich: nothing observed outside the committed pools; always 4 pool mods.

Unique random-mod **pools** feature — the redesign in `exiledata-extraction/UNIQUE-POOLS-DESIGN.md` is
now **BUILT & committed** (extraction `d90fce2`, exiledata-ui `fe15fe0`; both on `main`, NOT pushed).

**Architecture shipped (the durability model the user insisted on):**
- **Overlay is the sole authoritative source of pools.** `data/unique-mods.overlay.json` carries
  `pools:[{ count: <num|{min,max}>, name, ref? , values?, complete, template?, withReplacement? }]`.
  Which unique maps to which pool is OUR identification and lives only here — survives re-crawl/re-extract.
- **Crawl demoted to advisory.** `resolve-unique-mods.ts` `classify()` now emits a `poolHint` number
  (was authoritative `random[]`); `assemble()` sets `pools` ONLY from the overlay, deletes `random`,
  clears `poolHint` on reviewed (overlay) uniques. Its heuristic was wrong >1/2 the time.
- **Member sets refreshed from the DAT via `ref`.** New `resolve-pool-sources.ts` → `data/pool-sources.json`,
  keyed by the overlay's `ref` (`passives:notable`=1800, `passives:keystone`=86 (38 since 2026-12-24), `skills:curse`=15,
  `skills:activeSpirit`=734, `magesLegacy`=14, `biomes`=13, `azmeriSpirits`=9). Refreshes member TEXT per
  patch, never the binding. Added `PassiveSkills`/`UniqueMagesLegacy`/`EndgameMapBiomes` to config;
  `resolve:pool-sources` npm script; added to `sync-ui-data.ts` FILES.
- **UI:** `catalog.models.ts` `ResolvedPool`; `copy-catalog.mjs` `resolvePool()` resolves values/ref,
  derives `kind` (≤5 members = inline `variants`, else `pool`; affixes:* → `/mods/<class>` link);
  `item-mods.ts` `poolInline()` compact line; `item-detail.html` "Random modifier pools" section lists
  members / links. Replaced the lossy "N random {pool} modifiers". 16 uniques render pools.

**Fully sourced from game data:** Rite of Passage → 9 Azmeri spirits (from `stat-translations.json`
possession `fmt` lines; template "Possessed by Spirit Of The [Azmeri Spirit] for (10–20) seconds on use").
Morior Invictus → 3 of 10 socket mods (hand-listed `values`; they're `item/unique` affixes family
`SoulCore` modType `*PerSocketable` — the game has 14 such, our 10 is the user's subset, no dat signal
splits them). Doc-verbatim `values`: Flesh Crucible downsides (6), Unborn Lich granted skills (5).

**UPDATE 2026-07-26 (ext `58b4305`): only ONE pool is still incomplete.** The Desecrated trio (Grip of
Kulemak / Heart of the Well / Unborn Lich) + Loreweave were resolved earlier via `recon-snapshots/` and
a DAT id-grouping. This session closed two more as DAT affix-id groupings in `resolve-pool-sources.ts`
(generalized into an `affixGroup()` helper): **Atziri's Splendour** = `^UniqueAtziriSplendour` (7
members — the complete Armour/Evasion/ES combinatorial set; the anchored prefix excludes the
Vaal-mutated flat-defence copies) PLUS a **second pool the overlay was missing entirely**, Soul Core
Slot = `^UniqueLocalSoulCoreAlsoGainBenefitsFrom` (4, all seen live on 20/20 listings); and **Darkness
Enthroned** = `^LocalItemBenefitSocketableAsIf.*Unique__\d+$` (5 slots — the `Unique__` suffix is what
separates them from identically-worded BASE implicits on amulets/rings/belts).
LESSON: its authored template ("Gains defences as though it **were** a…") was factually wrong — the
game says "This item gains bonuses from Socketed Items as though it **was** a Shield". Searching the
authored guess found nothing; searching the archived listings found it. **Verify pool identifications
against real listings, not the overlay's prose.**

Update 2026-12-11: CLOSED 2026-11-16, Against the Darkness = dat `UniqueJewelRadius*` (ext `986d82a`); see the top section.
**Still incomplete — ONLY Against the Darkness (Time-Lost Transform).** Its real mods are
"Notable/Small Passive Skills in Radius also grant \<stat\>", which are **not an affix family** (0 hits
across all 8 domains in affixes.json). 15 such templates exist in `stat-translations.json` but cover
projectile speed/AoE/curse magnitude, while live listings show max resistances, freeze/shock duration
and flat life/mana. So neither a DAT id-grouping nor a recon NOT-frontier enumerates it — needs its own
investigation. (Superseded pending list:) Grip of Kulemak, Heart of the
Well, Loreweave, Unborn Lich desecrated pool, Darkness Enthroned (Armour Slot), Atziri's Splendour
(Defence), Against the Darkness (Time-Lost). **Key finding:** Grip of Kulemak / Heart of the Well are
NOT the desecrated resistance pool (that's a separate 197-affix set of Ulaman/Amanamu/Kurgal resistance
mods) — they're curated `item/unique`-domain affixes (no spawn tags, no grouping field), so membership
must be **hand-sourced** (user pastes lists → I text-match to `item/unique` affixes for exact wording +
ranges) or **recon-crawled** (`resolve:unique-mods -- recon "<name>"`, needs `.env` trade creds).
`NecropolisUniqueCrafts` (design's candidate) is a DEAD END — its `.datc64` was stripped from the PoE2
bundle. Time-Lost deferred: `AlternateTreeVersions` has no `Id` column (schema mismatch) — needs the
real columns before `resolve-pool-sources` can add a `timeLost` ref.

**Gotchas for a future session:**
- The per-unique crawl cache (`.cache/unique-mods/`, gitignored) is EMPTY on a fresh checkout, so bare
  `assemble` would shrink `unique-mods.json` and the safety rail refuses. To apply overlay edits WITHOUT
  a network re-crawl I used a scratchpad migration that re-runs the new assemble transform seeded from the
  existing `unique-mods.json`. A real `crawl` repopulates the cache and `assemble` works normally.
- Regen loop after an overlay edit: `resolve:pool-sources` (extraction) → migration (or `assemble` after a
  crawl) → `sync:ui` → `npm run catalog` (exiledata-ui) → verify slice in `public/data/items/<view>.json`.
- ⚠️ STALE: this used to say extraction `typecheck` was red at `resolve.ts:934-935` (ComponentCharges).
  **Verified CLEAN 2026-08-26** — those errors are gone; do not repeat the claim.

## 2026-08-26 — Vaal Cultivation: the "no enumeration signal" claim was WRONG (investigated, not yet built)

⚠️ **This memory and `UNIQUE-POOLS-DESIGN.md` both said there was no clean signal. There are TWO, and
one of them was already sitting in our own archive.** Another [dont-declare-data-absent](dont-declare-data-absent.md) instance.

1. **The dat HAS the mod set.** 232 affixes match `/MutatedVaal/` in `data/affixes.json` (202 carry the
   `mutatedunique_vaal` implicitTag; all 232 are `domain: item` / `generationType: unique`), with full
   text + ranges + lineSegments. **But there is NO per-unique binding**: the raw `Mods` rows have empty
   `SpawnWeight_Tags`, empty `Tags`, empty `CraftingItemClassRestrictions`. **So the dat gives the WHAT,
   and only listings give the WHICH-UNIQUE.** ⚠️ I claimed here that the 28 `HandWraps…` ids were
   Facebreaker's dedicated subset — WRONG, and disproved later the same day: Facebreaker is Stocky Mitts,
   no base or unique uses a Hand Wraps base, and those 28 are Stonefist transforms ([stonefist-mod-transforms](stonefist-mod-transforms.md)).
2. **Trade listings carry an item-level `mutated: true` boolean** — and it is ALREADY in the archive:
   280 of 5697 items across **22 uniques** in `unique-crawls/0.5.4d`. It survived only because
   `reduceItem` is a denylist ([unique-crawl-pipeline](unique-crawl-pipeline.md)); the `0.5.4b` bucket (keep-list era) has **0**.
   The cultivated mods sit INLINE in `explicitMods` with `domain: "explicit"` — there is no separate
   field, so the flag is the only discriminator.

⚠️ **NOTHING in the code reads that flag** (`resolve-unique-mods.ts` `buildQuery` filters only
`identified`/`veiled`), so cultivated listings feed base-mod derivation today. Sorted price-ascending,
cheap cultivated copies fill the whole sample: for **all 22** of those uniques, 100% of sampled listings
are cultivated. The `fixed` core survives (cultivation swaps/adds a line or two, so the base families
still intersect) — so this is **incomplete base data + poolHint noise, not 22 wrong pages**. That noise
is exactly the "false pools" the design doc blamed on cultivation.

**Offline classification works**: normalising listing text (strip `[id|label]` markup, digits → `#`) and
matching the dat set identifies **18 distinct cultivated mods across 10 of the 22** uniques, typically
1-2 per item — e.g. Snakebite = IncreasedEvasionForJewel + PoisonStackCount on 10/10 listings. ⚠️ The
other **12 flag `mutated:true` but match ZERO dat lines** (Atziri's Rule, Snakepit, Zerphi's Genesis,
Soul Tether, Rearguard, Apep's Supremacy, …) — unexplained; resolve before trusting a derive.
⚠️ Hateforge and Rathpith Globe, the design doc's two named cultivation artifacts, have **0 mutated
listings** in the bucket — that identification is unconfirmed.

**User's scoping call (2026-08-26): crawl ONLY the uniques that can carry these mods, no full re-scan.**
The enumerating query is `misc_filters.filters.mutated: {option:'true'}` (user-supplied):
`{"query":{"status":{"option":"securable"},"stats":[{"type":"and","filters":[]}],"filters":{"misc_filters":{"filters":{"mutated":{"option":"true"}}}}},"sort":{"price":"asc"}}`

### The dat DOES carry the mutation rule — `Incursion2MutatedUniqueModsClient` (checked 2026-08-26)

The orb's base item is **`Metadata/Items/Currency/CurrencyIncursionMutateUnique`** (= Vaal Cultivation
Orb). The `Incursion` codename is what makes the relevant tables findable — same codename-not-residue
trap as `Blight*` in [amulet-instilling-recipes](amulet-instilling-recipes.md).

⭐ **`Incursion2MutatedUniqueModsClient` = 1 row, `Id: "OriginalMods"`, `Mods: 242 foreignrows` — the
mods a Vaal Cultivation Orb is allowed to REPLACE.** With the 232 `*UniqueMutatedVaal*` mods as the
replacements, that is both halves of the swap, from game data. **NOT in `dat-export/config.json`** — it
had never been extracted. (Read straight from the bundle: schema variant `validFor=2`, width matches.)
2 of the 242 are themselves MutatedVaal-named, so a cultivated mod can be re-cultivated.

**Still no unique→mods table in the dat** (that mapping only ever comes from the trade crawl), so the
roster is DERIVED: join OriginalMods' rendered lines to our crawled `unique-mods.json` text.
⚠️ **Match on the EXACT rendered range, not digit-normalised text** — normalising digits collapses
`UniqueIncreasedLife15` into "#% increased maximum Life" and the derivation blows out from 104 uniques
to 369 (useless). Exact-range (strip `[id|label]` markup, unify en/em dashes, keep the numbers) gives
220 distinct lines from the 242 ids and:

| tier | uniques | recall vs the 22 observed-cultivated |
|---|---|---|
| ≥1 OriginalMod matched | **104** | 21/22 |
| ≥2 matched | **45** | 19/22 |
| ≥3 matched | 22 | — |

**45 at n≥2 lines up with the domain expert's "~48"** — independent corroboration of both numbers.
93 of the 120 matched OriginalMods map to exactly one unique; the n=1 tail is inflated by ~10 genuinely
shared mods (`UniqueItemFoundRarityIncrease10` and `UniqueManaRegeneration23` each sit on 8 uniques),
so **n=1 is a superset with noise, not a roster**. Hateforge AND Rathpith Globe both appear, which
does corroborate the design doc's two named cultivation artifacts after all.
⚠️ **The one miss is `The Adorned` (Diamond) — a JEWEL**, whose observed cultivated mods
(`IncreasedArmourForJewel`, …) are additions, not replacements of an OriginalMod. So "carries an
OriginalMod" is not the whole rule; jewels look like a separate case. Don't assume the derivation is
complete for jewels.

**Ruled OUT after checking (don't re-search these):** `IncursionUniqueUpgradeComponents` (11 rows) is
the **Vial** mechanic, unrelated — Story of the Vaal ← Vial of Fate, Apep's Slumber ← Vial of
Awakening, the 3 Tempered Flesh/Spirit/Mind ← Vial of Transcendence, etc.
`Incursion2CorruptionCurrencies` (3 rows) = the Orbs of Sacrifice. `BlightCraftingUniques` (7 rows) is
PoE1 residue (Cowl of the Thermophile/Cryophile/Ceraunophile, The Stampede, Breathstealer, Sporeguard,
Replica Stampede) — genuinely dead here, unlike `BlightCraftingRecipes`.
**Currency items have NO `.ot`**: 8040 `.ot` paths in the bundle index, **0** under
`metadata/items/currency/` — verified against the path index, so this is real absence, not a fetch miss.
⚠️ The bundle cache under `dat-export/.cache/<build>/` holds only the `balance.datc64` bundles, so a
`tryGetFileContents` miss on a non-dat path proves nothing on its own — check the index.

⚠️ **Adding these tables to `config.json` re-arms the config-growth changelog regression** — run
`npm run backfill:chain -- --stale --restore` before any `npm run changelog`. See [pending-work](pending-work.md).

### 2026-08-26 (cont.) — the user's dump CLOSES it: no crawl needed at all

The user supplied a dump of PoE2's claimed data for the cultivable uniques. **It parses to exactly 48
uniques** — matching the long-standing "~48" figure — as `<InternalId>\n<DisplayName>\n<mod lines…>`.
⚠️ Parsing tell: 9 entries have an internal id EQUAL to the display name (Rearguard, Plaguefinger,
Snakebite, Powertread, Quecholli, Snakepit, Drillneck, Cornathaum, Hateforge), so a naive block split
yields 57, not 48. Split on "line equals a known unique name", then drop empty blocks.
Internal ids are the art/model directory names (`SoulTether`, `TrialmasterJewel` = The Adorned,
`Vivisection` = Flesh Crucible, `AtziriStaffBlood` = Atziri's Contempt, `Crest06` = Rise of the Phoenix,
`TheSkinThief` = The Flesh Poppet).

⭐ **The dump decomposes cleanly against the dat: 430 lines → 220 OriginalMods + 179 MutatedVaal, 31
neither.** So each unique's block is *base mods + its cultivation pool*, and both halves resolve to dat
mod ids. **That is the whole feature, buildable with ZERO crawl** — store each pool member as a dat mod
**ID**, and text/ranges/lineSegments regenerate from `affixes.json` every patch (the same
overlay-is-authoritative-for-binding model that already survives re-crawl/re-extract here).

⚠️ **The 31 unmatched lines are NOT dump errors and NOT wrapping artifacts** — I claimed wrapping first
and was wrong. They are almost all **zero-spanning ranges** hitting
[affix-zero-spanning-range-bug](affix-zero-spanning-range-bug.md): the dump's `(-40—40)% reduced Attack Damage while Surrounded` is our
`affixes.json`'s `"40% increased Attack Damage while Surrounded"`. Fix that renderer and the match rate
goes to ~99%. The genuine remainder is small: `rathpith surge [1]` ×3 and
`Random 1 Keystone Passive Skill [1,33]` ×2 (pool templates), and one line the paste truncated.

**Scoring my dat-only derivation against the dump — keep this, it calibrates the method:**

| tier | derived | recall | precision | misses |
|---|---|---|---|---|
| ≥1 OriginalMod | 104 | **46/48 (96%)** | 44% | The Adorned, Flesh Crucible |
| ≥2 OriginalMods | 45 | 41/48 (85%) | **91%** | + Seed of Cataclysm, Bloodbarrier, Serpent's Egg, Constricting Command, The Flesh Poppet |

n≥2's 4 false positives are Cursecarver, Earthbound, Igniferis, Nightscale (all generic shared mods).
**So the dat alone gets you a good candidate SET but never the exact roster** — the two permanent misses
are the jewels (The Adorned, Flesh Crucible), whose cultivation ADDS mods rather than replacing an
OriginalMod. The dump supplies the binding the dat lacks.

### SHIPPED + PUSHED 2026-08-26 — Vaal Cultivation, with NO crawl (ext bb46573+c8e3035, ui e5824d8)

**Extraction:** `dat-export/vaal-cultivation.source.json` (authored binding: 48 uniques → **191 pool
members**, dat mod IDs only, no text) + `dat-export/resolve-cultivation.ts` / `npm run
resolve:cultivation` → `data/vaal-cultivation.json`. The resolver copies `lines`/`lineSegments` from
`affixes.json` rather than re-rendering, so a pool member reads identically to that mod anywhere else,
keyword tooltips included. Guards: refuses to shrink, exits 1 if an authored id vanishes from
`affixes.json`, and **re-checks each patch that the identical-text mod variants still render
identically** — the arbitrary pick among them becomes meaningful the moment a patch retunes one.
Also wired into `sync-ui-data.ts` FILES. **175 of 232 dat mutated mods bound; 0 unresolved lines.**

**UI:** `copy-catalog.mjs` loads it and attaches `cultivation` per unique NAME to `entry` →
⚠️ **`uBase` is an explicit field WHITELIST** — a new field on the entry is silently dropped unless
added there too (cost me a build cycle: 0 of 48 landed). Stripped from the `/uniques` grid row (that
file is TransferState-inlined). `CultivationPool` in `catalog.models.ts`, `cultivation()` in
`item-detail.ts`, own section in `item-detail.html`. **Verified live in SSR HTML on all shapes**:
Greed's Embrace, Flesh Crucible (template), The Adorned (10 mods), Rathpith Globe.
⚠️ Segments need NO extra tooltip wiring — `writeJson` runs `collectLinkIds` over every emitted slice.

⚠️ **Two authoring traps, both found only by looking at the rendered page:**
1. **Raw dump markers must never reach `templates`** — the UI prints them verbatim, and Rathpith
   Globe's `rathpith surge [1]` is an internal effect marker, not player text. Split into authored
   `templates` (rendered) vs `templatesRaw` (provenance). Flesh Crucible's keystone token became
   "Random Keystone Passive Skill (1 of 33)" (38 since 1.0); it appeared TWICE in the dump, probably two slots, but
   that count is unconfirmed so the line does not claim one.
2. **One `<li>` per MOD, not per line.** A mod with a hard break (The Adorned's "…Jewel Socket Passive
   Skills / containing Corrupted Rare Jewels") renders as two list items otherwise, reading as two mods.

**`resolve-unique-mods.ts` now reads the `mutated` flag** (`deriveOne`): classifies base mods from
uncultivated listings only, falling back to the full sample when there is nothing clean, and stamps
`mutatedSampled` / `mutatedOnly` plus a loud per-run report. On the 0.5.4d bucket the mod data did NOT
change — all 22 affected uniques are 100% cultivated so the fallback keeps the same basis — so the win
is that the data now SAYS it is questionable; the fix bites on the next crawl.

Vaal Cultivation Orb otherwise still parked (design doc §).
The old note — kept because the FALSE part is the lesson: ~~no clean enumeration signal~~.
See [uniques-feature](uniques-feature.md), [game-data-first](game-data-first.md), [dont-declare-data-absent](dont-declare-data-absent.md).

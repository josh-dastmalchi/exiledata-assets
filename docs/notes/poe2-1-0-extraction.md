---
description: "The 1.0.0 extraction (2026-12-11): six schema overrides (three tables silently misaligned), the ModDomains renumbering, resolver fixes, the catalog-tables hang, the Shield class split into Tower Shields / Targes / Crest Shields, acts 11-13 as endgame, in-place base renames (and a swap) re-keyed by baseItemId, the KB2n skill-video failure, and the art re-encode-noise trap"
type: project
updated: 2026-12-11
---

# The 1.0.0 extraction

Runbook: `exiledata-extraction/LEAGUE-LAUNCH.md`. Steam build 27308842, manifest 161812339872755836,
`versionLabel` 1.0.0. The community schema was last updated 2026-11-29, so it did not cover 1.0.

## Schema: six overrides, half of them silent

`extract:tables` died on GrantedEffects (`RangeError`), and with `--allow-missing` three tables refused:
GrantedEffects, GrantedEffectStatSetsPerLevel, PassiveSkills. Probing every extracted table against the
depot-archive 0.5.5d copy (read the 1.0 file at schema offset + d, join on Id, dereference foreign keys via
the target's Id) found three more that extracted cleanly with WRONG columns: Characters,
WorldAreaLeagueChances, BrequelItemResourceValues. All six are version-gated `1.0.0` entries in
`dat-export/schema-overrides.json`, each with its `reason`. Two readings stayed ambiguous and went to the
user: WorldAreaLeagueChances' ExpeditionChance (moved to @116, or zeroed at @108 with a new column at @116)
and Characters.StartingSkill (now points into GrantedEffectsPerLevel, which has no Id and grew 34k to 50k
rows, so it can't be joined to check).

`catalog:tables` afterwards: 81 tables grew at 1.0 (`partial` went from 6 to 87); 27 of them are tables we
extract, and all 27 pass `schema:verify`, so only trailing columns we don't read moved.

## ModDomains renumbered

1.0 inserted raw domains 29 (Reforged), 30 (Conquerors) and 40 (AssassinCoin): old 29..37 are now 31..39
and old 38+ (graft) are 41+. `resolve.ts` detects the layout from the TowerAugmentation bases' domain (34
before, 36 after) and decodes accordingly; any other value throws. Jewel 11, map 6 and desecrated 28 did
not move. The three new domains are NOT in `ITEM_DOMAINS` yet (question to the user).

## Resolver fixes (all in exiledata-extraction)

- `resolve-uniques`: throws on an empty trade2 result instead of writing 0 uniques (the API was empty
  mid-launch).
- `util.ts`: MapMezzanine left `UNUSED_MAP_AREA_IDS` (it gained an EndgameMaps row). The 1.0 build still
  has no `/atlas/maps/mezzanine` page, so its old 301 in `exiledata-ui/public/_redirects` stays.
- `resolve-quest-bonuses`: ignores `dummy_stat_display_nothing` (Act 5's Twilight Doctrine scroll).
- `resolve-tree-additions`: drops nodes the export doesn't carry (Blood Mage 13254, 53403 "[DNT] Risen Flesh").
- `resolve-atlas`: hideout weapon rewards now include swords, daggers and traps.
- `resolve-breach`: the graftblood table now has 5 variants per Fleshgraft level; variants 1-4 repeat the
  pre-1.0 curve and variant 0 is new (caps at 745 vs 1297). The user's call: ship variant 0. The column is
  named `Variant` in the schema override so it is extracted.
- `catalog-tables.ts` HUNG, twice, for good: pathofexile-dat's `readStringAt` loops forever when a string
  cell points past the variable section (`findZeroSequence` returns -1). MapConnections grew 24 bytes, so
  its string column read garbage. It now samples only 3 rows and refuses implausible array AND string cells
  before reading them.

## The Shield class split

1.0 removed item class `Shield` and added `TowerShield` (str_armour), `Targe` (str_dex_armour) and
`CrestShield` (str_int_armour): one defence each, mapping 1:1 onto the old `shield-armour`,
`shield-armour-evasion`, `shield-armour-energy-shield` mod views. Wired as plain 1:1 off-hand views like
Bucklers (slugs `tower-shield`, `targe`, `crest-shield` via `CLASS_SLUG_OVERRIDES`), removed from
`ARMOUR_MOD_SPLIT`, taxonomy updated in `exiledata-extraction/data/class-taxonomy.json`. Augment
categories follow the dat's `SoulCoreStatCategories.TargetItemClasses`: "Shield" now includes Bucklers,
"Buckler or Targe" = Parrying Shields, "Non-parrying Shields" = Tower + Crest; the dat's "Two Handed
Weapon" does NOT include Two Hand Swords. The filter's `SOCKET2_CLASSES` uses the new class names.
`HIDDEN_WEAPONS` no longer hides Daggers and Swords. Old `/items/shield/*` and `/modifiers/shield-*` URLs
need 301s, generated from the old and new sitemaps.

## Acts 11-13 are endgame, not campaign

1.0's Acts table gained ConquerorsEzomytes/Maraketh/Karui (acts 11-13), each holding one "<Culture> Town"
map and filed under the ENDGAME town (`G_Endgame_Town`, act 10's). As campaign acts they got
`/campaign/act/11..13` pages with no quest slice, and those prerenders hung until timeout (build failure).
copy-catalog now treats every act on the endgame town as endgame (`ENDGAME_ACTS`: areas served under
`/atlas/maps`, no campaign act page); the app's `actLabel`/`actRoute` use `act >= 10`, and copy-catalog
throws if an act below 10 ever uses the endgame town.

The interludes are gone: 1.0's WorldAreas (558 rows) has no `P1_`/`P2_`/`P3_` areas (Holten, Kriar, Qimah,
Khari...), and act 6 is a real act (G6_, "All That Remains"). Their old area pages 301 to `/campaign/act/1`.

## Bases renamed in place, and one swap

1.0 renamed 66 bases without changing the dat row (Armoured Cap -> Plumed Cap, Armoured Vest -> Adorned
Coat, Wyrm Quarterstaff -> Aeonic Quarterstaff...) and SWAPPED Enlightened Robe <-> Arcane Raiment (rows
FourBodyInt14/15). The trade roster names a unique's base by its new name while crawled `unique-mods` and
`granted-skills` keys keep the old one, so Hyrri's Ire, Vis Mortis, Silks of Veneration and Collapsing
Horizon lost their pages. copy-catalog now re-keys each crawled entry by its own `baseItemId` to that row's
current name (by-name rename chaining broke on the swap: it moved Silks forward, then back). The reveal's
patch notes used the old names too (Zerphi's Serape "Torment Jacket" is now Reckoner Jacket; Alpha's Howl,
Thunderstep): corrected in `reveals/sources/patch-notes-1.0.0.json`.

## Skill videos: a new Bink revision

1.0 re-shipped many tutorial clips as `KB2n` (1920x1080@30; the old ones are `KB2j` 640x360@60). RAD
decodes them, but ffmpeg cannot even open the container, and the encode named the `.bk2` as its audio input,
so 47 of 54 clips failed with exit 3199971767 (AVERROR_INVALIDDATA) while the script still exited 0 (and its
failure path deleted the old webm of every changed clip). `extract-skill-videos.ts` now takes the audio from
RAD's AVI when ffmpeg cannot open the `.bk2`, and exits 1 when any clip fails, keeping the AVIs.

## The user's answers (2026-12-11)

- **Swords and Daggers are released at 1.0: review every exclusion made for them.** Done: copy-catalog's
  `HIDDEN_WEAPONS` (gem weapon lists) and the app's both keep only Claws/Axes/Flails; the dat's "Two Handed
  Weapon" augment category omits Two Hand Swords AND Traps, and both are added by hand (`AUG_CATEGORY_SLOTS`);
  the filter's socket classes gained One Hand Swords + Daggers (2) and Two Hand Swords (3).
- **Traps are ranged weapons.** The dat agrees: trap bases carry `ranged` and `two_hand_weapon`, like bows
  and crossbows. So Traps also count as 3-socket two-handers in the filter.
- **The new ModDomains (Reforged, Conquerors, AssassinCoin) are admitted** to `ITEM_DOMAINS`. Only
  Conquerors routes onto /modifiers pages (a "Conquerors" toggle, like Desecrated; its `default=1` spawn
  weight is ignored because each mod is named for its one class). Reforged rows are hash placeholders and
  AssassinCoin spawns only on `default`, so neither has a page.
- **Hideout uniques with no `Words` row are probably not real** (superseded 2026-12-24: all three were renames, see
  [atlas-hideouts-feature](atlas-hideouts-feature.md)): flagged `unverified` and shown as
  "Unverified" on /atlas/hideouts (1.0: Vow of Naoma, Rod of Enervation, Zalatl's Tempest). Aerisvane's
  Wings is NOT one of them: it has a 1.0 stash-layout slot; it is only missing from the trade list.
- Local hideout table definitions are kept over upstream's unnamed columns. ExpeditionChance placement is
  unknown to the user too; the override stays as written.
- **No unique re-crawl until the game is live** (the trade API has no 1.0 league before then).

## A second pre-launch 1.0 build

Steam replaced build 27308842 with 27312575 (manifest 4287748435545914155) the same day, before the servers
opened and with no notes. Same table layouts (all six overrides still verify), but 30 tables changed: Mods +92
rows, the GrantedEffect* skill tables, monsters, quests. `manifests.json`'s 1.0.0 entry now names the new
build, and the whole pipeline was re-run on it.

## New uniques before trade lists them: `unique-stash.json`

The dat has no unique -> base link and no unique mods, so of 1.0's 68 new uniques the 48 that were never
revealed had no page and landed under "Other" on the homepage. But the dat DOES know each one's item type:
`UniqueStashLayout.UniqueStashTypesKey -> UniqueStashTypes` (the unique stash tab category, 34 rows, 24 in
use). New dat-only step `resolve-unique-stash.ts` (in resolve-all, after `uniques`) writes
`data/unique-stash.json` (name, stash category, art), and copy-catalog maps the category to a representative
class (`STASH_CLASS`; "Sword" covers one- and two-handed, "Shield" every shield class) so pageless uniques
group by item type with their art, unlinked. `extract:assets` now reads it too (68 new unique webps).
Three new uniques name 2D art the build does not ship, only 3D models (searched the whole 5M-path index):
Zalatl's Ire, Silver Wolves Heirloom, Gatecrasher. The resolver checks the bundle index and omits their
`artPath`, so they show as names alone. Once the crawl gives them pages, they group by their real class.

**Unique mod IDs don't name their unique (checked 2026-12-11).** 1.0 adds 940 `Unique*` Mods rows
(GenerationType 3), named by EFFECT plus a running counter (`UniqueIncreasedLife68`,
`UniqueLocalIncreasedPhysicalDamagePercent41`), and they are ordered by stat family, not grouped by unique. Matching each
new unique's name and art basename against the IDs links only 3 of 72: Nightwalker (`UniqueShadowstepSkill1`),
Agnar (`UniqueFangsOfAgnarSkill1`) and Brynabas (`UniqueByrnabas{Cold,Lightning}Variation1`). Across all 509
uniques it's 43, nearly all granted-skill, `Loreweave*` or variant rows. Name-bearing IDs are the exception, so the crawl stays
the only unique -> mods source. For REVEALED uniques a text join works instead: BUILT the same day, 591 of
655 revealed lines linked (see [reveals-retirement-1-0](reveals-retirement-1-0.md)).

## Art: re-encode noise

Running every extractor re-encodes paths another extractor (or an older run) wrote at a different quality,
so ~100 webps showed as modified with pixels within 3/255. Compare decoded pixels against `HEAD` and restore
the noise; the real 1.0 changes were 82 resized sprites (class icons 136x108 -> 144x116, atlas content icons
96 -> 94) and one redrawn frame. ⚠️ On Windows, sharp keeps opened files locked (its cache), so
`git checkout` of a file sharp read in the same process fails with "unable to unlink": decode from a Buffer
with `sharp.cache(false)`, and restore from a separate process.

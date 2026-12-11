---
description: "2026-09-23 survey of UNUSED dat tables, unparsed .csd files and .ot trees at 0.5.5c: found a LIVE bug (17 tablet mods rendered blank; fixed 2026-09-24) plus a ranked list of real PoE2 content vs PoE1 residue, most of it since shipped. Read before re-surveying."
type: project
updated: 2026-12-11
---

# Untapped data survey 2026-09-23

⭐ Since 2026-11-14 the per-table and per-file-type verdicts live in the repo, not here: `dat-export/catalog-notes.json`
(`known` vs `guess`), rendered into DATA-TABLES.md and DATA-FILES.md. Record a new verdict THERE (promote a guess to
known when verified); keep this file for the narrative of what was checked and why.

Survey at 0.5.5c (table-catalog 2026-09-18). Scratch tools lived in the session scratchpad (not committed):
a full-table dumper reusing catalog-tables.ts's header builder, and a .csd/.ot inventory walker.
Counts: 756 populated tables untapped (248 obvious art/audio/mtx noise); 653 named columns unpulled in the
167 tapped tables (`npm run audit:coverage`); 20 top-level `data/statdescriptions/*.csd` never parsed
(we parse 7 + specific_skill); .ot tree 8,104 files, same buckets as the 2026-07-28 survey ([ot-object-templates](ot-object-templates.md)).

**⭐ LIVE BUG found:** `tablet_stat_descriptions.csd` is not in `CSD_PATHS` (resolve-stat-descriptions.ts), so
17 tablet mods emit with NO `lines` in public/data/mods: expedition-tablet 10, temple-tablet 6, delirium-tablet 1
(all `map_expedition_*` / `map_incursion_vaal_beacon_*` / `map_delirium_special_event_*`). Other unparsed csds with
novel ids: passive_skill (123 — base_devotion/base_tribute; needed for timeless pools), monster (26), chest (163),
sanctum_relic (67), expedition_relic (90), character_panel (28). PoE1 residue csds: heist_equipment, leaguestone,
sentinel, primordial_altar.
✅ FIXED 2026-09-24 (ext `b8acedc`): the tablet csd is now parsed (`OPTIONAL_MERGED_CSD` in resolve-stat-descriptions.ts).

**Real PoE2 content, unbuilt (as reported to the user, not yet decided):**
Update 2026-12-11, status of this list: timeless pools, SoulCores flags, catalysts, EndgameMaps flavour (ext `5dca02f`),
special-map unlocks + WorldAreaLeagueChances (ext `4b5e13d`) and QuestStaticRewards (ext `2151bda`) are SHIPPED;
EndgameCorruptionMods is SHELVED by the user (2026-11-14). Still unbuilt: EndgameSplinterRecipes, MapDeviceRecipes,
the reference numbers, Shrines/Strongboxes/TormentSpirits pages, ShapeShiftForms and the planner inputs.
- Timeless conquered pools: `AlternatePassiveSkills`/`Additions`/`AlternateTreeVersions`. LIVE versions are only
  **Kalguuran (6, 40 passives = Heroic Tragedy)** and **Abyss (7, 36 = Undying Hate)**; Vaal/Karui/Maraketh/
  Templar/Eternal are PoE1 leftovers (no PoE2 jewel carries them).
- `SoulCores.CanSocketIn{UniqueItems,Jewellery,CorruptedSanctified}` + `IsSocketBound`: 76/313 augments can't go in
  jewellery, 12 not in uniques, 15 not in corrupted/sanctified — unpulled columns.
- `AlternateQualityTypes`: 26 catalysts → quality-for-mod-tag (13 jewellery + 13 "Refined" jewel variants).
- `EndgameMaps` flavour text (172 maps) + 4 special-map unlock rules; `WorldAreaLeagueChances` (98 non-zero, 6/28
  cols named); `EndgameCorruptionMods` weights; `EndgameSplinterRecipes` (50/100/150 per difficulty);
  `MapDeviceRecipes` (reliquary keys).
- Reference numbers: `ResistancePenaltyPerAreaLevel` (0 → -10@16 … -60@65), `ExperienceLevels`, `GameConstants`
  (stun/freeze/electrocute/pin scales, ailment durations, culling 35/20/10/5, deflect 40%, max evade 95%, party bonus).
- `QuestStaticRewards`: the permanent campaign bonuses (+res, spirit, life, charm slots) — check campaign pages first.
- Core-league mechanics with no page: `Shrines` (~20 live; PvP/Royale rows are residue), `Strongboxes`→`Chests`,
  `TormentSpirits` (= Azmeri spirits, 22, mods + drops), `CoreLeagues` lists them. Strongbox mods need chest csd.
- `ShapeShiftForms` (Bear/Werewolf/Wyvern/Demon/Tree/PrimalAvatar stats); `Characters.BaseMaxLife/Mana` +
  `metadata/characters/*.ot` per-level growth — build-planner inputs (planner is parked).

**✅ Item 1 (timeless pools) BUILT 2026-09-23, UNCOMMITTED in ext + ui** (committed and pushed 2026-09-24: ext
`c9f91b2` + `04ded34`, ui `a60da12..86166c0`; this paragraph's "uncommitted" notes below are history). `resolve-timeless.ts` (new resolve-all
step before pool-sources) → `timeless-jewels.json`; binding = overlay pools `ref: "timeless:kalguuran" / "timeless:abyss"`
(only BOUND versions are emitted; the 5 PoE1 conquerors have dummy stats). `passive_skill_stat_descriptions.csd` is
emitted as `passiveBlocks` (NOT merged, so no other text changes). pool-sources gets leader names + a derived
template (common prefix/suffix of the rendered conquer lines); catalog-lib `resolvePool` fills `[pool name]`, sets
`detail:'timeless'`; `toTimeless` + tests; item-detail "Conquered passives" section; tooltip `<li>` got
`whitespace-pre-line`. Gates: ui check + real build (7249 routes) green; ext check + 120 tests green; verified in browser.
⚠️ Found + fixed: `data/unique-mods.overlay.json` was INVALID JSON since c2fc251 (unescaped "repair" in _readme) —
`assemble` would have crashed on its next run.
✅ **The snapshot blocker is RESOLVED (user approved 2026-09-23), still uncommitted.** Cause: the 0.5.5 LEAGUE release
added a mid-row `Mods` column (+ reshaped UltimatumModifiers/EndgameMapBiomes); the vendored schema caught up at
b85c821/8e10f43, so it can no longer align ANY pre-0.5.5 build, and 0.4.0–0.5.4f had no era schema. Fix:
`era-schemas/schema-0.4.min.json` = `_schema.min.json` @d5b5472 (2026-07-29, the schema the 2026-08-12 chain used),
set as `eraSchema` on the 15 labelled builds. Verified: re-extraction reproduces their committed raw tables BYTE-FOR-BYTE.
⭐ **Method for adding config tables without churning the archive:** run `backfill:chain --stale`, then shrink each
snapshot to ONLY the new tables + a HEAD-based `_meta.json` (+3 names, code-point `.sort()`), restoring everything else
to HEAD (the chain deletes resolved/ files and re-resolves the rest — the documented trap). Proof it was harmless:
`npm run changelog` re-resolved all 26 and `catalog-changes.json` came out BYTE-IDENTICAL.
✅ **Re-extraction made reproducible 2026-09-24 (user: "time is not a problem"), UNCOMMITTED.** Root cause: most
snapshots recorded `"schemaFile": "(network latest)"` — extract-tables-clip silently fetched upstream `latest` when no
schema was passed, INCLUDING the live `extract:tables`. Built:
1. `extract-tables-clip` + `schema-patch` default to the vendored `_schema.min.json` (`--schema-network` opt-in); the
   report records schema path + sha256 + fallback. Live tables byte-identical under the change (170/170).
2. `catalog-backfill --add-only` (+ `backfill:chain --add-only`, pure helpers in `snapshot-add.ts`): extract only
   missing configured tables, merge `_meta.json` (+`additions` provenance). All 26 snapshots redone this way.
3. `snapshot-schema.ts` (`schemasFor`, `compareRawTables` scoped to config) + `snapshot-verify.ts`
   (`npm run snapshot:verify -- <v> [--schema=]`, scratch re-extract + byte compare) + a REWRITE GUARD in the full
   backfill (`--allow-rewrite` to override). Found pairings so ALL 26 reproduce byte-for-byte: 0.3.x = eraSchema 0.4
   (d5b5472) + fallback 0.3; 0.5.5 = `era-schemas/schema-0.5.5.min.json` = b85c821 + 3fdb484's UltimatumModifiers
   override (rebuilt by running THAT commit's schema-patch.ts). Guard proved e2e (fired on LiquidEmotionOutcomes).
   ⭐ Method: to find an era schema, try every historical vendored `_schema.min.json` from git as `--schema=`; the
   verifier's per-column diagnosis says "column set differs" (naming) vs "shared columns differ" (misalignment). Also noted: timeless tooltip shows "Historic" BEFORE the conquer
line (pools render after fixed lines); in-game order is the reverse. (Fixed 2026-09-24, ui `f722aea`.)

**Item 5 (catalysts) SHIPPED 2026-09-25 (ext `a309fc7`, ui `7972c31`+`a5af4a7`):** AlternateQualityTypes +
ModEffectStats (backfilled into 26 snapshots, changelog byte-identical; 0.1.x era schema lacks the link columns
so those builds carry no catalyst data). Each catalyst: quality label + mod tags (matched on ImplicitTags, so fire
also covers fire resistance) + target classes; catalyst pages link each target mod view with `?tag=` (mods page
now honours it) and a count. Timeless Jewel view excluded (unique-only base). `Multiplier` (35 on every row) is
NOT understood and not shown.
**Item 4 SHIPPED 2026-09-25 (ext `abe3f4c`, ui `2f1e65d`+`cd3b9e9`):** config.json +5 SoulCores columns; resolve.ts emits
`augment.socket` {bound, noJewellery, noUnique, noCorrupted, meridians} (exceptions only; tests are `=== false`/`=== true`
so an old snapshot's undefined never reads as restricted); copy-catalog passes it through + adds a `runic-meridians`
slot option (`requires`/`within` = the 4 armour slots); UI `augment-rules.ts` (+spec) renders the lines on cards and
the detail tooltip; the Meridians line is a NEGATIVE shown on runes only. catalog-diff compares a fixed field list,
so snapshots missing the columns cause no false changes. Findings below.
**Item 4 (augment socket flags) INVESTIGATED 2026-09-24.** Full SoulCores dump (313 rows, width exact,
alignment proven by the flags clustering on coherent groups). Flags, with the game's OWN wording where it has one:
`IsSocketBound` 17 (Atziri cores, Raven-Touched Shard, 4 Aldur transform runes, 8 Kalguuran-named runes) = keyword
`KeywordPopups.SocketBound` ("[SocketBound|Socket-bound]", ClientStrings SoulCoreCannotBeRemoved);
`CanSocketInJewellery` false 76 (63 Legacy runes + Aldur's Legacy + Kalguuran/Aldur runes + shard) = ClientStrings
ItemErrorCannotBeSocketedInJewellery; `CanSocketInCorruptedSanctified` false 15 = ItemErrorCannotBeSocketedInCorruptedItem
(game text says only "Corrupted"); `CanSocketInUniqueItems` false 12 (NO game string); `CanSocketInMartialArtistSlots`
= the Martial Artist's **Runic Meridians** rune-only body sockets: false for every non-rune plus 25 runes (Iron + Ward
families, i.e. local-defence runes, and 11 limited runes). One UNNAMED bool (schema `null`, after ExtraDescription):
false only for the 4 Aldur transform runes, meaning unknown, don't render it. Cost to build: these are NEW COLUMNS on an
already-extracted table, and `--add-only` only backfills missing TABLES, so the 26 snapshots would lack them.
Scratch: `peek.ts` (now keeps unnamed columns as `_u<i>`) + `sockets.mjs` in the session scratchpad.

**QuestStaticRewards BUILT 2026-11-13** as /quests/bonuses ([quest-permanent-bonuses](quest-permanent-bonuses.md)); `number_of_broken_faces`
= Facebreaker's counter (user). **2026-11-13 re-survey of the leftovers (dumps via scratch `dump-many.ts`, all widths exact except CoreLeagues 238/254):**
QuestStaticRewards = permanent quest bonuses (+res, spirit 30/30/40, life, charm slots, attributes) NOT on quest
pages (quests.json carries item rewards only); ~60 rows are `number_of_broken_faces`=1 (meaning undecoded), row 73
is a negative bundle. TormentSpirits = 11 real Azmeri spirits (+Viper/Intro dupes): monster buff, PLAYER possession
mods (normal stats), Idol drops, Rabbit 33+/Fox 66+. EndgameCorruptionMods = 15 outcomes, weights sum 600 (odds
directly). Strongboxes = 9 kinds, weights 300/200/100/50/10 (mods need chest csd). Shrines live = rows 48-71
(names + flavour via ClientStrings; effects sit in BuffTemplates, join not yet worked out). Splinters = 4 x
50/100/150. MapDeviceRecipes = 14 reliquary keys, all to one vault (low value). ShapeShiftForms mostly anim internals.

**Relic csd checked 2026-11-13 — NOT a live bug.** The 23 textless Expedition relic mods are never rendered:
the /expedition areas slice ships relic name + `variable` only. `expedition_relic_stat_descriptions.csd` (501 KB)
defines 20 of their 22 stats (2 are `dummy_stat_display_nothing`, blank in game too); lines are wrapped
`<enchanted>{{...}}` / `<nemesismod>{{...}}`, which stat-render does NOT unwrap. ⚠️ Merging it naively flips the 3
Imprisoned Wisps to `variable` (they share the `UpsideSpecialAzmeriWisp` marker), so the variable rule must ignore
`*Special*` markers first. Payoff if built: a one-line description for each FIXED relic (Karui Totem "Blessed by
Kaom", wisps "Contains an Azmeri Spirit", Runic Henge "Adds a random runeshape to all monsters"). Sanctum relics:
not in our data at all, so nothing blank there either. Update 2026-12-11: BUILT 2026-11-13 (ext `c9f7e0a`, ui `fa47e46`):
fixed-relic descriptions on /expedition/areas from `relicBlocks`.

**Checked and NOT worth it:** `ActiveSkills.WebsiteDescription` (45 rows, PoE1 lore), `Scarabs`, the Relic
`UniqueChests`, Heist/Delve/Betrayal/Blight/Harvest/Legion/Bestiary tables, `RogueExiles` (Name FK misjoins),
the .ot npc/questobjects/mapdevices/chests trees (plumbing, as in July).

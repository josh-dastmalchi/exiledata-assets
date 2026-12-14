---
description: "The community dat-schema is a MOVING TARGET that npm cannot track — the package ships only a URL + SCHEMA_VERSION, and the schema sits behind a mutable `latest` GitHub release. Use `npm run schema:check` / `schema:pull` (added 2026-07-29, ext ef382a0). ⚠️ 2026-09-05: overrides now REQUIRE `expectRowWidth` — the anchor check could not detect upstream catching up and silently double-inserted a column; and 'these values look like garbage' once cost us two real, populated columns."
type: reference
updated: 2026-12-13
---

# Dat schema drift

**Why extraction can change with no game patch and no dependency bump.** A `.datc64` carries **no column
names** — only a row count, a row width, and the variable-data boundary. Every name/type/`ref` comes from the
community project `poe-tool-dev/dat-schema`, and column **offsets are derived** by summing the widths of
preceding columns. So one added/removed/reordered column silently shifts every column after it.

**npm cannot warn you about this, structurally.** `pathofexile-dat-schema` publishes ~2 KB of constants and
**zero schema data**:

```js
export const SCHEMA_URL = 'https://github.com/poe-tool-dev/dat-schema/releases/download/latest/schema.min.json'
export const SCHEMA_VERSION = 7        // "incremented only when breaking changes are made"
export var ValidFor { PoE1: 1, PoE2: 2, Common: 3 }
```

The schema itself lives behind a release tagged **`latest`** — a *mutable pointer*. Content changes with no
npm publish, so `npm outdated`/Dependabot see nothing. Note the versions are decoupled: the package was
**8.0.0** while `SCHEMA_VERSION` was **7**.

### ⭐ The repo has TWO directories, and the root one is PoE1 — check the path before panicking

In the `poe-tool-dev/dat-schema` clone (`C:\dev\dat-schema`): **`dat-schema/*.gql` is PoE1**
(`_Core.gql`, `3_11_Harvest.gql`, `3_29_*.gql`, …) and **`dat-schema/poe2/*.gql` is PoE2**
(`poe2/_Core.gql`). Same table name exists in both — that IS the validFor duplicate-name trap, in file
form. So `git log --name-only <range>` is the fast triage: **if nothing under `dat-schema/poe2/`
changed, extraction cannot be affected**, no matter how alarming the root diff reads.

That is not hypothetical. On 2026-08-21 the root `_Core.gql` showed `PassiveSkillTreeUIArt` losing 13
flat string columns for refs into two new tables (`PassiveSkillTreeNodeFrameArt`,
`PassiveSkillTreeGroupBackgroundArt`), plus `Mods.GameMode: i32` → a `GameModes` enum — textbook
offset-shifting drift on tables we DO extract. It was the **PoE1 copy catching up to what PoE2 already
had**: `poe2/_Core.gql` untouched, and our vendored copy already carried the new shape. `schema:check`
was right and the scary diff was a non-event. Corollary: `schema-check.ts:46` resolves a duplicate name
by `validFor & PoE2`, so its verdict is already the PoE2-side verdict — trust it over a raw `.gql` diff.

### ⭐ 2026-09-04 (0.5.5) — the schema is BEHIND on a content patch, and there is now a mechanism

Everything above is `schema:check` catching the schema moving AHEAD of us. A content patch is the
OPPOSITE case and `schema:check` is **structurally blind to it**: it only proves our columns still exist
BY NAME, never that a row LAYOUT still matches. At 0.5.5 dat-schema's newest commit was three weeks old
with no 0.5.5 work in flight, and **7 of our 168 tables had changed layout**.

Blast radius is far smaller than the failure looks — measure it, don't assume:
- `Mods` +16B **inserted mid-row** (after `AuraFlags`, @238) → 3 array columns threw RangeError and
  aborted the whole extraction.
- `UltimatumModifiers` lost a 2B unnamed i16 after `HASH16` (Trial of Chaos rework, 51 → 122 rows).
- The other 5 (`ItemVisualIdentity` +1, `Expedition2Recipes` +16, `WorldAreas` −32,
  `UltimatumEncounterTypes` +9, `UltimatumWagerTypes` +4) were **benign** — appended past every column we
  read. A schema NARROWER than the file row is safe; only a WIDER one (over-run) corrupts.

**Mechanism (ext, 2026-09-04): `schema-overrides.json` + `npm run schema:patch` + `npm run schema:verify`,
wrapped as `npm run extract:tables:patched`.** Overrides are version-gated on `versionLabel` so a backfill
of an old build never gets them, and `schema:patch` hard-errors when the table no longer looks the way the
override recorded — the signal that upstream caught up and the override should be DELETED.

**⚠️⚠️ 2026-09-05 — THAT HARD-ERROR DID NOT FIRE, and the reason generalises.** Upstream shipped the
0.5.5 `Mods` column (same 16B, same offset 238) and `schema:patch` **still applied our override, giving a
709B row against a 693B file.** The anchor check is structurally blind to it: `insertAfter`'s
`expectOffset` measures where the ANCHOR ends, and the anchor sits BEFORE the insertion point, so its
offset is identical whether or not the new column is already present. **A guard placed before the thing it
guards cannot see the thing.** Every override now carries a required **`expectRowWidth`** — the table's
schema row width before its ops — which is the one invariant that MUST move when upstream touches the
table; schema-patch throws when it mismatches, and throws when the field is absent so nobody can add an
override without one.
Full derivation method + the worked 0.5.5 example live in `schema-overrides.json`; short version in the
catalog-extraction skill. Note this path is **steam-source only** (extract-tables-clip is), which also
unlocks `resolve:it-tags` — run `archive:build` before flipping off `patch` mode so the CDN bundles still
get mirrored to `DEPOT_ARCHIVE`.
Update 2026-12-11: no longer steam-only. Since ext `42f7615` (2026-09-05) `extract-tables-clip` reads Steam
OR the patch CDN through `bundle.ts` `openBundle`, and `npm run extract:tables` IS extract-tables-clip
(then `archive:build`), so there is one extraction path.

**⚠️ THE TRAP THAT MAKES THIS DANGEROUS:** a misplaced-but-correctly-SIZED column still tiles the row
exactly, so every width assert stays silent and the data is quietly wrong. Only `schema:verify`'s
cross-build join (extracted table vs the previous snapshot, keyed on `Id`) catches it. Never skip it. On
0.5.5 it scored 0.999–1.000 on all 28 `Mods` columns.

**⚠️ And the trap INSIDE the verifier:** a `foreignrow` stores a ROW INDEX, not a stable id, so any
referenced table that gained rows makes unchanged values compare as different. Raw-index comparison scored
`Mods.Stat1` 0.769 and `Mods.ModType` 0.897 with nothing whatsoever wrong. Dereference through the
referenced table's `Id` — **and fall back to `Name`: `ModType` has NO `Id` column at all** (12,574 rows,
zero with an Id). Values landing on an unkeyed row are "cannot tell" and must leave the denominator
rather than count as mismatches.

**Independent oracle that an extraction is right:** every added entity in the changelog traced to a
specific patch-note bullet (17 new Soul Cores, `Sacred Bloom`, `Inscribed Ultimatum`, Expedition
tablet/logbook mods, Abyssal Ravine atlas mods). A bad override produces an EXPLODING diff, not a
plausible one — `Base Items +20/-0/~22, Affixes +39/-1/~34` is what "correct" looks like.

Fixed in passing: `extract-tables-clip` failed on a **0-row table** (`Talismans`) — rowLength is 0, so
clip-to-width dropped every column and reported them all missing. 0 rows now short-circuits.

### ⭐⭐ 2026-09-05 — "these values look like garbage" cost us REAL DATA. Prove alignment structurally.

The 0.5.5 `UltimatumModifiers` override **dropped `MapStats`/`MapStatValues` from `config.json`** on the
reasoning that they had been empty on ~every 0.5.4f row, so reading them as non-empty meant a bad offset,
and there was "no value signal to align against". **Every part of that was wrong.** The columns had not
moved at all, and 0.5.5 POPULATED them (118 of 122 rows) — the non-emptiness WAS the game change.

**How to actually prove a tail column's offset with no value to join against:** use the variable-data
pointer chain. On row 0 the three tail arrays tile the variable section exactly —
`MapStats@183` count 1 ptr 402 → `MapStatValues@199` count 1 ptr 418 (= 402 + 1×16) → `MapMods@215`
count 0 ptr 422 (= 418 + 1×4). A wrong offset does not produce three arrays whose counts and pointers
chain contiguously. Then confirm semantically: the 13 stat ids matched the modifier NAMES row-for-row
("Wager of Mystery" ↔ `map_ultimatum_offered_modifiers_hidden` + `..._offered_rewards_lucky`). And the
"empty in 0.5.4f" claim was itself false — `MonsterBuffRareMonsterMods` carried the same two ids there.

⚠️ **`schema:verify` cannot gate this case and must not be trusted to.** A column that was empty last
build and is populated now scores **0.000** on the value-join no matter how correct the offset is, so it
has to be `exempt` — which means the exemption list is exactly where silent data loss hides. When you
exempt a column, record WHY in the override's `verify.why`, and if the reason is "the values look wrong",
stop: that is the game changing until proven otherwise.

What it cost: the item-rarity payout per Trial of Chaos modifier — the whole risk/reward of the mechanic —
was absent from our data. It now renders on `/chaos/modifiers` in the game's own wording, rendered through
`stat-translations` (only 3 of the 13 ids have a template; the other 10 are internal `map_ultimatum_*`
flags whose "Wager of ..." rows already say the same thing in prose, so the UI ships only the rendered
ones rather than printing a raw stat id).

### Two schemas, and which one matters when

- **NETWORK** (fetched from `SCHEMA_URL` at run time) — what `npm run extract:tables` uses by default, and
  what `extract-tables-clip.ts` falls back to. **This is the one that must match the build.**
- **VENDORED** `dat-export/_schema.min.json` — a pinned copy for reproducibility, used via `--schema=<path>`
  or `DAT_SCHEMA_FILE`. `table-catalog.json`, `DATA-TABLES.md` and the era-schema recovery path are generated
  from it, so when it drifts **those docs carry wrong column names while extraction stays correct.**
- **`era-schemas/schema-0.1|0.2.min.json`** — pinned for historical builds; today's schema cannot read a 2024
  build (rows were narrower, so current offsets walk off the end → hence clip-to-width).

Update 2026-12-11: the default is now the VENDORED copy, not the network (ext `04ded34`, 2026-09-24,
"Make re-extraction reproducible"). `extract-tables-clip.ts` reads `_schema.min.json` unless given
`--schema=`/`DAT_SCHEMA_FILE`; the network `latest` is an explicit `--schema-network` opt-in, and the
extract report records the schema path + sha256. Refresh with `schema:pull`. `era-schemas/` now also
holds `schema-0.3`, `schema-0.4` and `schema-0.5.5`. `schema-overrides.json` `overrides` is still empty.

### Tooling (added 2026-07-29, ext `ef382a0`)

- **`npm run schema:check`** — fetches the network schema and reports (1) any `config.json` table/column the
  network schema no longer has → **exit 1, extraction would break**; (2) vendored-vs-network drift **scoped to
  the tables we extract** (a full 1,500-table diff is noise). Diffs *positional* column signatures, because a
  reorder shifts offsets even when the name set is unchanged. **Deliberately not in `npm run check`** — it does
  a network fetch and `check` runs pre-commit. Run it alongside `extract:tables` and after any dep bump.
- **`npm run schema:pull`** — re-pins the vendored copy, refusing a format-version mismatch. Explicit and
  reviewable on purpose; then re-run `catalog:tables` + `catalog:doc`.
- `pathofexile-dat-schema` is now a **direct dependency** (it was only transitive via `pathofexile-dat`, even
  though `extract-tables-clip.ts` imports it directly — a widened range would have silently changed
  `ValidFor`/`SCHEMA_VERSION` meaning).

### RESOLVED 2026-07-29 (ext `d5b5472`, ui `407d312`) — schema now in sync

`schema:pull` took the vendored copy 1,501 → **1,534 tables**, then `catalog:tables` + `catalog:doc`
regenerated `table-catalog.json` / `DATA-TABLES.md`. `schema:check` reports **fully in sync**. Both findings
below are fixed and shipped:

- **`MAX_MOD_STATS` 6 → 8** (+ `config.json` Mods columns, + resolve-monsters' own loop). Verified additive
  with a before/after diff: 13 affixes gained a stat, 4 gained a rendered line, 3 rare-mod-pool entries
  gained lines, **0 regressions**. Honest payoff: the 4 affixes are all-zero PoE1 `MemoryLine*Map` leftovers
  that already rendered "0%", so the real win is the bestiary pool (a missing *"Cannot Recover Life or Energy
  Shield to above 50%"* and the Tempest Rune shock/chill values).
- **`stripRichText`** added to `stat-render.ts` and applied in `resolve-monsters` + `resolve-keywords`.
  ⚠️ **A second markup syntax exists that `stripLinks` does nothing to:** `<<StyleRef>>`,
  `<rgb(r,g,b)>{…}`, nested `<font:…>{<italic>{…}}`. It was shipping raw in **65 of 277** bestiary rare-mod
  names and **33** glossary terms (all Expedition runes). `public/data` now has zero occurrences.
  **⚠️ Normalize EVERY name candidate, not just the first:** on those rows `ArchnemesisMods.Name` is `""`,
  so the shipped value came from the `Mods.Name` fallback — cleaning only `a.Name` left all 65 in place and
  looked exactly like the fix hadn't run. Cost ~15 min of "why didn't my edit apply".

### First-run state (2026-07-29, build 0.5.4d) — what the tool caught

Vendored **1,501** tables vs network **1,534**; **7 extracted tables drifted**: `Mods` (74→72 cols, everything
from index 39 renamed — vendored had PoE1 `Heist_*` columns where network has `Stat7`/`Stat8`),
`PassiveSkills` (`StatValue6/7` → `Stat6Value/7Value`), `SoulCores` (+`CanSocketInCorruptedSanctified`),
`StandaloneBosses`, `Expedition2Recipes`, `Expedition2Runes`, `Expedition2RunesWeights`. Extraction itself
clean.

The gap it exposed (now fixed, see above): `Mods` had grown `Stat7`/`Stat8` while every resolver looped
`Stat1..Stat6`. **96 mods populate `Stat7`, 42 populate `Stat8`**, but only **13 / 2** of those are in
`affixes.json` — most sit in domains we don't emit. **Measure exposure by membership, not by domain enum:**
the `ModDomains` enum is PoE1-derived and mislabels PoE2 (it calls domain 11 `LEAGUESTONE` when that is the
jewel pool, 6 `SANCTUM_RELIC` when it is the map pool). Checking mod-`Id` membership in the emitted JSON is
enum-free and correct; domains 15 and 23 turned out to be Vaal-fragment and Heist-contract leftovers we
never ship.

Related: [exiledata-extraction-tooling](exiledata-extraction-tooling.md) (the validFor duplicate-name and wrong-`ref` traps — same family:
all three decode *silently*), [expedition-runeforging-data](expedition-runeforging-data.md) (where this drift was discovered).


## ⭐ 2026-09-11 (0.5.5b) — upstream CAUGHT UP, and the catch-up is its own hazard

`npm run schema:pull` took the vendored copy from 1535 → 1550 tables; `schema:check` then reported 0 missing
columns across all 167 tables we extract, and `extract-tables-clip` clipped nothing. **`schema-overrides.json`'s
`overrides` array is now EMPTY** — both entries (Mods, UltimatumModifiers) are retired and recorded under a
new `retired` key so the reason each existed outlives its entry.

- **`expectRowWidth` paid for itself**: it hard-errored the UltimatumModifiers override (schema row 292B vs the
  recorded 233B), which is precisely the loud signal it was added for.
- **Retiring an override is a chance to CONFIRM the override was right — take it.** Before deleting, I
  value-joined the freshly extracted table against the `patches/0.5.5` snapshot (extracted WITH the override)
  on `Id`: 122/122 rows, 100% match on all 10 columns. That also settled the one question the 0.5.5 override
  could only argue structurally — MapStats/MapStatValues were empty on every 0.5.4f row, so no value-join was
  possible at the time and the alignment rested on the variable-section pointer chain.

⚠️⚠️ **THE NEW HAZARD, and it is not covered by any existing gate: a catch-up can INVERT a compensation that
lives in RESOLVER CODE rather than in schema-overrides.json.** Upstream had swapped the `Emerald*`/`Sapphire*`
column NAMES in `LiquidEmotionOutcomes`, and `resolve.ts` carried a fixed correction for it. When upstream
fixed the names, the correction ran on already-correct data and the Time-Lost jewel grants came out
backwards. **Only a NAME moved, so every row-width, offset and row-count check stayed green**, and
`schema:verify` only inspects tables that HAVE an override — this table no longer did.

**Fix pattern: encode the EVIDENCE, not the conclusion.** The mapping is now derived per run from an in-data
oracle (the synergy mods sit on the colour they do NOT name). A constant could not work in any case, because
re-resolving an archived snapshot reads tables extracted under the older convention — so one constant is
necessarily wrong for one side of every patch diff. See [liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md).

**How it was actually caught:** classifying the post-resolve diff (strip `provenance`, compare every regenerated
file against HEAD) and noticing four distilled-currency bases whose grants had SWAPPED rather than changed.
**Do not eyeball a patch diff — classify it.**

## ⭐ 2026-12-13 (1.0.0.7) — upstream caught up to 1.0; three workarounds kept as `rename` overrides

`schema:pull` took the vendored copy 1,550 → **1,687 tables** (dat-schema #263-#270: 1.0 and 1.0.0.1 work). Method
that settled it in one pass: compare, per config.json column, its BYTE OFFSET under the old patched schema vs the
new one (a name diff alone can't tell a rename from a move), then re-extract the build into a SCRATCH dir and diff
every table against the shipped `tables/English`: **190/190 identical** (renamed columns mapped). Never let
`extract:tables*` write over `tables/` to find out: it `rmSync`s first.

- **Retired** (now in `schema-overrides.json` `retired`): GrantedEffects, GrantedEffectStatSetsPerLevel,
  PassiveSkills, Characters, BrequelItemResourceValues. Upstream matches each byte for byte; `Variant` is now
  upstream's `Reward` (-> BrequelFruitRewardTypes), and config.json + resolve-breach use that name.
- ⚠️ **Upstream can be WRONG when it catches up.** WorldAreaLeagueChances: upstream (#266) inserted the 1.0 i32
  blind and kept the 0.5.5 order (Expedition @112, Ritual @116). Our 1.0.0 value-join says the reverse, and
  `schema:verify` against 0.5.5h confirms it (Ritual @112 1.000, Expedition @116 0.944). Kept as a swap.
- **New `rename` op** in schema-patch (`index` + `expect` + `to`): names a column at a position without moving
  an offset, and throws once upstream names, renames or retypes that column. Used for the WorldAreaLeagueChances
  swap and for the two Atlas Hideout tables, which upstream now defines (same layout) but leaves `Name` /
  `MinMaps` / `MaxMaps` unnamed: the user's 2026-12-11 call keeps our names, so `local-tables.json` is empty now.
- ⚠️ **A catch-up can expose a LIVE misread.** `Incursion2Crafting.BaseItemType` is upstream's `CurrencyItem`, a
  foreignrow into CurrencyItems. Our BaseItemTypes reading had /temple showing the Exalted Workbench as Regal Orb,
  Regal as Augmentation, Alchemy as Greater Transmutation (and two temple benches a tier off) since 1.0, because
  the two tables' rows stopped lining up. Fixed in resolve-temple. Renames that were harmless: `Flasks.BuffDefinition`
  -> `GrantedEffect` (null on every row, unread), `ItemInherentSkills.IsWeapon` -> `NoReservation` (set on 3
  amulets only, unread), `SkillGems.GemType` i32 -> enumrow (same values).
- **Enums grow PoE1 names:** ModGenerationType raw 33 is now AZMERI_EMPOWERED_MONSTER, carried in PoE2 only by the 10
  `InstilledMapDelirium*` waystone mods. resolve.ts keeps 33 and 37 null (`PoE1_ONLY_GENERATION_TYPES`). Check
  `generationType` / `domain` counts in affixes.json after every pull. ModDomains only grew past what we map.
- **schema-check fixed:** it reported every `#N` positional column as "missing" (so it could never pass after 1.0)
  and didn't know about rename overrides. It now accepts `#N` while that position is still unnamed.
- `catalog:tables`: `partial` 87 → 1. `catalog:doc` lists 80 newly described tables with no label (Conquerors*,
  Affinity*, Duplicant*, `PassiveSkillQuestStaticRewards`...): unexplored, not urgent.

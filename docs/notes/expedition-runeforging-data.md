---
description: "Expedition2* data SHIPPED 2026-07-29: expedition.json (34 runes / 321 recipes / 25 campaign remnant rewards) + the unique runeforge ladder on detail pages. The UI is now the flat multi-page /expedition section, SHIPPED 2026-07-31 (ui cc1c9c4). UniqueName is the INPUT unique; Words[18]='Void' is a sentinel. The rune→recipe cross-filter was never built AND IS NOW KILLED — runes are randomly rolled, so the question it answered doesn't exist; don't re-propose."
type: project
updated: 2026-12-11
---

# Expedition runeforging data

**SHIPPED 2026-07-29 — extraction `a31af21`, ui `bb63f8d`, both pushed (ui push = live deploy).** Scope the
user chose: extraction (both outputs) + the unique detail block. The `/endgame/expedition` page was
explicitly deferred, as was surfacing `baseUpgrades`.

Shipped:

- `dat-export/config.json` — 6 tables added (`Expedition2VerisiumCrafts`, `…Recipes`, `…Runes`,
  `…RunesWeights`, `…RemnantRewardPerArea`, `ExpeditionCategory`).
- `dat-export/resolve-expedition.ts` → `data/expedition.json` + `data/expedition.schema.json`; wired as
  `npm run resolve:expedition` and appended to the `resolve` chain; added to `sync-ui-data.ts`.
- `dat-export/resolve-uniques.ts` — emits `runeforgeTier` / `runeforge` / `runeforgedFrom` per row;
  `data/unique-items.schema.json` updated.
- `exiledata-ui`: `copy-catalog.mjs` folds `runeforgedFrom.cost` onto each `tiers[]` entry as `upgradeCost`;
  `UniqueTier.upgradeCost` added to `catalog.models.ts`; `item-detail.ts` gained a `runeforgeLadder()`
  computed + `tierLabels`; `item-detail.html` renders a **Runeforging** ladder section.

Verified: `npm run check` clean in extraction (only the pre-existing `gemSetIds` warning), UI lint + format
clean, full `npm run build` green with **5,754 routes prerendered**, and the section confirmed present in the
prerendered static HTML for `brynhand-s-mark` (3 rungs) and absent for `nebuloch` (no priced ladder).

**Recon 2026-07-28. Real, shippable data** — contrast with the two dead ends the same day
([minion-inheritance-tables](minion-inheritance-tables.md), `KeywordPopupItemReference`): this cluster answers a question we could not
answer at all — **how you upgrade a unique**.

### `Expedition2VerisiumCrafts` (718) — UNIQUE UPGRADE ladder (user-confirmed mechanic)

**Expedition is LIVE (user-confirmed 2026-07-28).** This table is the mechanic where a **unique armour/weapon is
upgraded** to its Runeforged / Runemastered version. Tiers seen:
`<base> → Runeforged <base> → Runemastered <base> → Runefather's <base>`.

**⚠️ `UniqueName` is the unique BEING UPGRADED — the INPUT, not the product.** Proven: the named unique's own
base matches `OriginalBaseType` in **301** resolvable rows and `NewBaseType` in **0**. My first reading (unique =
output, "which boss Crest *yields* which unique") was wrong. Correct reading of a row:

> unique `UniqueName` sitting on `OriginalBaseType` → the same unique on `NewBaseType`, costing
> `CraftingItemCount[i]` of `CraftingItem[i]`.

- **309 rows name a unique, and all 309 cost `1x` a boss Crest** plus Verisium — so the Crest is the *gate on
  upgrading that specific unique*: `Medved's Crest of the Circle`, `Vorana's Crest of the Scythe`,
  `Uhtred's Crest of the Chalice`, `Olroth's Crest of the Sun`. **269 distinct uniques**, Verisium 1..50,000.
  Transitions: `base→runemastered` 242, `base→runeforged` 53, `runeforged→runemastered` 11, plus 3 degenerate
  self-rows.
- **409 rows have no unique.** ⚠️ `UniqueName` there is a **SENTINEL** → `Words[18] = "Void"` (not a unique; no
  shipped unique matches `/void/i`). They cost Verisium only, never a Crest, and 391 are exactly
  `base → "Runeforged " + base`. **Unconfirmed inference:** these are the generic base upgrade for non-unique
  items. Ask before surfacing them.
- 7 rows cost **nothing** — `Starlit Ore → Kalguuran Forgehammer`, `Shattered Triskelion → The Triskelion
  Reforged`: quest/vendor conversions.

**⚠️⚠️ NEVER first-wins name-key a unique — the tiers SHARE a display name.** `unique-items.json` holds a
row per tier, so "Queen of the Forest" exists twice (ordinary on `Smuggler Coat`, runemastered on
`Runemastered Smuggler Coat`). `resolve-ritual.ts` built `uniqueByName` first-wins and picked the
runeforged variant, putting a rune tier in a Ritual bounty's `itemClass` (fixed 2026-09-05: prefer the
record with no `runeforgeTier`). Same family as the Quill Rain note below, where two rungs share a name.

**⚠️ Join on `baseItemId`, NOT the display name.** All 718 rows are distinct, but several share a base *Name*
(4 rows read "Kalguuran Forgehammer → Runeforged Kalguuran Forgehammer / Serle's Grit / 1500 Verisium"): they are
different `BaseItemTypes` row ids with the same name. I briefly mis-called these duplicate rows — they are not.

**The join is easy because we already ship every tier.** `unique-items.json` has 771 rows / 464 names, already
split **base 498 / runemastered 225 / runeforged 48** (the trade crawl sees all three tiers), and
**301 of 309** named rows land on an existing `(name, baseType)` row. All 496 source and 658 result bases are in
`base-items.json`. So this adds *edges*, not entities.

**⚠️ It exposes a real gap in our uniques dataset.** 6 of the 269 named uniques are absent from our 464:
`Gatecrasher`, `Sanson's Pillars ` (**note the trailing space — a GGG slip that breaks a name join**),
`The Immortan`, `Husk of Dreams`, `Heretic's Veil`, and `Splinter of Loratta` — that last one is a **spelling
mismatch**, our data says `Splinter of Lorrata` (one `r` vs two). Coherent cause: our uniques are
trade-crawl-derived ([unique-crawl-pipeline](unique-crawl-pipeline.md)), so a unique only obtainable by runeforging content that has
never been listed is invisible to the crawl. **This table is a dat-side source for uniques the crawl can't
see** — relevant to [uniques-feature](uniques-feature.md) Phase 2 and complements [chanceability-not-derivable](chanceability-not-derivable.md) (which noted
acquisition/boss-gating is not in the dat — for *drops* that stands, but for *runeforging* it IS here).

### `Expedition2Recipes` (321) — rune-combination recipe book

`Id`, `Runes[]`→`Expedition2Runes`, `Description`, `RuneCountRequired` (2..10), `MinLevelReq`/`MaxLevelReq`,
`Reward`→`BaseItemTypes`, `RewardCount`, `RewardGemLevel`, `QuestFlag`, `Category`, `RuneWeights`, `DisabledText`.
Categories (`ExpeditionCategory`): **Currency 92, Runes 131, Gems 61, Alloys 14, Uniques 23**. Reads directly as
"combine Tempest + Lightning → 1x Orb of Augmentation". 292/321 resolve a `Reward` base; the other 29 carry the
name in `Description` with `[Rarity|Unique]` markup our `segments.ts` already strips. Only 24 rows have
`RewardGemLevel > 0` (don't trust a non-null count here — 0 is the common value).

### Supporting tables

- `Expedition2Runes` (34) — the runes (Fire, Cold, Tempest, … , Bait) → `Mod` (`ExpeditionSentinelModRune*`) +
  tome/remnant/enemy art. **`ArchnemesisMod`/`ArchnemesisModPower` are null on all 34** — dead PoE1 columns.
- `Expedition2RunesWeights` (175) — per-rune `MinAreaLevel`/`MaxAreaLevel` gating (when each rune appears).
- `Expedition2ElementalModConversions` (93) — a `{FireMod, ColdMod, LightningMod, ChaosMod}` quadruple per Id.
  **Useful beyond Expedition:** a ready-made elemental-variant grouping for the `/modifiers` pages.
- `Expedition2WarpingRuneStatToTag` (6) — `warping_rune_add_item_tag_N` → tag (chronomancy, soul, berserking,
  marksman, decay, destruction): what a Warping Rune actually does.
- `Expedition2RemnantRewardPerArea` (25) — per-campaign-zone remnant reward, in act order.

### Chain lengths — 12 in the dat, 11 shipped

Measured from the dat with no trade join (longest path per unique, deduped by from/to base-id pair):
**12 uniques upgrade TWICE, 255 exactly once.** Of the single-step ones, **217 land on Runemastered
directly** and 38 stop at Runeforged — most uniques have no Runeforged tier at all, which is worth knowing
before assuming a uniform 3-rung ladder.

The 11 two-step ladders we ship: Brain Rattler, Brynhand's Mark, Double Vision, Hoghunt, Hrimnor's Hymn,
Hysseg's Claw, Pillar of the Caged God, Rampart Raptor, Spiteful Floret, The Sentry, Tyranny's Grip.

**⚠️ The 12th is Quill Rain, and it cannot be fixed by keying harder.** Its ladder is
`Shortbow → Runeforged Shortbow [FourBowVerisium2a] → Runeforged Shortbow [FourBowVerisium2b]` — **both
upgrade tiers carry the SAME display name**, differing only in base id. `resolve-uniques.ts` resolves a
unique's base via `baseByName` (the trade API gives display names, not ids), so the trade roster has exactly
one "Runeforged Shortbow" row for Quill Rain and the second rung has nothing to attach to. Rendering it would
mean synthesising a unique row the trade API does not list. This is the two-source model's structural limit,
not a bug — the same reason the other 7 orphans exist.

### `/expedition` — BUILT 2026-07-29, RESTRUCTURED + SHIPPED 2026-07-31 (ui `cc1c9c4`)

⚠️ **The route is now flat `/expedition`**, not `/endgame/expedition` (its redirect was deleted
2026-07-31 with all the other back-compat redirects, see [atlas-feature](atlas-feature.md)), and
the one page is now four — see [endgame-page-consistency](endgame-page-consistency.md) and [flat-feature-routes](flat-feature-routes.md):
`/expedition` (overview) + `/expedition/{runes,recipes,areas}`, on `MechanicShell`/`MechanicSidebar`
(renamed `SectionShell`/`SectionRail` in `src/app/ui/`, ui `d4a4475`, 2026-08-03).
`expedition-page.*` is GONE; `expedition.json` is no longer shipped whole (copy-catalog emits
`expedition/{index,runes,recipes,areas}.json` and `rm`s the monolith).

Two consequences worth knowing:
- **The overview page is new content** built from `KeywordPopups`, because the `Expedition2*` tables hold
  entities and not rules. Six curated ids; `Remnant` is a false friend. Details in
  [endgame-page-consistency](endgame-page-consistency.md).
- **⚠️ The rune → recipe cross-filter NEVER EXISTED — and is now KILLED, not pending (user, 2026-07-31).**
  Both this memory ("34 selectable cards… selecting a rune filters the table") and `expedition-page.ts`'s
  own doc comment ("the two halves are linked… the question the page exists to answer") described it as
  built. It was not: the shipped component had only `category` and `query` signals, and the rune cards had
  no click handler. **A doc comment is not evidence a feature ships.**
  Then the user killed the idea outright on **game grounds**: *"you don't choose the runes, they are
  randomly rolled."* Runeforging hands you what it rolls, so **"I have a Ward rune, what can I get?" is not
  a question a player can act on** — the filter would answer nobody. **Do NOT re-propose it** (I carried it
  as a backlog item for days). Second lesson, bigger than the first: I validated the *data shape* (rune →
  recipes is a clean join) and never validated the *mechanic*. Check how the player actually interacts
  before designing an affordance around a field.

Rune reference: 34 cards (glyph on the game's bronze rune-slot medallion, name, Rare badge, area-level
span, effect lines). Recipe table: 321 rows (rune count, cost icons with multiplicity, linked reward).

Files: `exiledata-ui/src/app/features/endgame/expedition/{expedition-overview,expedition-runes,expedition-recipes,
expedition-areas}-page.{ts,html}` + `expedition.{service,models}.ts`, a block in `copy-catalog.mjs`,
routes in `app.routes.ts`, nav in `browse-shell.ts` (now the Expedition rail in `ui/section-nav.ts` + the
`NAV_MENUS` entry in `ui/site-nav.ts`);
`exiledata-extraction/dat-export/extract-expedition-art.ts` (`npm run extract:expedition-art`) + rune
name/effect/rare enrichment in `resolve-expedition.ts`.

**⚠️ Three findings worth keeping:**

1. **A rune's NAME and EFFECT are in `KeywordPopups`, keyed `<Runes.Id>Rune`** — not in `Expedition2Runes`
   and NOT on the mod (`Mods.Name` is `""` on all 33, and the marker stat is untranslated, so the mod route
   returns nothing and reads as absent data — I had previously documented "rune effect text is empty by
   design", which was wrong). `Definition` is the tome tooltip: **line 0 is the display name**, then
   `<who> gain(s):` sections (`Monsters gain:` ×27, `Remnant gains:` ×5, `Runes gain:` ×1; `Prismatic` alone
   headerless). **Prefer line 0 over `Term`:** `Gasp` is the rune the game calls the **"Volcanic Rune"** and
   only line 0 says so. `Bait` has no row (no mod either, shares Power's art) → name falls back to the id;
   the resolver prints a ⚠ for any such rune.
2. **Rare runes come off the art filename** — 11 of 34 are filed `TomeRareRune*` vs `TomeRune*`. Corroborated
   by the bands: every rare rune starts at area 15+ (Time/Life/Death at 70), commons at 1–4.
3. **⚠️ The dat's art path is NOT the bundle path for UI images.** `Art/2DArt/UIImages/…` does not exist at
   `art/2dart/uiimages/…` (2 stray files); the texture is under `art/textures/interface/2d/2dart/uiimages/…`.
   This is why the icons first looked absent — a fresh instance of [dont-declare-data-absent](dont-declare-data-absent.md).

### Excavation rooms added to the page — SHIPPED 2026-07-30 (ext `521c644`, ui `ceef244`)

`resolve-expedition.ts` now also emits **`encounterAreas`** — the 12 `ExpeditionSubArea_<biome>` rooms an
excavation opens into (Smuggler's Den, Sulphur Mines, Derelict Catacombs …), rendered as linked chips under
Areas on `/endgame/expedition`. **They are NOT in `ExpeditionAreas`** (which holds only the 11 logbook types
+ 4 boss arenas), so they are scanned out of `WorldAreas` by id prefix. Two exclusions matter:
`*Boss` (already in `areas`) and **`ExpeditionSubArea_Kalguur_Act1..4`, which are the CAMPAIGN dig sites**
(Lost Catacombs / Skull of the Titan / Mystic Refuge / Deserted Post) and belong to their acts.

⚠️ **`ExpeditionSubArea_BlackKnightBoss` (Tomb of the Fallen Knight, level 80) is a FIFTH boss arena that
`ExpeditionAreas` omits**, so it is missing from the page's boss table. Left as-is, noted in the resolver.

The 12 rows are BARE — a name and a backdrop, no boss/monsters/relics/mods, all level 65 — hence names-only
and chips rather than a table. They live here because nothing else references them: they are `kind: 'other'`
in areas.json and act pages deliberately don't list mechanic sub-areas ([campaign-quests-feature](campaign-quests-feature.md)).

### ✅ Runeforged gems are now on /skills + /supports — DONE 2026-08-01, ui `66a0df4` (since pushed, on origin/main)

**Expedition is registered as a skill SOURCE.** 23 skills + 7 supports appeared; `/skills` 366 → 389,
`/supports` 536 → 543, unlinked recipe rewards 61 → 8. Each gets a hub, a detail page and a Source line
linking to `/expedition/recipes`. Routes needed no work — `app.routes.server.ts` enumerates the hub, gem
and support routes from the emitted files on disk.

**⭐ Membership is derived from the RECIPE DATA, never the `runeforged` tag.** Verified exact: of every
base any recipe rewards, precisely 30 are gem-shaped and all 30 carry the tag. **The tag alone would be
wrong — 817 bases carry `runeforged`, because it also marks rune-crafted GEAR.** Deriving from recipes
also means a gem added to a recipe later is picked up for free.

`Olroth's Hubris` / `Olroth's Conviction` are runeforged supports that **no recipe rewards** (and they
have no `skillId`) — they're lineage supports and already had pages that way. Left alone rather than
given an invented source. So 30 recipe-rewarded + 2 lineage = the 32.

Two bugs found by cross-checking route counts against the data, both fixed in the same commit:
- **⚠️ `data/skills/` was written but never cleared**, unlike items/mods/gems/tips. Because the hub route
  is enumerated from those files on disk, a skill leaving the index kept a **live prerendered page** —
  orphaned, in the sitemap, linked from nowhere. **40 had accumulated** (`player_melee_*`, `do_nothing`,
  `conductivity`…), survivors of the granted-skills fix that removed 21 skills. Routes 6215 → 6175 once
  cleared; `verify-build` now rejects any orphan (guard confirmed by planting one).
  **Lesson: a build output directory that is written but never cleared is a stale-page factory.**
- **`base` was emitted as a skill source with no filter chip and no label** — base-inherent skills were
  unfilterable with a blank Source cell. The source union is now SHARED between the build and both list
  pages, so a new path can't be emitted without a chip.

### ⚠️ (historical) The runeforged gem family was invisible in the UI

The `Gems`-category recipes (61) reward **32 `runeforged`-tagged gems — 23 skill + 9 support**, art
`2dart/skillicons/expedition*`, the 0.5.4 "Runes of Aldur" additions (Animus Splinters, Frostflame Nova,
Leylines, Hollow Shell, Skyfall, Concussive Runes …). They are in `base-items.json` with full gem records but
appear on **no page**: they carry `gem.cuttable: false`, so `copy-catalog.mjs`'s skills tier drops them at the
`activeSpirit` filter (line ~1957), and no other acquisition path (granted / inherent / ascendancy) claims
them — **an Expedition recipe is their only source, which the skills pipeline has no notion of.** 30 of the
38 unlinked reward bases are these; the rest are levelled uncut-gem bases (one page covers all levels) and
the Olroth's-Boon logbook quest items. `copy-catalog` reports the count each run.

~~**The fix is to register Expedition as a skill SOURCE**~~ — **DONE 2026-08-01, see the section above.**
(One correction to the old note: it said 9 supports were missing; only **7** were — the 2 Olroth's ones
are lineage supports and already had pages.)

### Also open (not blocking)

- **Per-tier unique mods.** 0 of 273 upgraded rows have crawled mods, so the ladder shows base stats only.
  A crawl pass over the upgraded baseTypes (`<name>|Runemastered <base>` keys, per
  [unique-crawl-pipeline](unique-crawl-pipeline.md)) would fill them in — and only then does rendering a full `app-item-tooltip`
  per rung become honest (today it would draw a complete-looking unique with an empty mod section).
- ~~**`Expedition2RemnantRewardPerArea`** (25 campaign areas) awaiting the quest/campaign section.~~
  **DONE 2026-07-30**: all 25 resolve and render on their `/campaign/area/<slug>` page as an "Expedition
  remnant" row, keyed through `areas.json` `idAliases`. See [campaign-quests-feature](campaign-quests-feature.md).
- **`Expedition2ElementalModConversions` (93)** — a `{fire, cold, lightning, chaos}` mod-variant grouping for
  `/modifiers`. Unrelated to Expedition in practice; standalone small win.
- **8 dat upgrade steps have no trade-API row**, reported by `resolve:uniques` on every run:
  `Splinter of Loratta` (we ship `Splinter of Lorrata` — one `r`), `Quill Rain`, `Gatecrasher`,
  `Sanson's Pillars ` (trailing space), `The Immortan`, `Husk of Dreams`, `Heretic's Veil`, `Calgyra's Arc`.
  Adding dat-side uniques is [uniques-feature](uniques-feature.md) Phase 2 territory.

### `NewUniqueName` — BUILT 2026-11-13 (expedition.json `uniqueForges`; ui `forges`/`forgedFrom` lines on the
ore and unique detail pages). copy-catalog PREDICTS the ore route before the item loop (unique views come first)
and throws after the loop if the prediction or a unique route is wrong. baseUpgrades now 404.

`Expedition2VerisiumCrafts.NewUniqueName` (-> Words) is set on only **5 of 718** rows, all `UniqueName = Void`:
a unique-specific **Starlit Ore** currency forged at the Verisium Anvil into a named unique (Venerable -> Eyes of
the Runefather, Revered -> The Unleashed, Veridical -> Eventide Petals, Warding -> Duality, plain -> Serle's
Grit). Present in 0.5.5f too. Before the build, resolve-expedition filed them as plain `baseUpgrades` (ore -> base) and the
ore pages only said "forge a new Unique item". Proposed, and built as such (ext `c9f7e0a`, ui `fa47e46`): ore page "Forges <unique>", unique page "Forged from
<ore>"; `baseUpgrades` now excludes the `NewUniqueName` rows. Unnamed `_c5` = [4429] on all five, meaning unknown.

### Needs the USER, not me

- **The 409 no-unique `baseUpgrades`** — Verisium-only, never a boss Crest, 391 exactly
  `base → Runeforged base`. Unconfirmed inference: the generic base upgrade for non-unique items. Decides
  whether they belong on base-item detail pages. Shipped but unsurfaced.
- **Spot-check the tier distribution in game.** 217 uniques' single step lands on *Runemastered* while only
  38 stop at *Runeforged*, and only 12 chain both. If those 217 really do pass through a Runeforged step
  first, the 409 rows above are probably that missing first rung — both questions resolve together.

### Agreed placement (user, 2026-07-28)

- **VerisiumCrafts → the unique DETAIL pages** (the upgrade ladder + costs), not a standalone page.
- **Recipes + Runes + RunesWeights → a NEW `/endgame` section with a page per mechanic**, Expedition first.
  Logbooks are a special endgame atlas area; remnants carry 2–10 runes and you pick a reward.
- **`Expedition2RemnantRewardPerArea` → the future quest/campaign section.** These are *campaign* rewards:
  specific campaign areas have a remnant with a guaranteed reward. Extract now, surface there later.
- A handful of uniques come **only** from this mechanic — likely among the 6 absent from our trade-derived
  dataset. (Runeseeker's Call is NOT one: it's in our data on `Runic Fork` and upgrades to `Runemastered Runic
  Fork` for 50 Exceptional Verisium + Olroth's Crest.)

### ⚠️ Tooling gotcha: the vendored schema is STALE for this cluster

`_schema.min.json` fails the clip guard on `Expedition2Recipes` (schema 186B vs file 185B) and
`Expedition2Runes` (108B vs 104B) — "drift is not append-only", so `extract-tables-clip.ts` refuses both. The
**network** schema (what `npm run extract:tables` actually uses) matches this build exactly: it renames
`Expedition2Runes.ModType` → **`Mod`** (→`Mods`), adds `TomeArt2`, and adds `Expedition2Recipes.RewardGemLevel`.
`data/table-catalog.json` and `DATA-TABLES.md` were generated from the **vendored** schema, so their column
names for these two tables are wrong. Use the network schema here.

**Probe technique worth reusing:** to investigate tables without leaving `config.json` dirty, swap in a minimal
config, run `extract-tables-clip.ts` with `DAT_TABLES_DIR=<scratch>` and `--allow-missing`, and restore the
original bytes in a `finally`. Join against the already-extracted `tables/English/*.json` for common targets.

Related: [uniques-feature](uniques-feature.md), [unique-crawl-pipeline](unique-crawl-pipeline.md), [equipment-page-revamp](equipment-page-revamp.md), [vendor-recipes-feature](vendor-recipes-feature.md).

## 2026-08-04 — the overview moved into the resolver, and WHY the three mechanics' shapes differ

The overview (6 curated KeywordPopups sections) was built in `copy-catalog.mjs` because the
`Expedition2*` tables weren't extracted when the page was written. Now `resolve-expedition.ts`
emits it and copy-catalog passes it through, like the temple and the Atlas. Uncommitted at time of writing:
ext `resolve-expedition.ts` + `data/expedition.json` + `expedition.schema.json`; ui
`data-src` + copy-catalog + models + the page template.

⚠️ **TWO SHAPES FOR TWO SOURCES — verified, don't "unify" them.** The question "shouldn't all three
mechanics match?" has a real answer:
- **An authored explainer blob**: ONE `ClientStrings` row with `<white>{Heading}` /
  `<default>{prose}` markers. Sections have a heading and NO id, because they aren't terms. Only
  `IncursionInfoPopup` exists — checked properly: of **9619** ClientStrings rows, 5 match
  `*InfoPopup` and only that one is a mechanic explainer; widening to every row >250 chars naming
  atlas/expedition/logbook/waystone gives 22 and **they are all PoE1 `TutorialPanel*` leftovers**
  (Shaper's Orbs, Alva Valai in Act 7, Ward "introduced in the Expedition League"). ClientStrings2: zero.
- **Per-term glossary definitions** from KeywordPopups: `{id, term, text, lines}`.

So temple `overview` = blob (+ a separate `glossary` = terms); atlas + expedition
`overview` = terms, because the game never wrote them a blob. The field name describes the ROLE on
the page, the shape follows the SOURCE. Expedition was the only wrong one: temple's shape on atlas's
source, throwing away the `id` it had and tracking the `@for` on display text.

**The move DELETED code, which is the tell that it belonged in the resolver.** `keyword-popups.json`
ships segments ALREADY PARSED, so splitting a definition into paragraphs in copy-catalog meant walking
segments and cutting the text ones in place to avoid dropping the link ones (~20 lines). The resolver has
the raw `Definition` and just splits on `\n` then `parseSegments` each line (~8).
Everything it needed was already there — it reads KeywordPopups and builds `keywordById` for rune
names, and imports `parseSegments`.

**Verification worth repeating for any resolver-move:** diff the OLD served slice against the NEW one
field-by-field, not by eyeballing the page. 5 of 6 sections came out byte-identical; the 6th differed by a
single **trailing space** the old segment-walker left before a `\n` (the resolver trims). All **10**
keyword cross-links identical. Regenerating `data/expedition.json` touched nothing else —
`provenance.extractedAt` only.

⚠️ **`expedition.schema.json` says `additionalProperties: false` and NOTHING VALIDATES IT.**
Hand-checking the data against it found `encounterAreas` (added 2026-07-30) had never been added —
the schema had been silently wrong for days. Added it. **Any new top-level field needs the schema entry in
the same commit; no test will catch it.**

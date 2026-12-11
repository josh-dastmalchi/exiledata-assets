---
description: "/filter loot-filter generator — single Density knob + price-free AreaLevel-adaptive gear/gold; client-side compile, filter-catalog.json artifact, collapsible level-aware previews"
type: project
updated: 2026-12-11
---

# Filter generator feature

The **Loot-Filter Generator** (one of ExileData's two co-equal products per `exiledata-ui/docs/PRODUCT.md`;
design in `docs/COMPOSITION.md` + `docs/DOMAIN.md` + `docs/USEFULNESS-PRIOR-ART.md`; example filters in
`docs/filter-examples/`). MVP shipped 2026-07-07 at `/filter` in `exiledata-ui/src/app/features/filter/`.

**The MVP is one knob: `minDensity` = minimum value per inventory slot** (COMPOSITION.md §8's
`densityThreshold`; Density = MarketValue ÷ footprint = `value ÷ size.cells`). Compiles the live
valuation snapshot (`/api/valuation/snapshot`, currency + unique prices in exalted) into a downloadable
`.filter`. **Client-side compile** (both catalog + snapshot are already in the browser) → text Blob
download; no backend. Route is **CSR-only** (`RenderMode.Client` in `app.routes.server.ts`, like
`/valuation`) since it needs the runtime snapshot. (Update 2026-12-11: no longer CSR-only. Since ui `19e2e5c`
(2026-08-04) /filter prerenders its frame and skips the snapshot fetch on the server via `isPlatformBrowser`;
see [nav-seo-crawlability](nav-seo-crawlability.md). Its nav entry now lives in `NAV_MENUS`, `ui/site-nav.ts`.)

Files: `filter.model.ts` (Block/Style types + `.filter` serializer), `filter-compiler.ts` (pure
`compileFilter(config, snapshot, catalog)` — framework-free, unit-tested in `filter-compiler.spec.ts`),
`filter-page.ts/.html` (reuses `<app-browse-shell [showSidebar]="false">`; nav link added in
`browse-shell.html` `#sectionNav`).

Key design decisions (non-obvious):
- **Priced buckets (currency+uniques) ranked by the knob; gear+gold handled price-free** (see below);
  gems/other unpriced fall through to game default (shown). Sounds (`PlayAlertSound`) only on the top
  tiers: currency/unique tier 3 = sound 6, tier 2 = sound 2, gear excellent = sound 3; everything else
  silent (incl. ambiguous uniques, gold, allowlist, all hides).
- **Graded tiers BOTH ways from the floor**: above → Show, ratio ≥100×/≥10×/≥1× = tier 3/2/1 (loud→
  quiet). Below → **Hide but graded** (near ≥0.1× = reads like a low tier on reveal, mid ≥0.01×, trace
  <0.01× tiny). PoE2 lets you reveal hidden drops with the highlight key, so below-floor items stay
  hidden-by-default but styled for the reveal, NOT nuked.
- **Stack-aware currency**: a stack is one slot, so a unit below the floor still Shows once a big enough
  stack clears it — `Show … StackSize >= ceil(floor·cells/unitValue)`, grouped by threshold. `maxStack`
  (currency.stackSize) in filter-catalog.json → an item that can't clear even at a full stack is hidden.
- **Ambiguous-unique "maybe" style** (`maybeStyle`): a unique aggregates to its DROP base (best value);
  if >1 unique shares that base (`ambiguous`) it does NOT get the confident tier colour — instead a
  distinct muted parchment text + Moon minimap + no sound; font still scales with best possible tier
  (size hints potential, colour says "unidentified"). Not the old dampen-in-place.
- **Always-show allowlist** (curated const in filter-compiler.ts): Quest Items, Trial Coins (Sekhema),
  Reliquary Keys (BaseType list), Relics, Inscribed Ultimatum, Uncut gems. Class names taken verbatim
  from the reference filters (known-good in-game tokens). Seed of a future curated-toggles layer
  (poe2filter.com config vocab: showQuestItems, hideUncutGemsBelowLevel, …).
- **Priced blocks use BaseType-only** conditions (base names are globally unique) → sidesteps any
  Class-name plural/singular mismatch.

**Data join = new `filter-catalog.json`** emitted by `scripts/copy-catalog.mjs` (next to the
`valuation-art.json` builder): slim lookup giving footprint (`cells`) + unique-base grouping, so the
browser never loads the 9.4 MB `base-items.json`. Currency keyed by `catalogId` (base Metadata id) +
normalized-name fallback (normName must match copy-catalog's); uniques keyed by name. **Uniques dedup
to the base tier** — `unique-items.json` has base + Runeforged/Runemastered rows; only the base tier
drops, so filter out `/^Rune(forged|mastered) /` baseTypes (else last-wins picks the upgraded name).
Name-join verified complete: 464/464 uniques + all real currency resolve vs `worker/src/generated/
catalog-map.ts` (the 1587 "misses" are all equipment, never in the currency bucket).

**Local dev needs the valuation snapshot** (page reads `/api/valuation/snapshot`, which is empty
locally). Don't run the poller locally — instead `npm run restore:valuations`
(`worker/scripts/restore-valuations.mjs`) pulls the real prod valuation tables via plain
`d1 execute --remote SELECT`s (ordinary reads — NO prod lock; deliberately NOT `d1 export`, which takes
a snapshot lock + briefly makes prod unavailable) → builds `INSERT OR REPLACE` → `d1 execute --local
--file` (imports `poller_state` so the local harvest stays gated). Then `worker:dev` serves real data
from D1's cold-cache fallback (no R2 locally). Documented in DEVELOPMENT.md. Verified: 643 currency +
448 uniques (league "Runes of Aldur"), 0 unresolved in compile.

**Gear + gold (shipped, price-free, AreaLevel-adaptive — ONE self-adjusting filter, not staged files):**
`copy-catalog` emits `filter-catalog.json` `gear[]` = weapon/armour bases ranked WITHIN class by stat
ceiling (weapon DPS / best armour defence) → `desir` 0..1 + `dropLevel` (Rune-prefixed excluded). The
key insight (user's): a high mod roll on a weak base is useless — base damage caps it — so base
desirability gates before mod tier. Compiler: excellent (desir≥0.9) Show at `UnidentifiedItemTier≥2`,
good (≥0.7) at ≥3 (the PoE2 "how many strong mods" signal, needs no data); AreaLevel leveling window
(show recent gear while `AreaLevel ≤ dropLevel+~20`, bucketed [25,45,65]); weak+out-of-window bases
Hidden. Gold = NeverSink AreaLevel-scaled StackSize floors (`GOLD_BANDS`). Model gained
`areaLevelMax`/`unidentifiedItemTier` conditions.

**Previews (shipped):** three collapsed `<details>` — currency + uniques (by value, shown+graded-hidden;
value-based so level-independent) + a **level-aware gear preview**. A preview-only "zone level" selector
(presets 20/45/65/82 + number input) drives pure exports `gearPreviewAt(gear, areaLevel)` (highlights +
leveling shown, weak/out-leveled → hiddenCount) and `goldFloorAt(areaLevel)`. Currency stays a `<pre>`
raw-text `<details>` too. Component maps everything through one shared chip renderer.

**Valuation harvest cadence:** bumped 6h→hourly (`VALUATION_HARVEST_INTERVAL = 55*60`) — poe2scout's daily
PriceLogs are just history; `CurrentPrice` (what we store) moves intra-day (~8-10% in 6.5h). Ships via
git push to exiledata-ui main. (Thin-market noise like a transmutation-shard priced on 1 listing is
upstream poe2scout, left as-is — rare; low-listing ≠ worthless, e.g. reliquary keys, so no auto-hide.)

Everything above is committed + pushed to exiledata-ui main (deploys via Workers Builds); 15 vitest tests.

**Gear-value expansion (shipped 2026-07-08) — Normal/Magic bases that matter beyond stat-ceiling desirability.**
Four new categories, because a white/blue item can be worth keeping for reasons the desir×UIT model misses:
- **Exceptional** (universal, condition-only, no base list): `Show Corrupted False, Quality >= 20`
  (any rarity) + `Sockets >= 3/2` class-gated (SOCKET3 = Body Armours/Bows/Crossbows/Quarterstaves/
  Staves/Talismans/Two Hand Maces; SOCKET2 = the rest). Emitted right after the allowlist (highest signal).
- **Chance bases** (CURATED const `CHANCE_BASES` in filter-compiler.ts): `Show Rarity Normal, Corrupted
  False, BaseType==…`. Curated — NOT data-driven — because (1) chanceability isn't uniform (some high-tier
  uniques are boss-drop-only, no data flag) AND (2) **poe2scout prices ONLY currency + uniques, no
  base-item market** (confirmed: worker/src/poe2scout.ts discovers only CurrencyCategories +
  UniqueCategories; base value would need the GGG trade API, which we have no harvest plan for). So curated
  is PERMANENT for base value, not a stopgap. Seeded from NeverSink's active lists (all validated vs 0.5.x
  catalog): `CHANCE_BASES` = Heavy Belt, Utility Belt; `EXOTIC_BASES` = ~48 super-exotic/Kalandra/pseudo-craft
  bases (a separate `Show Rarity Normal Magic Rare`, no ilvl gate); `EXOTIC_ENDGAME_BASES` = Breach Ring
  (rides the ilvl>=82 craft block). Extend these consts as meta shifts.
- **Top / craft bases** (DATA-DRIVEN): top base per class (`desir >= 0.98`, grouped by new `cls`) +
  curated `EXOTIC_BASES` (Breach Ring) → `Show Corrupted False, ItemLevel >= 82, Rarity Normal Magic`.
- **Jewellery** (Ring/Amulet/Belt — absent from `gear[]` because `ceiling()` returns null for
  accessories): new `jewellery[]` in filter-catalog.json (67 bases). Tiered by mod count, not desir:
  `Show Rarity Rare, ItemLevel >= 82, UnidentifiedItemTier >= 3`; plain endgame Normal/Magic accessories → Hide.
- **Model gained** `quality` / `sockets` / `corrupted` (True/False) / `itemLevelMin` (ItemLevel >=) /
  `areaLevelMin` (AreaLevel >=) conditions. Gear entries gained `cls`. Pure preview exports:
  `chancePreview()` (always), `topCraftPreviewAt(gear, lvl)` (gated ≥ CRAFT_ILVL 82), `jewelleryPreviewAt(jewellery, lvl)`.
  Previews render as sub-groups inside the Gear `<details>`. Grounded in NeverSink's Chancing/Exceptional/
  EconomyCraft/Jewellery sections (docs/filter-examples/). 19 vitest tests pass; build + lint clean.
- Update 2026-12-11: chance bases changed the next day (ui `3aa58aa`). `CHANCE_BASES` is now `{ base, unique }`
  pairs (membership still curated, ratified with the user) and each is surfaced only when its target unique's
  live price clears the bar (`chanceBasesAt`). `chancePreview` is no longer a compiler export; it is a computed
  on `filter-page.ts` reading `result.preview.chance`.

**DONE (2026-07-08): Runeforged/Runemastered modelled as linked crafts.** They are pre-baked BaseItemTypes
that are CRAFTS of a droppable base (shared ItemVisualIdentity, rune effect baked as implicits), not
standalone drops. Now an explicit LINK (not folded): `resolve.ts` derives `runeTier` + `runeBase` (parent
id) on each variant and `runeForms[]` on each parent (name-strip to parent, verified by class; equipment
only so the "Runeforged Blades" Support Gem is untouched; 787 variants → 529 parents, 2 no-parent orphans
logged: "Runemastered Verisium Cuffs" = unique The Prisoner's Manacles, "Runemastered Venerable Defender" =
class-mismatch Buckler vs Shield base). The `/^Rune(forged|mastered) /` regex is RETIRED — copy-catalog now
keys off `b.runeTier` (gear/jewellery/unique-drop filters). UI: variants hidden from the browse grid + search
(kept in the slice → their own prerendered detail pages survive), surfaced via a "Rune-crafted forms" section
(link + baked implicit) on the parent detail + a back-link on the variant. Model fields on BaseItem:
`runeTier`/`runeBase`/`runeBaseName`/`runeBaseSlug`/`runeForms`. Extraction commit is LOCAL-ONLY (that repo
has no reachable remote); the deploy carries it via the vendored `data-src`. NOTE: lint-staged prettier
reformats the large `data-src/*.json` on commit → giant (cosmetic) diffs; consider `.prettierignore` for data-src.
(Done: `data-src/` is in `.prettierignore`.)

Next (shaped, not built): richer curated toggles + the price-free **gear usefulness baseline**
(dropLevel + stat ceiling, AreaLevel-banded — COMPOSITION.md §6.5). See [local-dev-and-deploy](local-dev-and-deploy.md),
[currency-arbitrage-feature](currency-arbitrage-feature.md), [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md).

---
description: "/guide + /buffs glossary from KeywordPopups + BuffDefinitions; per-section keywords/ slices (keywords.json retired 2026-12-11) + keyword-tips.json for the app-wide term tooltips"
type: project
updated: 2027-01-01
---

# KeywordPopups glossary

> **Data shape (since ui `732d064`):** there is no single `keywords.json`. copy-catalog writes one slice per
> /guide section and /buffs category (`keywords/{guide,buffs}/<key>.json`, + `index.json` per landing): the
> section's terms, flattened tips for every term they link to, and every section's count. It IMPORTS
> `guide-sections.ts` / `buff-sections.ts` (Node strips the types), so keep those plain data, and it warns
> on curated ids missing from the glossary. Pages call `GuideService.loadSlice(kind, key)` +
> `bindSlicePage()`. The history below still names the `keywords.json` map and `load()` that these
> replaced. ⚠️ A glossary id RENAME drops a curated term silently from the page (HitDamage -> Hit at
> 0.5.5b went unnoticed until this warning existed).

The **`/guide`** term glossary **SHIPPED + deployed 2026-07-09** (exiledata-ui `2c00327` +
exiledata-extraction `24fc858`, both pushed to `main` → Cloudflare Workers Builds deploy). It renders
PoE2 terms from the game's own `KeywordPopups` table (the in-game hover glossary / "Key Game
Mechanics": Armour, Evasion, ailments, damage types, …).

**Data source — `KeywordPopups`** (extraction repo): 1,026 rows, columns `Id` / `Term` /
`Definition` (+ `ItemReference`→`KeywordPopupItemReference` (~214) and `ModReference`→
`KeywordPopupModReference` (~37) FKs, UNUSED so far). Definitions use classic `[TargetId|Label]`
cross-link markup pointing to sibling rows by `Id`. ~262 rows are empty/placeholder (incl. `Test`)
→ **764 usable terms**. NOTE: `table-catalog.json` `Definition` samples are truncated; only the real
extraction has full text.

**Pipeline** (follows the bestiary precedent — see [dataset-backed-page-recipe](dataset-backed-page-recipe.md)):
- `dat-export/config.json` → `KeywordPopups`; `dat-export/resolve-keywords.ts`
  (`npm run resolve:keywords`) parses `[TargetId|Label]` into a `segments` array and emits
  `data/keyword-popups.json` (+ `.schema.json`, provenance). In the `resolve` chain + `sync-ui-data.ts`.
- `exiledata-ui/scripts/copy-catalog.mjs` emits the per-section slices under **`public/data/keywords/`**
  (the `/guide` and `/buffs` source) and `keyword-tips.json` (the app-wide term tooltips). Vendored as
  `data-src/keyword-popups.json`.

**UI feature `src/app/features/guide/`:**
- `GuideService` — TransferState-first slice loader (`loadSlice(kind, key)`); `keyword(id)` is the tooltip
  lookup API. The curated list is resolved at build time by copy-catalog, not in the service.
- `guide-sections.ts` — hand-curated `{id,label,blurb,termIds}[]`. Currently **9 sections**: Damage,
  Defences, Ailments & Status Effects, Critical Hits, Stun & Crowd Control, Life/Mana & Resources,
  Attributes, Skill Types, Items & Rarity. (Offensive Mechanics was dissolved — Conversion/Gain +
  Culling Strike → Damage; Penetration/IgnoreResistances/Exposure + Overwhelm → Defences; Impale →
  Ailments.) To grow: edit this file, no data change.
- `KeywordDefinition` (`app-keyword-definition`) — reusable INLINE renderer: definition text +
  cross-link `<span>`s; **the tooltip infrastructure**. Presentation-agnostic (inherits colour/size/
  align from host).
- `KeywordPopup` (`app-keyword-popup`) — the boxed in-game-tooltip look (dark panel + gold title +
  `tt-sep`) wrapping `KeywordDefinition`. NOT used on `/guide`; kept as the Phase-2 tooltip primitive.
- `guide-page` — `/guide` = landing (section tiles) and `/guide/:section` = one dedicated page per
  section (title header + each term as plain **h3 title + `KeywordDefinition`**, NOT boxed). Sidebar
  of sections (`browse-shell` `customSidebar` + `[sidebar]`, mobile opener like bestiary) with
  `routerLinkActive`. Routes `/guide` + `/guide/:section` in `app.routes.ts`; **prerendered per
  section** via `app.routes.server.ts` `getPrerenderParams` (imports `GUIDE_SECTIONS`); static nav
  link in `browse-shell.html`.

**Cross-link tooltip = CDK Overlay** (in `KeywordDefinition`). A cross-link on hover/focus opens a
`@angular/cdk/overlay` (v22, already a dep) tooltip previewing the target term — body-level so it
**escapes `<main class=overflow-y-auto>` clipping**; `flexibleConnectedTo(origin)` with
`withFlexibleDimensions(false)` (flexible dims offset `center` on wide screens),
`withGrowAfterOpen(false)`, `withPush(true)`, `withViewportMargin(8)`, above/below flip,
`scrollStrategies.reposition()`. Hover open/close delay 120/100 ms; focus opens immediately.
`OverlayModule` is imported into the component (provider safety); `styles.css` has
`@import '@angular/cdk/overlay-prebuilt.css'`. Clicking a cross-link scrolls to that term if on-page.

**Whitespace gotcha (in `KeywordDefinition`):** the definition is an inline flow under
`white-space: pre-line`. It MUST stay whitespace-tight — a newline between a link label and following
text renders as a stray space before punctuation ("Hits ."). The flow is `<!-- prettier-ignore -->` +
hand-formatted (close-bracket-on-next-line); links are inline `<span role=button>` (NOT `<button>`).

**Strategy = guide first, THEN app-wide tooltips.** Phase 2 = **keyword term tooltips on item pages,
IMPLEMENTED (not yet committed/deployed as of 2026-07-09; shipped as ui `a82e1e0`, 2026-07-10).** Approach = **preserve the game-authored
`[TargetId|Label]` links** (NOT fuzzy text-matching): the stat-description `fmt` templates are full of
them (14,542 occurrences), `stripLinks` (stat-render.ts:140) was throwing them away, and **98%
resolve verbatim** to glossary ids (rest — orb/DNT/unique ids — degrade to plain text).

- **Extraction:** `dat-export/segments.ts` (NEW) = shared `parseSegments` (lifted from
  resolve-keywords.ts). `stat-render.ts` adds `renderModSegments` (sibling of `renderModLines`; splits
  on `\n`, keeps links via parseSegments). `resolve.ts` emits `*Segments` siblings NEXT TO each plain
  string field: base `implicitSegments`, affix `lineSegments`, currency `effectSegments`/`usageSegments`,
  flask `effectSegments`, gem `skillDescriptionSegments`/`supportTextSegments`/`qualitySegments`/
  `altQualitySegments` + `skillStats[].baseSegments`/`levels[].lineSegments`, augment `lineSegments`/
  `bondedSegments`, grants `lineSegments`. Segments emitted only when a link exists (single-string fields)
  or always index-parallel (line arrays). Regenerate: `resolve:catalog` + `sync:ui`.
- **UI:** `guide/keyword-line.ts` (NEW) `app-keyword-line` = the extracted inline primitive (segments →
  text + hoverable CDK-overlay term links); `KeywordDefinition` is now a thin wrapper over it.
  `catalog.models.ts` gains optional `LineSegments`(=`KeywordSegment[][]`) siblings. Render sites swapped:
  `item-mods`, `item-tooltip`, `augment-effects`, `gem-detail`(+ts computeds), `mods-page`(+ts, incl.
  `combineSegments` for tier-range headlines), `item-detail` runeForms. `copy-catalog.mjs` field-by-field
  rebuilds patched to carry siblings: rune forms, granted/desecrated pools, augment slice.
- **Payload:** links render from baked segments alone; the tip map is needed ONLY for the hover PREVIEW,
  so `GuideService.loadLazy()` fetches it **browser-only** (never inlined into the thousands of prerendered
  item pages). At this point the map was the ~700KB `keywords.json`; the slim `keyword-tips.json` below
  replaced it.
- **Hydration gotcha:** item/gem/augment DETAIL bodies were `@defer (hydrate never)` (static, no client
  JS) → interactive tooltips can't run there. Changed to **`@defer (hydrate on hover; hydrate on
  interaction)`** so they hydrate lazily on engagement (deep-link still loads inert; no /data fetch until
  interaction). Angular 22: incremental hydration is ON by default (`withIncrementalHydration()`
  deprecated/no-op). Hydrated browse grid + `/mods` + augments-grid get tooltips immediately.
- **Coverage gaps (by design):** unique tier `mods` come from the trade crawler (`unique-mods.json`, no
  segments) → render plain; mods-page/augments clustered range-merged headlines have no direct segments
  (combineSegments handles mods-page tier families; augment clusters stay plain). gem grid cards are
  name-only (tooltips only on the gem detail page). Verified: build prerenders 4532 routes clean; item
  detail 1 span, mods/amulet 208 spans, augments 6 spans, NO 700KB map inlined in item pages.

Earlier Phase-2 alt (not taken): `KeywordPopupItemReference` example-item embeds via `<app-item-tooltip>`
([ingame-item-frame](ingame-item-frame.md)); example-mod embeds riskier.

**2026-07-21 — Guide-hub expansion v1 (BUILT, NOT committed/deployed):** the glossary is now ONE part of a broader Guide hub.
- **BuffDefinitions = a SECOND glossary source.** `resolve-keywords.ts` now also reads `BuffDefinitions` and merges concrete buffs/ailments/charges/charms/curses/heralds/shrines/immunities/skill-stances/stat-buffs/links into the SAME `keyword-popups.json` map, tagged `source:'keyword'|'buff'` + `category` (buffs only). Filter = whitelisted `BuffCategory` (the reliable discriminator; `Invisible` barely discriminates) − engine/monster/dev-placeholder noise, deduped by display name; **KeywordPopups always wins id/name collisions.** Config now extracts `BuffCategory,Invisible,IsSkillBuff` on BuffDefinitions. Result: **1,610 terms = 764 keyword + 846 buff.** Schema + `keyword.models.ts` gained optional `source`/`category`.
- **New `/buffs` page** (`guide/buffs-page.ts` + `buff-sections.ts`, the plain shared section list à la `guide-sections.ts`): faceted catalog (12 category pages) over the `source==='buff'` terms, same layout/renderers as `/guide`, prerendered per category via `app.routes.server.ts` (imports `BUFF_SECTIONS`). Routes `/buffs` + `/buffs/:category`.
- **Nav → dropdown groups** (`browse-shell.html/.ts`): the flat top-row became 5 menus — Items (Uniques&Bases, Modifiers), Skills (Skills, Passives), Bestiary (link), Guide (Glossary, Buffs & Ailments), Tools (Market, Filter, Changes). `navMenus` model + `openMenu`/`entryActive`/`menuActive`; removed the old flat `#sectionNav` template + `RouterLinkActive`/`NgTemplateOutlet` imports. The old "Guide" link is relabeled **"Glossary"**.
- **Buff status-icon art** (added same session): `BuffDefinitions.BuffVisual → BuffVisuals.BuffDDSFile` (icons under `Art/2DArt/{BuffIcons,SkillIcons}/*.dds`). Added `BuffVisual` + the `BuffVisuals` table (Id, BuffDDSFile) to config; resolver emits `art` = `normalizeArtPath(BuffDDSFile,{lowercase})`. **~91% coverage (773/846 shipped buffs); ALL icon-bearing buffs' webp were ALREADY vendored in exiledata-assets (630 bufficons + 900 skillicons) — ZERO extraction needed.** `/buffs` renders each term with `ArtThumb` (◆ fallback for the ~9% without). Schema + `keyword.models.ts` gained optional `art`.
- Icons render at **native 64px** (h-16 w-16). **`BuffVisual` gotcha:** it's a NULL-DEFAULT — ~40% of BuffDefinitions rows store `0`, which collides with `BuffVisuals` row 0 = the `invisible` (empty-icon) visual, so `0` does NOT mean icon-less. Fix: when a buff's BuffVisual icon is empty, fall back to the **same-named ActiveSkill's `Icon_DDSFile`** (DisplayedName match; e.g. "Into the Breach" → `into_the_breach` → `monkbreachwalk`). Recovered +31 icons → **804/842 buffs have art (95.5%)**; all 804 paths verified against vendored webp (0 broken). Remaining ~38 art-less are genuine engine/aura states (Players Increased, Grace Period, Cutscene in Progress). Buff filter drops HIGH-CONFIDENCE dev junk only: `isPlaceholderName` + any leading-`[` name + `[DNT|UNUSED` marker in NAME or DESCRIPTION (a real `[TargetId|Label]` link never starts DNT/UNUSED) + rename/describe/drop-test + raw CamelCase-Id names. Applied to keyword source too.
- **PoE1-pollution policy (user directive; SUPERSEDED 2026-12-24, there IS a signal, see the last section):** `BuffDefinitions` is a shared PoE1/PoE2 table riddled with PoE1 leftovers (e.g. all "* Flask" utility-flask buffs — Stibnite/Granite/etc. — which PoE2 doesn't have; PoE1 uniques/skills scattered across Buffs/Stances/League). There is **NO high-confidence programmatic PoE1-vs-PoE2 signal** (art + structure identical to live content; category doesn't separate them). Per user: **only filter what we can determine is not-in-PoE2 with HIGH confidence (i.e. dev markers) — otherwise leave it.** Do NOT build speculative PoE1 filters; a curated denylist (user as domain expert) or a live-content reference-gate are the only reliable routes, deferred. Final counts: **762 keyword + 842 buff.**
- **SHIPPED 2026-07-21** — exiledata-ui `97407af` (pushed to main → CF Workers Builds deploy) + exiledata-extraction `4230ddd`. Build exit 0, /buffs prerenders with real content + native buff icons, 0 DNT/placeholder junk. (Was not eyeballed in a browser before ship, per user "ship it".)
- **Since then:** the nav moved out of `browse-shell` into `NAV_MENUS` (`ui/site-nav.ts`), with groups
  Items / Skills / Character / Content / Reference / Tools (Glossary and Buffs & Ailments sit in
  Reference), and `KeywordPopup` (`app-keyword-popup`) was deleted as dead code (ui `5fc5cd5`, 2026-08-05).
- **v2 SHIPPED as `/classes`** (ui `086ad94`, 2026-07-22; [classes-guide-section](classes-guide-section.md)). As planned: Classes + Ascendancies pages under the Guide menu. Classes needs +cols on `Characters` (BaseMaxLife/Mana/Min-MaxDamage) + a `resolve-classes.ts`; Ascendancies is backed by `ascendancy-skills.json` today.

**2026-07-30 — ⚠️ `keyword-tips.json` WAS SILENTLY INCOMPLETE; fixed at the write funnel.** The user
reported "some of the terms look like they should be info tips but they don't work" — correct, and not
only on the new page. `keyword-tips.json` is the SLIM map `GuideService.loadLazy()` fetches to power hover
previews **everywhere outside /guide**, and copy-catalog built its id set from **base items + affixes +
unique mods ONLY** (and emitted it before the mechanic slices even existed). So every MECHANIC page's terms
were dead on hover: on Atziri's Temple **16 of 36** (Energised Crystal, Power, Room Upgrades,
Destabilisation, Restricted Room, all 7 medallions, Lineage Supports, Caster Weapon), with the same holes
on Sekhemas / Chaos / Expedition. The 20 that DID work (Corrupted, Equipment, Quality, SoulCore, Rune…)
worked only because item text happens to link to them.

**Fix: `writeJson` now harvests every `[Id|Label]` link from whatever ANY slice writes, and
keyword-tips.json is emitted LAST** — a hand-listed source set is exactly the thing that rots as pages are
added, so the funnel makes the gap unreintroducible. 453 → **480 terms** (of 533 linked ids). Two details:
- ⚠️ `link` is **overloaded**: on a keyword segment it's a glossary id, but nav entries use
  `{label, link: '/modifiers/bow'}` for a ROUTE. Discriminate on the leading slash or ~80 routes pollute
  the "no glossary term" warning. `keywords.json` / `keyword-tips.json` themselves are skipped from
  collection (keywords.json holds all 1604 terms' cross-links → would defeat the slim file's purpose).
- 53 dotted-but-tipless links remain, all PRE-EXISTING and outside the mechanic pages
  (`OrbOfTransmutation`, `UniqueMageblood`, `Logbook`, `EdictDeclaration`, + `DNT`/`DNT-UNUSED`
  artifacts) — KeywordPopups genuinely has no term for them. Now reported by the build. Open thread.
- Also render glossary cards with `id="term-<id>"`: `KeywordLine.goTo()` scrolls to that anchor, so
  clicking a link on a page that lists the term now works instead of no-oping.

**2026-07-30 — a placeholder DESCRIPTION can become a fake tooltip link.** Sekhemas' "Wooden Effigy"
(`BoonMonsterReducedSanctumDamage`) has no text beyond a literal `[UNUSED]`, which `parseSegments` turned
into a keyword LINK — the shipped page rendered a boon whose entire effect was a dotted "UNUSED" that no
tooltip could explain. `isPlaceholderName` checks NAMES only; a real row can have a good name and junk
text. Now dropped in resolve-sanctum (91 → 90 effects). ⚠️ **Do NOT reuse `isPlaceholderName` for
description text** — it also rejects anything containing `{`, which silently killed five live `{0}`-template
effects (Death Toll, Earned Honour, Spiked Exit, Adrenaline Vial, Fountain of Youth) on the first attempt.
Match only "text that is nothing but a `[UNUSED]`/`[DNT]` marker".

See [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [local-dev-and-deploy](local-dev-and-deploy.md), [nav-restructure](nav-restructure.md), [flask-charm-data-model](flask-charm-data-model.md), [atziris-temple-feature](atziris-temple-feature.md), [sanctum-sekhemas-data](sanctum-sekhemas-data.md).

## 2026-12-24: BuffDefinitions noise

`resolve-keywords.ts` drops buffs whose id ends in `test` or contains `cheat`, and those whose text is only a raw
stat id. Names can carry link markup too: `stripLinks` runs on the name, but the placeholder test reads the raw name.
The game files most skill and item buffs under category 18, which /buffs calls Immunities: only 8 of its ~120 are.

## 2026-12-24: PoE1 leftovers are off /buffs (938 -> 593 entries)

The owner asked for the clean-up. ext `poe1-buffs.ts` holds the named list and the reasoning; `resolve-keywords.ts` applies it.

- **The signal the 2026-07 note said did not exist: row order.** `BuffDefinitions` is in the order GGG added rows. PoE1's come
  first, up to `ancestral_trial_destroy_totem` (3.22); PoE2's own follow. A row after that one is never a leftover. A row before it
  MAY be: PoE2 reuses many (Ignited, charges, Grace Period), so each name was checked against all resolved data and the notes.
- **Second signal: missing effect files.** `BuffVisuals.EPKFiles*` names files; for 45 entries the client has none of them. 42 were
  leftovers, but Berserk and Cold Thorns are live, so it supports a removal and never decides one.
- **`Invisible` plus no icon = the game never shows the buff.** Those are dropped by rule. `Invisible` alone proves nothing.
- **Same-name buffs showed the wrong text.** The page kept the shortest id, which is PoE1's row: Freezing Shrine said "Ice Novas happen
  around you", Arctic Armour "Consumes Mana". Shrines now use PoE2's rows only (exactly the set in GGG's `Shrines` table), and a
  buff the game shows beats a hidden one of the same name (the three Covenants).
- **Traps while checking:** a PoE1-sounding name can be live (Viper Strike is a gem, the Goddess of Justice is an Act 4 place,
  `LeagueHellscape` monsters are in PoE2). `affixes.json`, `base-items.json` and the gem tutorial texts in `skills.json` hold PoE1
  leftovers themselves, so a mention there is no proof of life.
- **Left on purpose:** about 140 copied rows nothing in our data mentions but that could be a PoE2 monster or ground effect (Tarred
  Ground, Proximity Shield, Covered in Spiders). Add a name to the list only when its PoE1 source is known.
- `poe1-buffs.test.ts` fails when a listed name turns up as a gem or unique, i.e. when GGG brings it back.
- `/buffs/links` is gone (all five were PoE1's) and 301s to `/buffs`. copy-catalog warns if a buff category has no section.

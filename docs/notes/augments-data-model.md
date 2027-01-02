---
description: "Augments page (/augments) data model — runes/soul cores/idols, per-slot effects from SoulCoreStats.StatCategory"
type: project
updated: 2026-12-11
---

# Augments data model

PoE2 **augments** = runes, soul cores, idols (also Abyssal Eye, Congealed Mist). All share
extraction class `SoulCore` (display class "Augment", domain `graft`); `SoulCores.Type` →
`SoulCoreTypes` cleanly types each (Rune / SoulCore / Idol / AbyssalEye / CongealedMist).

**Key fact (was a latent bug):** an augment's socketed effect *depends on the item it's socketed
into*. `SoulCoreStats` has one row per `StatCategory` (item-type context), each with its own
`Stats`/`StatsValues` **and** a `BondedStats`/`BondedStatsValues` (the soul-bound / corruption-locked
variant). The old resolver flattened all rows into one `soulCore.lines` list (misleading — mixed
weapon damage with armour resistance). Now `resolve.ts` emits `augment: { type, effects: [{ category,
slot, targetClasses, lines, bonded }] }`, one effect group per context. `SoulCoreStatCategories`
(added to extraction `config.json`) gives the category `Id` + `Display` + `TargetItemClasses`.

UI: single page at **`/augments`** (own top-level section), filters = equipment slot + type toggles +
description text — "what can I socket into this slot." `copy-catalog.mjs` `AUG_CATEGORY_SLOTS` maps the
30 stable category Ids → equipment view slugs (the table's `TargetItemClasses` is unreliable for
multi-class groups like "Martial Or Caster Weapon", so the slug map is authoritative). Slice is
`public/data/augments.json` (loaded via `CatalogService.loadAugments`). `BaseItem.soulCore` was
replaced by `BaseItem.augment` (see [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md)); item-card / item-detail render it.

**Equip limits** come from `SoulCores.Limit` → `SoulCoreLimits` (`Limit` = max count, `Text` =
"{0} [Link|Category]"). Four categories, all max 1: generic per-item (empty text), **Ancient Augment**
(Emergent runes / Thesis cores / Carved idols / Gaze eyes — 1 across the category), and **Aldur's
Legacy** (the 63 `Legacy of …` runes — PoE1 unique throwbacks, 1 total). resolve emits
`augment.limit = { max, label }` (label null for generic). The page fans the Rune type into sections
by limit: Runes (standard, unlimited, clustered) / Unique Runes / Ancient Runes / Aldur's Legacy, and
shows a "Limited to N [category]" note (uniform group → section header; mixed e.g. Soul Cores/Idols →
per-card badge). NB the *item* literally named "Aldur's Legacy" is unlimited — distinct from the
limit *category* of the same name.

Reinforces [dont-declare-data-absent](dont-declare-data-absent.md): the per-slot data existed all along in `StatCategory`.

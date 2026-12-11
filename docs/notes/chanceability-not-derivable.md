---
description: "PoE2 per-unique chanceability (boss-only drops) is NOT in the extracted data; only class-level chanceability is"
type: project
updated: 2026-11-14
---

# Chanceability not derivable

For the /filter chancing-value feature ([filter-generator-feature](filter-generator-feature.md)): whether a *specific unique*
is obtainable by Orb of Chance vs boss/league-only (e.g. Temporalis on Silk Robe, The Gnashing Sash
on Wide Belt are boss-only) is **not an extractable flag**. Checked the dat table catalog
(exiledata-extraction/data/table-catalog.json): no per-unique Restrict/Chance/DropEnabled column.

What IS in the data:
- **Base/class chanceability**: `canUpgradeRarity` on each base-item, and the `Chanceableitemclasses`
  table (34 chanceable ItemClasses). ⚠️ Corrected 2026-11-14: the table DOES list Charms, Life/Mana Flasks
  and Tablets (an earlier line here said it excluded them); it excludes Jewels and Relics. It also names
  unreleased classes (Claws, Axes, Flails, Traps). Shipped on the Orb of Chance page via item-rules.json.
- **Live unique prices** (poe2scout snapshot) and **unique→drop base** (`catalog.uniques.byName`).

**Why it matters:** the unique-price × drop-base join (auth-free, 448 priced uniques, 0 unmatched on
the live snapshot) OVER-recommends — it can't tell "chance this base → this unique" from "this unique
is boss-only." This is the same limitation the `CHANCE_BASES` comment in filter-compiler.ts already
records ("chanceability isn't uniform — some high-tier uniques are boss-drop-only").

**How to apply:** chancing value = a small curated chanceability overlay (membership only; seed from
NeverSink's `$type->chancing` rule + poedb drop-restricted flags) gated ON TOP of auto-derived live
price tiering. Don't attempt to derive chanceability by reconstructing drop pools — large, uncertain,
not worth it. Charms specifically are NOT chanceable → their value is crafting-substrate, the
auth-gated bucket, not chancing. Corrected during the 2026-07-09 filter session.

**UPDATE 2026-07-16 — the curated overlay now EXISTS (drop-restriction half done).** PoB's `Source:`
lines give the boss/area drop-restriction data the dat lacks: 49 uniques (42 boss/area-gated + 7
retired). SHIPPED as `exiledata-extraction/data/unique-sources.json` (from `pob-uniques.ts sources`,
synced to UI), rendered as a `dropSource {boss,area,obtainable,text}` line on unique tooltips
(copy-catalog attaches it; `BaseItem.dropSource`; live on exiledata.com). **DECISION 2026-07-16 — do NOT wire dropSource into chancing gating.** Investigated using it to gate
filter-compiler's `CHANCE_BASES`; declined. Two reasons: (1) PoB/dropSource coverage is INCOMPLETE — it
knows some boss uniques (Temporalis→Zarokh) but MISSES others the domain expert flags as boss-locked
(The Gnashing Sash has no dropSource entry), so dropSource-silence proves nothing and can't be the
chanceability authority (same "PoB absence ≠ signal" lesson as the untraded-uniques review). (2)
`CHANCE_BASES` is a tiny hand-curated ALLOWLIST (7 entries, expert-vetted); a partial NEGATIVE signal is
near-redundant against an opt-in allowlist, and none of the 7 current targets are even dropSource-flagged
(runtime no-op). So chancing stays 100% hand-curated in [filter-generator-feature](filter-generator-feature.md); dropSource remains
a display-only feature (unique tooltips). See [pathofbuilding-poe2-reference](pathofbuilding-poe2-reference.md), [pipeline-upgrades-status](pipeline-upgrades-status.md).

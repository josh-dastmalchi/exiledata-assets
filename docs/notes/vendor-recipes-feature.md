---
description: "/vendor-recipes — 3:1 combines only (ThreeToOneRecipes); the currency tier-ups (SoulCores.TierHigher / Essences.UpgradeResult, the Masterwork Rune path to Perfect) are extracted but kept OFF the page; SHIPPED 2026-07-27 (ui c4f7c47), nav now under Reference; also killed the augments page's name-based rune family inference"
type: project
updated: 2026-12-11
---

# Vendor recipes feature

**`ThreeToOneRecipes`** (PoE2-only, 176 rows) → `config.json` (`InputBaseItem`, `OutputBaseItem`) →
`resolve.ts` bakes **`upgradesTo` / `upgradesFrom`** = `{id, name, count: 3}` onto both ends of each
recipe in `base-items.json` (93 each way, 0 dangling). Schema documented in `base-items.schema.json`.

**Read the table carefully — it is not 176 recipes.** 83 rows carry a NULL `OutputBaseItem`: those are
tops-of-chain the upgrade UI lists but cannot combine (Greater/Perfect essences, soul cores,
catalysts, wombgifts). Only the 93 rows WITH an output are recipes. It is also **disjoint from
`TieredCurrency`** (zero overlapping lower→higher steps) — that one owns the orb tier chains, this one
owns runes / essences / waystones / distilled emotions.

**37 chains / 93 recipes:** runes 16 (Lesser→normal→Greater), essences 19, waystones 1 (T1…T15),
distilled emotions 1 — a **ten-step ladder crossing different names** (Diluted Liquid Ire → Guilt →
Greed → Paranoia → Envy → Disgust → Despair → Concentrated Fear → Suffering → Isolation), which no
naming heuristic could ever have derived.

**Page (BUILT UNPUSHED 2026-07-27; shipped as ui `c4f7c47`):** `/vendor-recipes`, nav **Tools** group (browse-shell.ts
`navMenus`; now the **Reference** group of `NAV_MENUS` in `ui/site-nav.ts`), files `src/app/features/vendor-recipes/{models,service,page.ts,page.html}` per
[dataset-backed-page-recipe](dataset-backed-page-recipe.md) (touchpoints 3–5 only — the data rides base-items, no new resolver).
**Shape (settled after three rejected iterations): a plain TWO-COLUMN table per family — "Put in" /
"Get", one row per recipe, 93 rows, `3× Lesser Desert Rune | Desert Rune`.** Rejected in order: chain
ladders with art chips; one line per step with inline method notes; then the same table with Masterwork
rows. **KEEP THE PAGE TO 3:1 COMBINES ONLY** — the user's "Perfect runes need a Masterwork Rune" remark
explained why Perfect tiers are ABSENT, it was not a request to put a currency-upgrade mechanic in a
recipe table ("it has nothing to do with it"). Currency upgrades belong on item pages. copy-catalog
emits `public/data/vendor-recipes.json` (`{provenance, groups[{recipes[{in,out}]}]}`) AFTER the item
views so every item carries a detail route (`routeByBaseId` + `augmentSlugById`); rows are in ladder
order (chain root first), not alphabetical.
Grouping is by **dat signal, never name**: rune = `augment.type`, waystone = item class, essence vs
distilled = `stashTab` (Essence / Delirium). Verified: prerenders 37 panels / 93 separators with
TransferState inlined; in sitemap.

**THE SECOND UPGRADE PATH — extracted, but NOT on the recipes page.** Perfect
runes are not combinable — you upgrade with a **Masterwork Rune** (`Metadata/Items/SoulCores/RuneUpgrade`,
dat text: "Place into an Augment Socket containing any tiered Rune to upgrade that Rune"). The edge is
in the dat: **`SoulCores.TierHigher`** (47 rune edges — runes live in the SoulCores table) and
**`Essences.UpgradeResult`** (57). Both now extracted → `base-items.json` **`tierUpTo`/`tierUpFrom`**
(104 each). Neither edge set contains the other: 70 steps are both, **34 are upgrade-only (every
Greater → Perfect)**, 23 are combine-only (waystones + distilled emotions). The data is worth having —
it is what completes the rune family chains below, and item pages can use it — but it is a *currency*
mechanic, so it stays OFF /vendor-recipes. No currency is named for the essence step at all.

**Rune family reconciliation (same session).** copy-catalog's `runeMeta()` used to derive a rune's
FAMILY by stripping `^(Lesser|Greater|Perfect)\s+` off the name. It now walks the **union of both dat
edges** (`upgradesTo ?? tierUpTo`), which covers all 63 tiered runes including Perfect — 16 families,
zero name-based rejoins. The name-strip survives only as a guard that `reconcileRunes()` counts and
logs. Output verified identical (same 16 clusters, 4 members each bar Tempered's 3). The tier itself
was always dat data (`rune_lesser|normal|greater|perfect` tags).

See [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [nav-restructure](nav-restructure.md), [granted-skills-followup](granted-skills-followup.md) (the other dat table
wired the same day).

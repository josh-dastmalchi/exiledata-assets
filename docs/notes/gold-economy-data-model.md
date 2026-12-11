---
description: "PoE2 gold: 9 dat tables wired 2026-07-28 — respec/gem-level/gem-quality/inherent-skill curves are EXACT, but the trade gold-FEE formula is not in the dat (only its per-base/per-mod/per-unique inputs)"
type: project
updated: 2026-12-11
---

# Gold economy data model

**Wired 2026-07-28** (extraction unpushed at time of writing; since pushed as ext `4f1808d`). Gold buys four things and the client's own
`ClientStrings2` names all four — "Gold spent respeccing", "Gold spent gambling", "Gold spent trading",
plus a `GamepadCXGoldFeeTitle` "Gold Fee" label. **Three are exact curves; the fourth is inputs only.**

| what                        | table(s)                                                                                                | status                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| passive respec, per char lvl | `GoldRespecPrices` (100)                                                                                | exact, 15→10,129                      |
| skill-gem level / quality   | `SkillGemGoldPricePerLevel` (23) / `…PerQuality` (41)                                                    | exact, →63,190 / →240,240             |
| item-inherent skill levels  | `GoldInherentSkillPricesPerLevel` (600)                                                                 | exact, 30 skills × 20 lvls, 2 curves  |
| **trade gold fee**          | `GoldBaseTypePrices` (2,296) + `GoldModPrices` (3,274) + `UniqueGoldPrices` (582) + `CurrencyExchange.GoldPurchaseFee` (669) | **INPUTS ONLY — no formula** |

**Never present a computed gold fee as game-accurate.** GGG ships a value per base, per mod (a flat
`Value` *and* a `BasePricePercent`), per unique name and per gem level/quality — never the arithmetic.
183 mod rows carry a percent with `Value = 0`. Same discipline as [chanceability-not-derivable](chanceability-not-derivable.md).

**Findings the data's SHAPE gave us (none of it stated anywhere):**

- **Gems are level/quality-priced, not base-priced.** Exactly **1 of 1,069** gem bases has a
  `GoldBaseTypePrices` row (Ferocious Roar, 228) vs 2,170 of 4,490 bases overall. That near-total absence
  is the tell these are **trade values, not vendor stock prices**; the outlier is a GGG slip, not a rule.
  (Uncut gem/spirit/support bases ARE priced — they're stackable currency, not gems.)
- **Price 0 = "not tradeable", NOT "free".** 120 of 582 `UniqueGoldPrices` rows are 0 and only **1** has a
  `UniqueStashLayout` row, versus **440 of the 462** priced ones — they're dev/quest/PoE1-legacy
  (`INCOMPLETE`, `DrTestapus' Charm`, `Contract: …`, Shavronne's Wrappings). Dropped, not emitted as 0.
- **`GoldModPrices.CraftableType` is a redundant ref with one useful bit.** It resolves to the mod's own
  `ModType` on **all 1,626 rows that have it, 0 disagreements** → the only new information is *whether the
  Advanced Crafting Bench can apply the mod*. Kept as a boolean; `CraftableModTypes` deliberately NOT
  extracted (would be dead weight — the doc generator's consumer scan can't see that, it false-positives
  on a table merely NAMED in a comment).
- **`GoldInherentSkillPricesPerLevel` = weapon-granted skills.** 29 of its 30 skills appear in
  `ItemInherentSkills` (only Living Bomb doesn't). These have no gem to level, so the game charges gold.
- **Gem quality is a banded lookup, not a curve** — ~300/pt to Q9, widening bands to Q20, a 13,104 jump at
  Q21, then a quadratic ramp whose step grows by exactly 546/pt. Don't fit a formula to it.

**4 gold tables are PoE1-only despite `validFor: 3` ("shared"):** `GoldActScaling`, `GoldConstants`,
`GoldPriceFromItemLevel`, `GoldPriceMultiFromTag`. A direct bundle-path-index walk finds no `.datc64` for
any. The last two are exactly what would have completed the fee formula — they don't exist in PoE2.
Verified **twice** (catalog `fileFound` + bundle walk) before concluding absence, per
[dont-declare-data-absent](dont-declare-data-absent.md).

**Where it lives:** `resolve-gold.ts` → `data/gold.json` (22 KB — only the curves + Advanced Crafting
Bench tag labels, i.e. what belongs to no entity). Per-entity values ride on their owners:
`base-items.json` `goldPrice` + `exchange{category,subCategory,goldFee,enabledInChallengeLeague}`,
`affixes.json` `gold{value,basePricePercent,benchCraftable,craftingTags}`, `unique-items.json`
`goldPrice`. `npm run resolve:gold`, also in the `resolve` chain. Slices pass the fields through
automatically (item/mod slices use a **denylist**) — but the **augments slice is an allowlist** and the
**uniques-in-item-slice path doesn't thread `goldPrice`**, so those two need explicit work if surfaced.

**UI direction (decided 2026-07-28): NO `/gold` page.** When gold is surfaced it goes on **each item's
detail page** as another data row, alongside the item's other stats — not as a standalone economy/
reference section. Deferred for now: nothing UI-side is built or wired yet. Don't re-propose a `/gold`
hub. The two loose ends to pick up whenever it IS surfaced: thread `goldPrice` into the uniques-in-item-
slice path, and add `goldPrice` to the augments slice's allowlist.
Update 2026-12-11: still no gold row on item detail pages. The only place the UI shows gold is the
wombgift price on the `/breach` overview (`breach-overview-page.html`, "Planted with X · N gold").

See [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [game-data-first](game-data-first.md), DATA-CATALOG.md "Gold: the inputs are shipped, the
formula is not".

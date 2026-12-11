---
description: "LiquidEmotionOutcomes — ⚠️ the Emerald/Sapphire column swap is NO LONGER TRUE (upstream fixed it at 0.5.5b) and the mapping is now DERIVED per run, never hard-coded; RadiusJewel=1 = Ancient/Time-Lost"
type: reference
updated: 2026-09-11
---

# Liquid emotion schema quirks

Two non-obvious facts about `LiquidEmotionOutcomes` (PoE2 distilled/liquid emotions → jewel mods), both handled in `exiledata-extraction/dat-export/resolve.ts` around `EMOTION_SLOTS` + the loop over the table:

1. ⚠️ **The Emerald/Sapphire column names are NOT stable across dat-schema versions — do not assert either convention.** The community schema *used* to swap them (the field named `Sapphire*` held Emerald-jewel JewelDex content: Evasion/Attack Speed/Lightning), and resolve.ts carried a fixed `Sapphire* → Emerald` correction. **Upstream FIXED the names at 0.5.5b (2026-09-11), which silently INVERTED that correction** — Time-Lost jewel grants would have shipped with Emerald showing the Int mods and Sapphire the Dex ones. Nothing caught it: only the NAMES moved, so every row-width and offset check stayed green, and `schema:verify` only runs on tables that have an override.

   **The fix is that the mapping is now DERIVED on every run**, from the oracle the original correction was reasoned from: a synergy mod sits on the colour it does NOT name, so `CraftedJewelBlindOnHitWhileRubySapphireSocketed` belongs to the **Emerald** jewel and whichever field holds it is the Emerald field. The derived map must be a permutation or the run hard-errors, and resolve logs which way it resolved (`liquid emotions: colour columns derived from synergy mods — …`). **This is also why it had to be derived rather than re-pinned:** re-resolving an archived snapshot reads raw tables extracted under whichever convention was current then, so ANY constant is wrong for one side of a patch diff. Jewel base→attr is the stable part: `JewelStr`="Ruby", `JewelDex`="Emerald", `JewelInt`="Sapphire", `JewelDiamond`="Diamond".

2. **`RadiusJewel=1` rows are the "Ancient" liquid emotions for the Time-Lost (radius) jewels;** `RadiusJewel=0` rows are the regular jewels. Route Ancient outcomes to `Time-Lost <colour>` so they don't leak onto the regular jewel /mods pages (and so Time-Lost pages actually get emotions).

⭐ **The generalisable lesson** (see [session-lessons](session-lessons.md), [dat-schema-drift](dat-schema-drift.md)): a hard-coded constant that COMPENSATES for an upstream bug is a time bomb — when upstream fixes the bug the constant inverts the data, silently, and no width/offset/row-count gate can see it because only a name moved. `schema-overrides.json` has `expectRowWidth` for exactly this and it fired loudly on the same patch; compensations living in resolver code have no such guard. Derive from an in-data oracle instead of pinning, or the next upstream fix ships inverted data.

Fixed 2026-07 after the user reported emerald/sapphire emotions looked reversed and Ancient emotions showing on regular jewels; re-derived 2026-09-11 at 0.5.5b. Related: [augments-data-model](augments-data-model.md), [flask-charm-data-model](flask-charm-data-model.md), [dat-schema-drift](dat-schema-drift.md).

---
description: "Where PoE2 flask/charm charges, effects, recovery, and charm duration live in the dat"
type: reference
updated: 2026-07-21
---

# Flask/charm data model

PoE2 flask/charm base data (extraction). **Updated 2026-07-21 (0.5.4c): recovery + charm duration ARE now extractable and shipped — reversing the 0.5.3 "not extractable" note below.**

Current (0.5.4c) — all emitted on `flask: { type, life?, mana?, recovery?, duration?, maxCharges?, chargesPerUse?, effects?, effectSegments? }` by resolve.ts and rendered in item-tooltip.html:

- **Life/mana recovery amount + window**: `Flasks.{LifePerUse, ManaPerUse, RecoveryTime}` — NOW POPULATED (Lesser Life Flask = 50 life over `RecoveryTime` 30 → 3.0s). `RecoveryTime` is deciseconds (/10). Only life/mana flasks fill these.
- **Charges** ("Consumes 20 of 40"): `ComponentCharges`, keyed by base metadata Id (`BaseItemTypesKey`) → `MaxCharges`, `PerCharge`. (`MaxCharges2`/`PerCharge2` extracted but unused.)
- **Charm granted effect** ("+25% to Fire Resistance"): `Flasks.UtilityBuff[]` → `UtilityFlaskBuffs.{BuffDefinition, StatValues}` → `BuffDefinitions.Stats[]`, rendered via `renderStatList`. Life/mana flasks have `UtilityBuff: []` → no effect line.
- **Charm duration** ("Lasts N Seconds"): utility flasks have no life/mana window, so their `Flasks.RecoveryTime` IS the buff duration (uniformly 3–4s; Golden Charm 1s) — emitted as `flask.duration = RecoveryTime/10` in the `else` branch at resolve.ts (~line 1082). NOTE: meaning inferred from data shape, **not yet cross-checked in the live game** — verify a charm's shown duration in-game; revisit the mapping if it mismatches. `RecoveryTime2` just duplicates `RecoveryTime` (unused).
- Charm **trigger** ("Used when you take Fire damage from a Hit") is the base's single implicit mod (`implicitLines`).

Still unused/dropped columns on the flask chain: `Flasks.RecoveryTime2`, `UtilityFlaskBuffs.StatValues2`, `BuffDefinitions.{IsRecovery, Maximum_Stat, Current_Stat}` (buff-cap fields; null for the sampled buffs).

Historical (0.5.3, superseded): `LifePerUse`/`ManaPerUse`/`RecoveryTime` were absent/zero — the exporter drops all-zero columns — so recovery was NOT extractable then and flasks shipped charges-only. GGG populated those columns by 0.5.4c. Lesson: a "column empty → not extractable" verdict is patch-specific; re-check after patches. See [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [dont-declare-data-absent](dont-declare-data-absent.md).

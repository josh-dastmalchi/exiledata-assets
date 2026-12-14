---
description: "Where PoE2 flask/charm charges, effects, recovery, charm duration and Wildwood Empowerment (Pragmatism) bonuses live in the dat"
type: reference
updated: 2026-12-14
---

# Flask/charm data model

PoE2 flask/charm base data (extraction). **Updated 2026-07-21 (0.5.4c): recovery + charm duration ARE now extractable and shipped — reversing the 0.5.3 "not extractable" note below.**

Current (0.5.4c) — all emitted on `flask: { type, life?, mana?, recovery?, duration?, maxCharges?, chargesPerUse?, effects?, effectSegments? }` by resolve.ts and rendered in item-tooltip.html:

- **Life/mana recovery amount + window**: `Flasks.{LifePerUse, ManaPerUse, RecoveryTime}` — NOW POPULATED (Lesser Life Flask = 50 life over `RecoveryTime` 30 → 3.0s). `RecoveryTime` is deciseconds (/10). Only life/mana flasks fill these.
- **Charges** ("Consumes 20 of 40"): `ComponentCharges`, keyed by base metadata Id (`BaseItemTypesKey`) → `MaxCharges`, `PerCharge`. (`MaxCharges2`/`PerCharge2` extracted but unused.)
- **Charm granted effect** ("+25% to Fire Resistance"): `Flasks.UtilityBuff[]` → `UtilityFlaskBuffs.{BuffDefinition, StatValues}` → `BuffDefinitions.Stats[]`, rendered via `renderStatList`. Life/mana flasks have `UtilityBuff: []` → no effect line.
  - ⚠️ The 8 **immunity charms** (Thawing, Staunching, Antidote, Dousing, Grounding, Stone, Silver, Cleansing) grant a buff with NO stats; their effect exists only as `BuffDefinitions.Description` ("All Ignite has been removed from you, and Ignite cannot be inflicted on you."). Until 2026-12-11 they rendered no effect line at all; resolve.ts now falls back to the Description when the stats render nothing. The `Grants Immunity to X for 4 seconds if used while…` / `Immunity to X during Effect` stat-description lines are PoE1 flask leftovers, not the PoE2 charm text; PoB hand-writes its own ("Immune to Ignite", Cleansing blank).
- **Charm duration** ("Lasts N Seconds"): utility flasks have no life/mana window, so their `Flasks.RecoveryTime` IS the buff duration (uniformly 3–4s; Golden Charm 1s) — emitted as `flask.duration = RecoveryTime/10` in the `else` branch at resolve.ts (~line 1082). NOTE: meaning inferred from data shape, **not yet cross-checked in the live game** — verify a charm's shown duration in-game; revisit the mapping if it mismatches. `RecoveryTime2` just duplicates `RecoveryTime` (unused).
- Charm **trigger** ("Used when you take Fire damage from a Hit") is the base's single implicit mod (`implicitLines`).

- **Unique** flasks/charms (since 2026-12-14) carry the base's `flask` (minus the charm's granted effect) plus a `flaskMods` overlay of local mods folded in; see [uniques-feature](uniques-feature.md).

## Wildwood Empowerment (Pragmatism's charm bonuses), extracted 2026-12-14

Pragmatism's "Grants Wildwood Empowerment Bonuses based on your Charms" is fully in the dat; it was just
never extracted. **`CharmEmpowerments`** (25 rows: the 13 base charms + 12 unique charms) → `#1` (unnamed
upstream) = the charm base in BaseItemTypes, `Word` = the unique charm's name (null on base rows),
`BuffTemplate` → **`BuffTemplates`** `{BuffDefinition, Buff_StatValues}` → `BuffDefinitions.Stats`. Each charm
has its own hidden buff `wildwood_empowerment_<charm>` (Ruby: +20% Fire Resistance and 5% less Fire Damage
taken; Valako's Roar: a Frenzy Charge every 10 seconds). Every stat has a game description, so all 25 render.
- Resolver: `resolve-charm-empowerments.ts` → `data/charm-empowerments.json` (in the `resolve` chain, re-proves
  `#1` is a charm base every run). **Deliberately NOT in resolve.ts**: catalog-reresolve re-runs resolve.ts on
  every archived snapshot and none of them carry the two tables (the config-growth trap in
  [patch-diff-feature](patch-diff-feature.md)). `patches/1.0.0.7/` was not re-snapshotted, so it lacks them too.
- UI: copy-catalog finds the granting items by their mod line, puts every charm's bonus on Pragmatism
  (`wildwood.charms`) and each charm's own bonus + a link back on the charm pages (`wildwood.lines`,
  `grantedBy`). Detail-page section "Wildwood Empowerment" in item-detail.html; stripped from the /uniques grid.
  Cross-view links are predicted before the slice loop and checked after it (same pattern as unique forges).

Still unused/dropped columns on the flask chain: `Flasks.RecoveryTime2`, `UtilityFlaskBuffs.StatValues2`, `BuffDefinitions.{IsRecovery, Maximum_Stat, Current_Stat}` (buff-cap fields; null for the sampled buffs).

Historical (0.5.3, superseded): `LifePerUse`/`ManaPerUse`/`RecoveryTime` were absent/zero — the exporter drops all-zero columns — so recovery was NOT extractable then and flasks shipped charges-only. GGG populated those columns by 0.5.4c. Lesson: a "column empty → not extractable" verdict is patch-specific; re-check after patches. See [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [dont-declare-data-absent](dont-declare-data-absent.md).

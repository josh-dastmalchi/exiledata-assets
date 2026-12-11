---
description: "RESOLVED. Support flat reservation ships (GEPL.Reservation, 30 supports). The 'missing' aura reservations were NOT missing — item-granted spirit skills have none. Only Catha's Brilliance's multiplier is genuinely absent (hidden mechanic), parked."
type: project
updated: 2026-09-05
---

# Spirit reservation gap

Investigated 2026-07-13 ("we're missing additional spirit reservation"), **closed 2026-07-20.** Kept for the
one lesson, not as a task.

- ✅ **Support FLAT reservation** = `GrantedEffectsPerLevel.Reservation` on the SUPPORT's granted effect.
  Shipped: 30 supports carry `gem.spiritReserved` (Strong Hearted 15, Vitality I/II 20/40, Precision,
  Clarity…), rendered as a "N Spirit" token on `/supports` and the skill hub.
- ⭐ **The blank auras were NOT a data gap** (user domain fact). Discipline, Purity of Fire/Ice/Lightning,
  Impurity and Malice are all **item-granted spirit skills, which have no reservation at all**. Verified:
  every one is `cuttable:false` / `gemLevel:0`, so an empty `spiritReserved` is CORRECT. Heralds resolve to
  30 because they ARE cuttable. **Do not hunt for these values — there aren't any.** I had spent the
  investigation treating them as missing.
- ⏸️ **Parked, genuinely absent:** the "costs significantly more Spirit" MULTIPLIER on supports like Catha's
  Brilliance. Its granted-effect StatSet is empty and `costMultiplier` is 100 — applied by a hidden mechanic,
  not a queryable column. Would need a secondary source. Low value.

(The old note here also claimed `_schema.min.json` was stale for `ManaReservation*` columns; schema handling
has moved on entirely — see [dat-schema-drift](dat-schema-drift.md) for how vendored-vs-network drift is managed now.)

Related: [skills-page-revamp](skills-page-revamp.md), [dont-declare-data-absent](dont-declare-data-absent.md).

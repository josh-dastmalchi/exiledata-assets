---
description: "PoE2 item/node wordings I misread in build theorycraft (user corrected each); read the exact trigger and check 1.0 rule changes before building on a mechanic"
type: feedback
updated: 2026-12-11
---

# PoE2 mechanic readings

In the 2026-12-10 build session ([build-theorycraft-1-0](build-theorycraft-1-0.md)) the user corrected these readings:
- "when used" on a CHARM (Arakaali's Gift, Antidote Charm) = when the charm triggers (on Poison), not a flask use.
- "Flask Effects are not removed when Unreserved Mana is Filled" (The Cup Runneth Over) = no early cut-off, normal duration; NOT permanent.
- Assumed I could stack copies of one banner: 1.0 limits banners to ONE per type (100 Glory, 10 s). The notes said so; I hadn't checked.
- Costed notables without their `unlockConstraint` prerequisites (understated cost).
- Doubted Hard to Kill / Hale Heart with Reverie; both work.
- (2026-12-11) Read Pathfinder's "Life Flask Effects do not Queue" as uses running concurrently. Only ONE instance per flask TYPE runs (one Life + one Mana together is fine): normally a new use queues, with that line it OVERWRITES the running one. No stacking.
- (2026-12-11) Rule: LOCAL item mods (e.g. a flask's "increased Life Recovered" prefix) modify the item's base, so they always MULTIPLY with global increases from the tree/gear, never add to them.
- (2026-12-11) Modelled "increased Flask Effect Duration" as spreading a Life Flask's recovery thinner. It does not change Life recovered per second.
- (2026-12-11) Trusted the 1.0 patch notes' Meginord's Girdle wording ("during Life Flasks"); the live item triggers on flask USE. Patch-note text can differ from the shipped item.

**Why:** each wrong reading pushed the build discussion in a wrong direction until the user caught it.
**How to apply:** quote the exact item text and name its trigger before reasoning from it; grep the current patch notes for any rule a combo depends on; when the user (the domain expert, see [session-lessons](session-lessons.md)) states a mechanic, take it as settled.

---
description: "Always prefer extracted game (dat/.ot) data; use community sources (PoB) only as a backup for truly-missing info"
type: feedback
updated: 2026-07-28
---

# Game data first

When resolving/enriching exiledata catalogs, **always prefer data extracted from the game itself** (the `.datc64` tables and `.ot` metadata). Only fall back to community sources (e.g. the Path of Building fork at `C:\dev\PathOfBuilding-PoE2`) for information that is **genuinely not present/derivable in the game data** — and when you do, isolate it and record attribution.

**Why:** game data is version-pinned and authoritative; community data drifts, may be curated/approximate, and mixing it silently corrupts provenance.

**How to apply:**
- Exhaust game sources first (dat tables incl. all foreign-key refs, `Mods`/stat sets/`GrantedEffectsPerLevel`, and `.ot` metadata files in the bundle) before declaring something missing — see [dont-declare-data-absent](dont-declare-data-absent.md).
- If you must use PoB, pull ONLY the missing field, key it to the game id (metadata path), and stamp a `*Source` provenance field (e.g. `monsters.json.reservationSource`). Guard for PoB being absent (null, don't fail).
- **CAUTION — the canonical example of this rule turned out to be WRONG (corrected 2026-07-28).** For a year the docs
  said spectre/companion **spirit reservation** "is not an extractable per-monster game field (runtime-composed)".
  It is **derived**: `spectre = floor(50*(exp/100)^0.75)`, `companion = 0.3*floor(10*sqrt(exp))` over
  `ExperienceMultiplier`, matching PoB on 618/619 — and the one miss is a stale PoB row, so the game-derived
  value is *fresher* than the community one. Membership likewise came from the dat (`.ot corpse_usable`,
  `MonsterCategory`). **PoB is now down to minion flat resists + `ignoresAS` for monsters.**
  The lesson: a long-standing "genuinely missing" verdict is a hypothesis, not a fact — especially if nobody
  ever asked whether the value is a FUNCTION of another field. See [monster-data-investigation](monster-data-investigation.md),
  [ot-object-templates](ot-object-templates.md).
- **PoB is now GONE from the monster pipeline entirely** (all 5 fields reclaimed the same day: critMulti,
  reservation, membership, minion resists, ignoresAS). `monsters.json.reservationSource` is permanently `null`.
  PoB remains only for non-monster work (`pob-uniques.ts`). When you retire a backup source, also fix the
  **stale comment** that justified it — the header block in `resolve-monsters.ts` asserted "exhaustively
  verified absent" long after that stopped being true, which is how the belief survived.
- PoB data files worth knowing: `src/Data/Spectres.lua` (`minions[metadataPath]` with `spectreReservation`/`companionReservation` + stats), `src/Data/Minions.lua` (player gem minions).

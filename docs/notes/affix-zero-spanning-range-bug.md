---
description: "FIXED+PUSHED 2026-08-26 (ext 6ee79b0): our affix line renderer drops the negative bound when a stat range spans zero (min<0<max) — 41 of 63 such affixes render '(-40—40)% reduced X' as '40% increased X'. Was LATENT (never served); the sibling bare-{} bug in the same file WAS live. Suspect a zero-spanning range whenever an affix text match fails."
type: project
updated: 2026-08-26
---

# Affix zero-spanning range bug

**`data/affixes.json` renders a zero-spanning stat range as a single positive fixed value**, losing both
the negative bound and the fact that it is a range at all.

Example — `UniqueMutatedVaalAttackDamageWhileSurrounded`:
- stat: `attack_damage_+%_while_surrounded: -40 .. 40`
- our `lines`: `"40% increased Attack Damage while Surrounded"`
- the game shows: `"(-40—40)% reduced Attack Damage while Surrounded"`

**Measured across `affixes.json`: 63 affixes have a stat with `min < 0 < max`; 41 of them render no
negative bound on any line.** 23 of the 232 `*UniqueMutatedVaal*` mods are affected. Many carry a
`BigRange` suffix in the id (`UniqueIncreasedCastSpeed2BigRange`, `UniqueItemFoundRarityIncrease6BigRange`,
the `UniqueLoreweave*BigRange` family), so **the id suffix is a useful tell when hunting these**.

Note the sign flip is semantic, not cosmetic: the game says **reduced** where we say **increased**,
because a range straddling zero can go either way. So the published line is not merely imprecise, it
states the wrong direction.

⚠️ **Practical consequence: any exact-text match against these lines fails.** This is how the bug
surfaced — matching a game-data dump's mod lines against `affixes.json` came back with ~31 misses that
were ALL zero-spanning ranges, and I first mis-diagnosed them as text-wrapping artifacts in the dump.
When an affix text match fails, check for a zero-spanning range before blaming the other source.

## FIXED + PUSHED 2026-08-26 (ext 6ee79b0, ui c3db186)

`dat-export/stat-render.ts` `renderModStrings`. The old code treated a sign-crossing template flip as a
malformed range and collapsed to the max through the POSITIVE template. The rule it should follow, and
now does: **a sign-crossing flip keeps the NEGATIVE-side template and ranges through it** — that line's
`negate` handler flips the bounds and `renderToken`'s `Math.min/max` re-sort puts them back, which is
exactly the game's own text. Same-sign flips (singular/plural, e.g. quality's "+0 Bolt"/"+2 Bolts")
still range through the HIGH template — that branch is unchanged and now has its own test.

Verified: 41 of the 63 zero-spanning affixes changed, 22 unchanged, and every new line matches the
user's game-data dump verbatim. `data/affixes.json` regenerated via `resolve:catalog` — 87 lines, and
82 of them carry the negative range (the other 5 are `lineSegments` fragments for
`UniqueMutatedVaalDeflectDamageTaken`, whose template changes wholesale). Tests green (69 after the sibling bare-{} fix landed in the same file); format, lint and
typecheck all green (⚠️ typecheck is CLEAN now — the `resolve.ts:934` ComponentCharges errors an older
note claimed are gone; don't repeat that claim).

⚠️ **It was NOT user-visible, contrary to what I first wrote here.** I checked all 5390 generated slices
for the old strings: none served. The affected mods are all `domain: item` / `generationType: unique`, so
they never reach the craftable mod slices, and unique mod TEXT on pages comes from the trade crawl's
`unique-mods.json`, not from this renderer. The one apparent hit — "30% increased Totem Duration" in
`skilltree/nodes.json` — is the **Spirit Bond** passive notable's genuine fixed value, not this bug.
**So this was latent bad data, not a live regression.** State it that way.

It still mattered to fix FIRST: Vaal cultivation pools are to be stored as affix IDs and rendered through
this exact path, and **23 of the 232 `*UniqueMutatedVaal*` mods are zero-spanning** — they would all have
shipped with the direction inverted. Related: [unique-pools-and-cultivation](unique-pools-and-cultivation.md) (where it was found),
[dont-declare-data-absent](dont-declare-data-absent.md).

⚠️ Only 3 of the 63 zero-spanning stats are ASYMMETRIC (`UniqueIncreasedMana2BigRange` -10..40,
`UniqueIncreasedAccuracy1BigRange` -200..400, `UniqueTowerBreachDensityIncrease` -20..10). The first two
are single-template blocks and are untouched; the third now reads "(-10–20)% reduced Monster density",
which is the same value set stated through the negative template. Bound order reads oddly for asymmetric
ranges — the accepted cost of one consistent rule, pinned by a test so nobody "fixes" it by accident.

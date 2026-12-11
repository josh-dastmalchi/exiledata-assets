---
description: "SHIPPED + PUSHED 2026-08-26 (ext 87d4a8a, ui 95203a0): /stonefist browse page + a section on the 37 unique glove detail pages. 'Way of the Stonefist' transforms glove mods and the dat ships both sides as affix id X vs HandWrapsX — a convention CONFIRMED on 407/411 rows. The per-unique binding is authored (dat can't provide it) from the owner's external dump."
type: project
updated: 2026-08-26
---

# Stonefist mod transforms

**The `HandWraps` affix-id prefix is the "Way of the Stonefist" TRANSFORM namespace**, not an item base.
`HandWraps<id>` is the transformed form of `<id>`. The user identified this lead and it checked out.

The notable (base tree node **39595**, Martial Artist, icon
`Art/2DArt/SkillIcons/passives/MartialArtist/MartialArtistHandWraps.png`): *"Gloves you equip have their
Base Type transformed to Fists of Stone while equipped, and their Explicit Modifiers are transformed
into more powerful related Modifiers / Ignore Attribute Requirements to equip Gloves"*.

## The measurement (all 598, done)

`HandWraps*` is **598 affixes**; **593 pair by the plain convention** (allow for our own trailing-`_`
disambiguation of collided ids). They split cleanly, and the three parts sum exactly to 598:
- **383** twin an ordinary glove-spawnable prefix/suffix → the rare/magic transform table
- **28** twin the `UniqueMutatedVaal*` set → the Vaal-cultivation layer (see [unique-pools-and-cultivation](unique-pools-and-cultivation.md))
- **187** twin a `Unique*` mod → the unique-glove layer, which is what shipped

⚠️ **`Fists of Stone` is `Metadata/Items/Armours/Gloves/FourGlovesDexIntAscendancy` — a dex_int base.**
That is WHY an Armour mod becomes Evasion/Energy Shield rather than more Armour. Without this the
transforms look like broken data (`LocalIncreasedPhysicalDamageReductionRating7` → "+4 Evasion per
player level").

⚠️ **The id keeps the ORIGINAL mod's name, so id and text disagree on purpose** —
`HandWrapsUniqueIncreasedAttackSpeed7` renders "5% reduced Cast Speed". Don't "fix" it.
⚠️ They carry **NO `mutatedunique_vaal` tag**, so a tag-based sweep misses them.
⚠️ **No dat table expresses the transform** — 1275 tables, nothing. It's an engine-side id convention.

## Validated against external data (the user supplied both, 2026-08-26)

1. **All 37 transformed uniques** (text of each glove as Stonefist renders it).
2. **A 411-row side-by-side** normal→transformed affix table (`c:\dev\stonefist.txt`, 54 KB), which also
   names each mod's SOURCE (essence tier, Katla's Gloom, Kolr's Hunt, Desecrated, Verisium alloys) and,
   for cultivation rows, `Vaal Cultivation Orb <unique>`.

Results: 411 rows parsed = exactly the 411 non-unique HandWraps mods; both sides found in the dat for
**407**; the convention **CONFIRMED 407, contradicted 0**. Per-unique: **175 lines bound, 0 truly
ambiguous, 9 passthrough, 2 internal markers.**

⭐ **The disambiguation trick that made the unique side possible.** Sets like
`UniqueIncreasedAttackSpeed4/8/9/11` are **byte-identical in `Mods` apart from their Id** while their
HandWraps twins render DIFFERENT text, so transformed text alone cannot pick one. The fix is a
**two-sided constraint**: transformed text narrows to candidate HandWraps ids, and the candidate's twin
must be a mod the UNTRANSFORMED unique actually has. That killed all 12 ambiguous cases.

⚠️⚠️ **AND THE BUG THAT ALMOST SHIPPED FROM IT: never take `to` from a text match.** Transformed text is
heavily shared — "(10–15)% more Global Evasion Rating and Energy Shield" is the transform of dozens of
different defence mods — so a text-matched HandWraps id is an arbitrary member of that set and usually
does NOT correspond to this unique's mod. Correct model: decide **`from`** by the cross-check, then
**DERIVE `to` = HandWraps+from**, then verify it renders the client's text. 177/177 pass that check.
The display looked right either way; only the resolver's own convention guard caught it. **A guard that
re-derives what you bound is worth writing even when the output looks correct.**

## What shipped

- `exiledata-extraction/dat-export/stonefist.source.json` — authored per-unique binding (37 uniques,
  184 mods) by dat mod id, + `MANUAL_TO` renames + manual line-groupings, all with reasons.
- `dat-export/resolve-stonefist.ts` (`npm run resolve:stonefist`) → `data/stonefist.json`. Guards:
  missing-id exit 1, shrink refusal, alternate-divergence, and the off-convention re-derivation check.
- UI: `/stonefist` browse page (`features/stonefist/`, own slice, 49 KB raw / **7 KB brotli**;
  page 252 KB raw / 17 KB brotli vs /uniques' 87–90 KB) + a "Way of the Stonefist" section on the 37
  unique glove detail pages. Nav: Items → "Stonefist gloves".
- Counts: **164 transformed, 13 identity, 5 passthrough.** Build: 7217 prerendered routes.

**Three categories, and the distinction matters:** *transformed* (variant renders different text),
*identity* (variant EXISTS and renders the same — e.g. `UniqueEnemiesKilledCountAsYours1`), and
*passthrough* (no variant at all — Facebreaker's unarmed mods, The Master's Reach's Reveal
Weaknesses/Eat a Soul, Atziri's Acuity's Blood Loss). UI shows both latter as "unchanged".

Answers to earlier open questions: **Shackles of the Wretched's four ailment-immunity lines DO
transform** (into curse mods). One id renames mid-id: `UniqueRecoupLifeOpenWeakness1` →
`HandWrapsUniqueRecoupLifeEnergyShieldOpenWeakness1` (the transform adds ES recoup) — the only one.

## Still open (small, found on the way)

- **`AbyssModGlovesAmanamuSuffixPercentOfLifeLeechInstant` is missing from `affixes.json`** although it's
  in `Mods` with a valid stat (`leech_%_is_instant`, translation `ranges: ["#"]`) and 10 of its 11
  `AbyssModGloves*` siblings ARE present. A real resolver bug; it's a **desecrated** mod (domain 28), so
  check the desecrated surfaces too. User chose to park it.
- ✅ **RESOLVED 2026-08-26, and my diagnosis had been WRONG.** I recorded that "the dat's own text for
  `chance_to_grant_frenzy_charge_to_nearby_allies_on_hit_%` is stale". It was not: `stat_descriptions.csd`
  defines that stat **twice** and our first-wins index took the stale earlier block. Fixed in the
  extractor (`csd-dedupe.ts`), so all three of Lochtonial Caress's charge lines now agree and the manual
  grouping is redundant rather than wrong. ⭐ The full rule, the `@`-table-label exception and the
  patch-diff consequence are in [csd-duplicate-stat-blocks](csd-duplicate-stat-blocks.md). **Lesson: "the dat is stale" was the lazy
  read; the real answer was that we were reading the wrong one of two rows.** The remaining "nearby
  allies" strings in gem data are the dat's own skill-description PROSE with no Presence variant, so
  they are not the same bug and should be left alone.
- **`unique-mods.json` is short for Hateforge** (2 mods; the transform shows 5) — the only crawl gap of
  the 37.
- The **383-row ordinary glove transform table** is validated but NOT built (user picked the unique side).
- `AscendancyMonk1Notable6` ("Way of the Mountain") now renders as a dotted keyword with no glossary
  term, from Sine Aequo's mod. Consistent with 60 other tolerated unresolved ids; left alone.

See [unique-pools-and-cultivation](unique-pools-and-cultivation.md), [dont-declare-data-absent](dont-declare-data-absent.md), [uniques-feature](uniques-feature.md).

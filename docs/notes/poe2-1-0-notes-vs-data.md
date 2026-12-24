---
description: "2026-12-11 reconcile of GGG's 1.0.0 patch notes against the 1.0 data (build 27312575): where the notes and the game disagree, big silent changes, and two gaps that are OURS (inherent skills lost, gem renderer gaps). Hotfixes 1-5 were exe-only (server-side balance, e.g. Igniferis, Shroud)"
type: project
updated: 2026-12-24
---

# 1.0.0 patch notes vs our data

Compared ~930 specific bullets (of 1803) against build 27312575, with 0.5.5h at extraction `a15beb8` as the
"before". The user's rules: a bullet that only says "changed/reworked" is not checked; a difference is an
explicit bullet the data contradicts, or a data change the notes never mention; for the passive tree only
big number changes or very different behaviour count. Match rate ~85%; the rest mismatched or can't be checked
(GameConstants, attack time, cooldown uses and the like aren't extracted). The method scripts were scratchpad-only.

## Notes contradicted by the data (spot-checked)
- Gems: Stormblast Bolts explosion 164-347% (notes 267-632%); Armour Explosion 40-145% (notes 75-365%);
  Corrupting Cry inflicts 50% LESS on Uniques (notes: more); Twister/Incinerate still -70% move speed (notes 50%).
- Items: Construct/Desolate Crossbow implicit is cooldown recovery, not "loads an additional bolt" (Bleak has
  the bolt); Blackfire's is 20% more ignite duration, not 30-40% ignite magnitude; Trarthan Cannon 25-35% (notes 15-25%).
- Uniques: Igniferis 0.2 (notes 0.5); Blood Price 15-20% (notes 25-33%); Stone of Lazhwar loses 10% mana (notes 5%).
- Tree: Gemling Thaumaturgy extra-damage on Explosive Spear/Glacial Lance/Oil Barrage 30% (notes 25%);
  Feral Invocation and Wind Blast "previously 40%" values were NOT changed; Acidic Concoction 30% per poison (notes 20%).
- Atlas: Secrets of the Azmeri 2s per 10 empowerment (notes 0.5s).

## GGG's revisions of 10/12 and 11/12 (re-fetched 2026-12-11, ext `dd834ae`)
GGG edited the post twice more (+235 bullets, 10 replaced). Resolved by the edits, now matching the data:
Armour Explosion (40-145%), Construct/Desolate (cooldown recovery), Blackfire (20% more ignite duration),
Trarthan (25-35%), Sunsplinter's cut (+2/+1/+1), the Fragmentation/High Velocity cost swap, Hexblast's quality, and
much of the silent implicit/APS sweep (Crescent/Slicing/Smooth staves, Artillery/Obliterator/Tribal/Double Limb/
Heavy/Cultist bows, Varnished/Engraved/Alloy crossbows, five spears, Flexed level 67). The new caster block (wand/staff/
focus "more Spell Damage" tiers, gem-level prefixes, 15 new suffixes) matches the dat exactly; GGG's suffix names
are slightly off (dat: "of Putrefaction", "of Collection", "of Hording"). Dance with Death is now "removed".
NEW mismatches from the edits: Bleak Crossbow is listed with the cooldown implicit but the dat keeps "Loads an
additional bolt"; Striking Spear keeps its lightning implicit beside the new +20 Spirit (notes: replaced).
Everything else below still stands unrevised.

## Hotfixes 1-5 (Dec 11-12, ingested 2026-12-12): server-side only, client data unchanged
All five shipped as Steam depot 2694492 updates that rewrote only `PathOfExile*Steam.exe`; the data depot 2694491
is still manifest `4287748435545914155` and `Bundles2/_.index.bin` is still the 27312575 file, so nothing to
re-extract. Their balance bullets are therefore invisible in the dat: Hotfix 4 (Lumerius phase 2 damage cut, Shroud
can't kill with hits or inflict damaging ailments "temporarily", Hulking Form vs campaign bonuses, Manifold Master
unallocation) and Hotfix 5 (Igniferis "once again" 1 Life per 0.2 regen every 4s; GGG says the 1.0.0 notes meant
4 per 0.5s but it actually shipped as 4 per 0.2s, "temporary until we can correct both values"). That explains the
Igniferis 0.2 vs 0.5 mismatch above: the dat was right, the notes were wrong. Expect its real fix in a later client patch.

## Big silent changes
Amazon Predatory Instinct 50% -> 25% more (no Amazon section in the notes); Finality 120% -> 60%; Acolyte lost
Embrace the Darkness (moved to a main-tree keystone); ~25 body armour implicits reworked; talisman and
Dedalian/Esoteric crossbow APS cuts; Innocence's Ambition / Sin's Lament are the reworked Flamepierce /
Freezefork ids, not new gems.
⚠️ Search the WHOLE notes before calling a change silent: the first pass read skill sections only and wrongly
listed Sorcery Ward (Witch Hunter section), the concoctions (Pathfinder) and Exsanguinate (Blood Mage) as silent.
Also don't compare swords/daggers/traps against their pre-1.0 rows: they were unreleased, so "changed" is noise.

## Gaps that are OURS, not the game's
- **Inherent skills:** ~~208 bases lost their "Grants Skill" lines~~ FIXED 2026-12-24: 1.0 dropped the shield and
  buckler rows from ItemInherentSkills because those skills are class defaults now (`CharacterMeleeSkills`), shown by
  a stat-less display implicit on each base. How we read them: [granted-skills-followup](granted-skills-followup.md).
- **Gem renderer:** ~~crossbow ammo skills show no cost~~ FIXED 2026-12-13 (resolve.ts `_ammo` branch): a
  Load-X gem's cost, cost type AND attack speed live on the FIRED skill's GrantedEffectsPerLevel row, not
  the loader's (before 1.0 the cost was on the loader); ammo gems had never shown attack speed (Armour Piercing Rounds 425%,
  Rapid Shot 550%). The rest was FIXED 2026-12-24 with the [accuracy audit](accuracy-audit-2026-12-24.md): Frozen Locus quality, Frozen
  Spite, Mana Flare, Bone Shrapnel, Vine Arrow's -50%, the raw `<<support_context_spell>>` labels, Rampage's Rage cost.
  Dreamer's Knell's triggered skill is moot: the support is not in the game (owner, 2026-12-24).

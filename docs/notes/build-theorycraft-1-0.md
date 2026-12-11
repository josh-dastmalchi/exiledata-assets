---
description: "2026-12-10 PoE2 1.0 build theorycraft with the user: Reverie Amazon core, companion Knight / Tactician Glory, unique-change combos, user-confirmed mechanics and open in-game tests"
type: project
updated: 2026-12-11
---

# 1.0 build theorycraft

Build ideas worked out with the user on 2026-12-10, from the 1.0.0 tree (`skilltree/tree-data.json`, vendored in commit 06a09cb) and the 1.0.0 patch notes. Unique TEXT came from the 0.5.5 trade crawl plus 1.0 note lines; the 67 brand-new 1.0 uniques had NO mods yet (redo once 1.0 is extracted). How to re-query: [tree-and-notes-queries](tree-and-notes-queries.md). Mechanics I misread: [poe2-mechanic-readings](poe2-mechanic-readings.md). Separate thread: [meta-forecast-1-0](meta-forecast-1-0.md).

**0.5.5 → 1.0 tree headlines:** crit CHANCE gutted (132 → 4 nodes; mostly became crit damage), Volatility and Incision removed, +1 max charge removed from many notables, flask notables reworded "during Flask Effect" → "if you've used a Flask in the past 8 seconds", "Surpassing chance" standardised, jewel sockets 18 → 66, ~1,778 nodes moved. New: Duelist (Master at Arms, Knight) and Shadow (Assassin, Infiltrator) ascendancies; Infernalist, Acolyte of Chayula, Blood Mage reworked; Pathfinder lost Concoctions.

**Reverie (body):** 1.0 = 60–70% less Life Flask Recovery (was 40–60%). Non-unique Life Flasks constant, cannot USE Life Flasks, cannot be instant, recovery cannot apply to anything but you.
- User-confirmed working: Hard to Kill (Flask Life Recovery RATE), Hale Heart (Life Recovery rate), The Gnashing Sash (overflow, but near-unobtainable), Shavronne's Satchel (flask life also to ES; best paired with ES BYPASS: Lich Soulless Form, Atziri's Disdain, Heavy Buffer, Legacy of The Unleashed rune).
- Dead with Reverie: every "used a Life Flask" condition, Emergency Aid, Nurturing Guardian, Umbilicus' flask-to-minions, unique life flasks, instant-recovery lines, Eternal Youth.
- Rate (Hard to Kill, Hale Heart, Chakra of Life) multiplies with amount nodes (Combat Alchemy, Heavy Drinker, Strong Brew, Spring Well, 20% small nodes). Flask Effect Duration may LOWER per-second recovery (untested).
- **The user's chosen Reverie Amazon core:** Azmeri Brew (constant flask also recovers Mana) + Mind-over-Matter-style effects + Meginord's Girdle IF its Glory works. MoM keystone is only 15 pts from the Huntress start (50% less Mana Recovery Rate); partials Mental Perseverance 16 / Chakra of Thought 18 / Lucidity 20 / Fortified Flask 19 (far, NE). Cheap flask core: Combat Alchemy 7, Hard to Kill 9, Hale Heart 13.
- Mana Flasks recover Life via Azmeri unpenalised, BUT the effect ends when Mana fills (and Reverie+Azmeri keeps Mana full): fix with a Seething (instant) or high Recovery-rate Mana Flask, or Melting Maelstrom.
- Oracle alternative: Harmony Within (hit damage to Mana while Mana > Life), The Lesser Harm.

**Meginord's Girdle (1.0, new drops only):** "Gain 10 Glory per second during Life Flasks" → permanent with Reverie. 1.0 banners: ONE per banner type, 100 Glory, 10 s duration, 30 Spirit each (per skill, not per placement). Glory payoffs: Spear of Solaris, banners, Skyfall, Hammer of the Gods, Call Upon the Deep (20% ele pen per Glory skill used in 6 s, no cap listed), Thrill of the Fight, Honourbound Valour → Oathsworn shrine buffs.

**Companions:** Knight's Squire is tagged Companion/Minion/Persistent; user confirmed it is a different type from beasts and equips BOTH weapon slots + helmet/body/gloves/boots. Sylvan's Effigy (sceptre, must be in YOUR main set) = any number of companions of different types; Yriel's Fostering / Trusted Kinship = two. Tactician: A Solid Plan halves banner Spirit (15), Whoever Pays Best 5 Glory/s + double storage, Watch How I Do It wants a real main-hand weapon (conflicts with a sceptre) → Tactician for banners + regular minions, Knight for companions.

**Best unique-change combos found:** Coward's Legacy = permanent Low Life (Killer Instinct, Defiance, Desperate Times regen, Pain Attunement); Gloomform shades on dodge + Prospero's Due + Powertread power charges; Boneshatter Endurance Charges → The Biting Gale (deflect all) / Nebuloch; The Knight-errant Valour → Honourbound; Keelhaul charges → Trarthan Ingenuity grenades; Xoph's Blood + Molten Tenet + Birth of Fury fire tank; Briskwrap corpses → Crypt Acolyte/Keeper.

**Oracle Entwined Realities (1.0):** the radius shrank with the 30% jewel-radius cut (965 vs 1379); NW keystones reach 367 nodes (was 540). Best NW anchors: Pain Attunement, Indomitable Will, Elemental Equilibrium.

**Runic Ward (1.0):** Infiltrator "Target: Cadigan's Forge" is the first tree Ward scaling (Ward per 5 Armour+Evasion / 2 per 5 ES on body armour; chosen skill 100% Ward cost efficiency + no Reservation; best target likely Leylines, now "more Damage" for attacks too). Olroth's Resolve lost Ward regen (now lose 50% Ward → 200% of it as Guard); Olroth's Conviction is a flat +500 Ward cost (needs a big pool: Runeforged Champion Cuirass 750–1000); Remnants of Kalguur now 50% on Immobilise; Repulsion −66% cost; Grim Pillars nerfed; Refutation removed; Wardbound Minions lost Repeatable, gained Cold; Sekhemas Ward damage now costs Honour. Ward runes/items in the data are 0.5.5.

**Hazards (1.0):** trigger only while armed; duration ticks only while armed; end-of-duration Hazards keep their spent duration on rearm (so they fire as soon as they re-arm). Rearm I/II now Surpassing (25/35%), Delayed Reaction gives no-duration Hazards 2 s. Tree: Pefected Priming → up to +100% crit dmg bonus while armed, Escalating Mayhem window now 8 s, new Mechanical Genius + Specialty Sapper, Delayed Danger lost its 40% damage, Shredding Contraptions removed. Shadow traps look like Hazards (trap notables grant Surpassing Rearm). Idea: Delayed Reaction + stacked Surpassing Rearm + Priming + Infinite Pursuit; Infiltrator Lord's Labyrinth Dart Traps per detonation.

**Open in-game tests:** Meginord's "during Life Flasks" counts Reverie's constant flask; its Glory reaches every Glory skill; "increased Glory generation" scales it; Reverie's penalty also shrinks Azmeri's Mana; MoM keystone's rate penalty hits flask Mana; Knight-errant Valour = Honourbound Valour; Squire using "Allies in your Presence" items or Alpha's Howl.

**Why:** the user is planning 1.0 builds and wants to resume this later.
**How to apply:** start here, re-verify anything game-mechanical with the user before building on it, and refresh the unique side once 1.0 data is extracted.

---
description: "Abyss data investigated 2026-11-13, NOTHING BUILT: the site has no Abyss mechanic page. AbyssAtlasPatterns = 3 fissure patterns (one per lich) x 6 step mods, all with text. Two open questions for the user before building /abyss."
type: project
updated: 2026-11-14
---

# Abyss fissure data

Investigated 2026-11-13 after [atlas-hideouts-feature](atlas-hideouts-feature.md) (user: "lets look at the fissures"). Findings were
reported to the user; no code changed. I recommended a new `/abyss` mechanic page per
[mechanic-page-convention](mechanic-page-convention.md) with the fissures as one section. User had not answered when the session compacted.

**The site has no Abyss page.** Only the `abyss-tablet` mod view, the `currency-abyss` item view, and the four
Abyss rows on /atlas/content (Abyss, Overrun by the Abyssal, Abyssal Depths, Abyssal Fissure).

**`AbyssAtlasPatterns` (3 rows, untapped):** Id, unnamed i32 (1/2/3), ContentType -> EndgameMapContent,
Mods[6] (domain 6, generation 3, ids `AtlasAbyssCrack*`), Animation (AbyssChasmRandom01-03).
- Faction is DERIVED: step 1 removes two of the three factions. Blackblood = Kurgal, Lightless = Amanamu,
  OfThePit = Ulaman.
- Steps 2 to 5 escalate (extra rares, extra Pits, more monsters, Abyssal/Lichborn modifier chance); step 6 is
  always "Abysses lead to an Abyssal Boss" plus a pattern-specific bonus. All 18 mods render through the
  existing stat translations.
- ContentType: Blackblood and Lightless point at AbyssDepths, OfThePit at AbyssOverrun. NOT understood.

**Open questions (ask the user, the domain expert):** how the six steps map onto the maps of a fissure
(one per map, stacking, or the lock on all); what the ContentType link and the 1/2/3 column drive.

**Companion data for an Abyss page**
- KeywordPopups: `AbyssCrack` ("Abyssal Fissure", the game's prose for the mechanic), ContainsAbyss,
  AbyssalDepths, AbyssalModifiers, AbyssalWasting.
- `AbyssMonsterModReplacement` (41 rows): ordinary rare monster mod -> pool of 12 Abyssal mods + 3 `AbyssMods`
  (probably Lichborn), weights all 100.
- ClientStrings `AbyssPinnacleLichOption{Amanamu,Kurgal,Ulaman}{1,2,3}` ("Amanamu's Fracturing", "Kurgal's
  Grip", "Ulaman's Storm"): names only, effect not yet found.
- Desecrated-domain (28) map mods `MapAbyssCracksAlwaysLeadToDepths`, `MapAbyssCracksAllMagicMonsterChance`;
  stat `map_is_abyss_fissure`.
- `AbyssBossLifeScalingPerLevel` (23 rows) is all zeros: dead. `AbyssBenchTicketTypes` is already tapped.

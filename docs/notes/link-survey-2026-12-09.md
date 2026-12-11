---
description: "Survey of unparsed tables/.csd that point at shipped data; what was fixed, what is still open, and the method. Canonical write-up is in DATA-CATALOG.md"
type: project
updated: 2026-12-09
---

# Link survey 2026-12-09

2026-12-09 (0.5.5h): surveyed unparsed sources for links to data we already ship. Canonical record:
`exiledata-extraction/DATA-CATALOG.md`, section "Link survey: unparsed sources that point at data we ship"
(method, fixes, open items, rejects). Labels are in `dat-export/catalog-notes.json`.

Built the same day (don't re-propose): blank atlas/Genesis choice options (variant `.csd` files), sceptre
`Spirit:` line (`ItemSpirit` via item-rules.json), Undying Hate's two pools (desecrated mods + 25 Tribute
notables). The user confirmed Undying Hate's outcomes vary with the souls count and can't be predicted, hence
pools.

Still open, none asked for yet: `CurrencyItems.FullStack_BaseItemType` splinter links (Simulacrum, Breach),
`PassiveJewelTransformations`, `Mods.GrantedEffectsPerLevel` for Delirium monster mods,
`Expedition2ElementalModConversions` cross-links, `EndgameCleansedMods` (mechanic unconfirmed).

**Why:** so the next "what are we not linking" pass starts from the open list instead of redoing the walk.

**How to apply:** re-run the three-way FK walk plus the per-`.csd` "ids we ship without text" check after a
major patch; the `.csd` check is the one that finds visible blanks. ⚠️ A variant `.csd` is short option-label
wording: use it as a FALLBACK only, never as an overlay that wins (it replaced 200+ good lines when tried).
See [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md), [csd-duplicate-stat-blocks](csd-duplicate-stat-blocks.md), [dont-declare-data-absent](dont-declare-data-absent.md).

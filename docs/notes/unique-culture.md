---
description: "Unique Culture (dat UniqueOrigins) and the tooltip header treatments it drives; Vaal symbols, Kalguuran Runic art, desecrated eye"
type: project
updated: 2026-11-14
---

# Unique culture

SHIPPED 2026-11-14: assets `1e2808c` (2 webps), ext `b05cd62`, ui `961bf6d`.

- Game term is **Unique Culture** (KeywordPopups `UniqueCulture`); data is `UniqueOrigins` -> `Origin`. 126 names
  at 0.5.5f: Kalguuran 14, Ezomyte 64, Vaal 48. resolve-uniques emits `culture` per unique; copy-catalog
  carries it onto the unique entry (detail slices and the /uniques grid).
- Tooltip treatment, **confirmed by the user from in-game screenshots**: Vaal = `VaalItemIcon` on BOTH sides of
  the normal unique header; Kalguuran and Ezomyte = nothing. ⚠️ I first guessed Kalguuran used the Runic
  header family (ItemFrameType rows 11-15) and built it; WRONG, the user checked Olroth's Resolve. What the
  Runic frames are for is unknown.
- Symbol size/position measured off a GGG render: ~0.45 of the bar height, centred vertically, centre a third
  of the way into the corner cap from the OUTER edge. My first eyeballed 0.7 was too large.
- ANYTHING carrying a **desecrated** mod gets `VeiledItemSymbol` (green eye) the same way (user). We show no
  rares, so copy-catalog flags `desecrated` on uniques whose random pool is named "Desecrated Modifiers":
  Grip of Kulemak, Heart of the Well, The Unborn Lich. The user named only the first and last; Heart of the
  Well came from the data and was flagged to them.
- Both symbols are PoE1's influence ItemSymbol family; the art is not named by culture, which is why a
  name search found nothing. `extract-tooltip-art.ts` pulls the 2 files.

Related: [ingame-item-frame](ingame-item-frame.md), [unique-pools-and-cultivation](unique-pools-and-cultivation.md).

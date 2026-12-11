---
description: "Where class/ascendancy icons come from (dat convention) + the extract-class-icons pipeline"
type: reference
updated: 2026-07-22
---

# Class/ascendancy icons

Class + ascendancy icons (the small round emblems, e.g. `/classes` pages) come from the game dat, NOT
the passive-tree export. The `Characters.Icon` dat column is EMPTY at 0.5.4c, but the icon path is
derivable and matches poe2db:

- **class icon** = `Art/2DArt/UIImages/Common/Icon<Characters.Id last segment>` — e.g. Huntress
  `Metadata/Characters/Dex/DexFourb` → `IconDexFourb`. Verified across all 12 classes.
- **ascendancy icon** = `<classIcon>_<Ascendancy.Id>` — e.g. `IconDexFourb_Huntress1` (Amazon).
- Physical bundle path (BC7 .dds): `art/textures/interface/2d/2dart/uiimages/common/<lowercased>.dds`.

Pipeline (all reproducible each patch):
- `exiledata-extraction/dat-export/config.json` — `Characters` table now includes the `Icon` column
  (still empty, but harmless; the derivation uses `Characters.Id`).
- `exiledata-extraction/dat-export/extract-class-icons.ts` (run after `extract:tables`) — decodes the
  35 icons (12 classes + 23 ascendancies, placeholder classes' ascendancies dropped) into
  `exiledata-assets/textures/interface/2d/2dart/uiimages/common/*.webp`, AND writes
  `data/class-icons.json` = `{ classes: {ClassName: path}, ascendancies: {AscId: path} }` (paths
  relative, no ext, like other artPaths → UI appends `.webp` via `assetUrl`).
- `sync-ui-data.ts` syncs `class-icons.json`; `exiledata-ui/scripts/copy-catalog.mjs` merges it into
  `skilltree/index.json` `classes[].icon` + `classes[].ascendancies[].icon`, so `SkillTreeService`
  taxonomy carries icons with no extra UI fetch. Rendered via `ArtThumb` in the /classes sidebar,
  landing, and detail header. See [home-since-major-rollup](home-since-major-rollup.md), [dont-declare-data-absent](dont-declare-data-absent.md).

Deploy order: push `exiledata-assets` BEFORE `exiledata-ui`, or the UI 404s the new icons (ArtThumb
shows a ◆ fallback) until assets catches up.

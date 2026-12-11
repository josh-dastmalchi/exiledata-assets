---
description: "What PoE2 art exists and how to decode it — full bundle/loose-file survey: usable 2D categories, formats, audio, the loose Bink videos, 3D models. Pointer to the canonical doc + survey tool."
type: reference
updated: 2026-12-11
---

# Art inventory

⭐ For a current, every-extension inventory (4.3M bundle files, 66 extensions, loose files with sizes) read
`exiledata-extraction/DATA-FILES.md` (`npm run catalog:files` + `catalog:files:doc`, 2026-11-14). Note the
loose FMOD `.bank` files (2,973, ~15 GB of music/sfx) the older survey missed.

A full survey of PoE2's art (bundle + loose-on-disk) was done on 2026-06-26. **Canonical doc:** the
`asset-extraction` skill, "Art inventory" section (`exiledata-extraction/.claude/skills/asset-extraction/SKILL.md`).
**Survey tool:** `dat-export/survey-art.ts` (`node survey-art.ts` → `data/art-survey.json`).

Headlines (0.5.3, ~4.19M bundle files):
- **2D icons/UI (EXTRACTED + committed 2026-06 via `extract-ui-art.ts`):** skill/gem icons
  `2dart/skillicons` (7.4k, 34.5 MB) and buff icons `2dart/bufficons` (1.3k, 3.2 MB) shipped
  wholesale. The big UI trove `textures/interface/2d/2dart` is ~606 MB and ~95% chrome
  (console/mobile/mtx/shop/login/league screens) — NOT committed wholesale; kept only the 4k
  `itemsbackground*`/`itemsheader*` tooltip frames + `characterpanel/4k` + `inventorypanel/4k`.
  See the `asset-extraction` skill "Extracting UI art" section.
- **Audio:** ~50,066 `.ogg` in the bundle — entirely untapped.
- **Videos:** 321 `.bk2` (3.47 GB) LOOSE on disk under `<install>/Art/Videos/` — only the 188
  `SkillTutorials` are converted; `SkillExamples` (21) and `CharacterCreation` (24) are the next
  cheap wins via the `skill-video-extraction` pipeline.
- **3D models** (`art/models/*`, millions) — proprietary GGG formats, impractical for web.

**Decode matrix:** R8G8B8A8 (uncompressed) → pure-Node `sharp`; BC1/BC7 → ImageMagick (update
2026-12-11: no longer; BC1/BC7 decode pure-Node via the vendored `dat-export/dds.ts` + `bc7.ts`, see
[poe2-toolkit-reference](poe2-toolkit-reference.md); ImageMagick is not a dependency). **Perf
gotcha:** to enumerate the bundle, count via the path-index strings — NEVER call `getFileInfo`
per file (hangs over millions). See [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [dont-declare-data-absent](dont-declare-data-absent.md).

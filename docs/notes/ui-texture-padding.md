---
description: "Since 0.5.5f GGG pads UI textures (+8px right/bottom); art/uiimages1.txt gives the real rect; extractors now crop to it"
type: project
updated: 2026-11-10
---

# UI texture padding

At 0.5.5f (found 2026-11-10) GGG re-packed many UI textures with 8px of transparent padding on the right
and bottom: AtlasIconContentBreach.dds is 104x104 for a 94x94 image. The DDS header has NO signal (real
104x104 BC7, full mip chain). A whole-texture decode draws icons shrunken into the top-left corner.

The game's own answer is `art/uiimages1.txt` (UTF-16LE, NO BOM): `"<image>" "<texture.dds>" x1 y1 x2 y2`,
an INCLUSIVE rect. ext `38ef8d3` added `dat-export/ui-image-rects.ts`; art-set.ts and extract-ui-art.ts crop
a single-image texture to its rect (a texture several images share is a sprite sheet, left whole).

**Why:** a 0.5.5f re-extraction rewrote 37 atlas icons with only that padding; caught by eye, not by tests.
**How to apply:** after any UI-art re-extraction, a diff where every image grew by the same few pixels
with identical content is padding, not new art. Existing atlas icons are 96x96 (older textures); a
re-run now yields the game's 94x94, which is correct. Related: [local-dev-and-deploy](local-dev-and-deploy.md), [art-inventory](art-inventory.md).

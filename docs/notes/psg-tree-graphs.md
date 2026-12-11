---
description: "The bundle ships FOUR passive-graph files (.psg) — the character tree, the LIVE PoE2 atlas passive tree (574 nodes), the Genesis/Brequel tree (248), and a [DNT] map-layout scaffold. The v3 .psg binary format is cracked (validated byte-clean against a JSON twin) and the orbit radii are recovered exactly from the character tree, so /passives/tree's engine can render the atlas + genesis trees. Investigated 2026-08-01; both trees SHIPPED 2026-08-02 as /atlas/tree and /breach/tree."
type: project
updated: 2026-12-11
---

# .psg tree graphs

User asked (2026-08-01, before starting Atlas v2) whether the `/passives/tree` renderer helps with the
Genesis or Atlas trees. **It does** — the engine was never the blocker, the INPUT was, and the input
exists in the bundle. Nothing built yet; this is the reconnaissance.
Update 2026-12-11: built the next day. `/atlas/tree` and `/breach/tree` shipped 2026-08-02 (ext `4cd9de7`,
ui `2aaf0fc`); see [atlas-tree-feature](atlas-tree-feature.md) and [breach-skill-tree](breach-skill-tree.md). The "Atlas v2" masters panel named
at the end also shipped 2026-08-02 as `/atlas/masters`.

## The four graphs (`.psg`, all under `metadata/`)

`PassiveSkillTrees` (5 rows) names them via `PassiveSkillGraph` + picks frame art via `UIArt`
(→ `PassiveSkillTreeUIArt`, 9 rows — the atlas tree has its OWN frames, id 4).

| file | type | groups / nodes / edges / roots | what |
|---|---|---|---|
| `passiveskillgraph.psg` | 0 | 1623 / 5152 / 6070 / 6 | the character tree (we render this from GGG's web export instead) |
| `atlasskillgraphs/atlasskillgraph.psg` | 1 | 253 / **574** / 584 / 7 | **the live PoE2 atlas passive tree** — 44 keystones, 224 notables |
| `leagueskillgraphs/chayulatreepassiveskillgraph.psg` | 2 | 228 / **248** / 245 / 5 | the **Genesis Tree** (Chayula = Breach; see [breach-skill-tree](breach-skill-tree.md)) |
| `atlasskillgraphs/endgamemaplayoutgraph.psg` | 1 | 611 / 611 / 800 / 0 | ⚠️ **SKIP** — 610 of 611 names are `[DNT]`, 610 have no stats. Internal scaffolding for GENERATING the atlas map ("Inner Node", "Wall Tower", "White Node"), not player-facing |

**⚠️ The atlas graph is LIVE, not a PoE1 leftover** — worth stating because [atlas-feature](atlas-feature.md) warns that
`Atlas*` tables mix PoE1 content into live tables with no structural tell. Here the evidence is
positive: **0 nodes marked `[DNT]`/UNUSED**, and the mechanic histogram is pure PoE2 — Biome 85,
Generic 79, Abyss 37, Incursion 37, Ritual 35, Breach 33, Delirium 32, Expedition 25, plus Strongbox /
Azmeri / Essence / Shrines / Tablet / Tower / Waystone / Rogue-exile clusters. Those **six mechanic
clusters are exactly the six `AtlasPassiveSkillSubTrees` rows** (Breach, Expedition, Delirium, Abyss,
Incursion, Ritual) and the 7 roots = main tree + 6 sub-trees. Two independent sources agreeing.

## The `.psg` v3 format — cracked, and byte-clean on all four files

Two graphs ship a **UTF-16LE JSON twin** next to the binary (`royalepassiveskillgraph.json`,
`chayulatreepassiveskillgraph.json`) — that pair is the Rosetta stone. Parsing the Brequel `.psg` and
diffing against its own JSON gave **0 mismatches across 228 groups / 248 nodes** (centres, ids, orbit,
orbitIndex and every edge), consuming exactly 10777/10777 bytes. All four parse with zero bytes left over.

**The parser is now committed as `exiledata-extraction/dat-export/psg.ts` with 14 tests in
`psg.test.ts`** — don't re-derive it. Format:

```
u8  version (3)
u8  type            0 = Character, 1 = Atlas, 2 = BrequelTree
u8  orbitCount (10)
u8  nodesPerOrbit[orbitCount]        == 1,12,24,24,72,72,72,24,72,144
u32 rootCount   ; rootCount  x EDGE   -- GGG's JSON calls these "Root Edges"; they ARE edge records
u32 groupCount  ; groupCount x {
      f32 x, f32 y                    == "Centre X" / "Centre Y"
      u32 associationKey, u32 backgroundOverride, u8 isJewelPositionReference
      u32 nodeCount ; nodeCount x {
        ID, u32 orbit, u32 orbitIndex
        u32 edgeCount ; edgeCount x EDGE
      } }

ID   = u16 PassiveSkillGraphId + u16 pad        (4 bytes)
EDGE = ID + i32 curve                           (8 bytes)
```

⚠️ **There is ONE id encoding.** An earlier version of this note said "u16 + 6 bytes of padding", which
*works for roots* (their curve slot is always 0) and then desynchronises the parse the instant it's
reused for a node, whose `orbit` follows after only 2 pad bytes. **Both wrong widths are silent**: a
fixture written at the wrong width agrees with a parser read at that width, so the tests pass. What
pins it is (a) parsePsg asserting it consumed the file EXACTLY — all four shipped graphs do — and (b) a
hand-written-bytes test. I hit both mistakes in one sitting; the byte-exactness check caught both.

Ids are `PassiveSkills.PassiveSkillGraphId`, and the join is **total: 574/574, 248/248, 5152/5152** — so
name, stats, icon and the keystone/notable flags all come from the dat row.

## ⭐ Arc geometry — derived, not guessed

The psg has no arc centres (GGG's web export ships them as `edges[].orbitX/orbitY`); it has a per-edge
`i32 curve`. `0` and the `0x7fffffff` sentinel mean a straight line. Otherwise:

```
r = ORBIT_RADIUS[|curve|]                       // GGG's own edge.orbit == |curve| - 1
centre = chordMidpoint − sign(curve) · √(r² − (d/2)²) · unitPerpendicular(a→b)
```

**1733 of 1733 character-tree arc centres reproduced, worst error 0.134 units.** ⚠️ My first rule —
"same group + same orbit ⇒ an arc around the group centre" — was wrong on **2676 edges** (1273 false
arcs, 1403 missed) and the arc centre is almost never a group centre. The character tree is the
Rosetta stone for this because it's the one graph with both sources; check any new geometry rule there
before trusting it elsewhere.

## ⭐ The orbit radii, recovered exactly

The `.psg` gives group centre + orbit + orbitIndex but **no x/y** — unlike GGG's web export, which bakes
them (tree-core's `types.d.ts` says the orbit-radius constants "are not shipped", which is true of the
export, not of the game). The character tree ships **both**, so it is a labelled calibration set:

```
radius by orbit = [0, 82, 164, 334, 488, 657, 839, 250, 1076, 1320]   // note orbit 7 is OUT of order
x = groupX + r * sin(orbitIndex / nodesPerOrbit[orbit] * 2π)
y = groupY - r * cos(...)
```

Reprojecting all **5150** character-tree nodes this way vs GGG's baked coordinates: **worst error 0.095
world units** (spread within an orbit ≤ 0.16 — just float rounding). So the formula is exact and the
same constants place atlas + genesis nodes with no guessing. `metadata/passiveskillgraphguidesettings.json`
(`Segmets: 36`, `Radii: [1700…11000]`, `Triangle_Step: 200`) is the tree-EDITOR's guide grid — **not**
these radii; don't mistake it for them.

## What is reusable vs what is new work

**Reusable as-is:** `buildScene`, orbit/arc projection, `nodeSize`, connections, allocation + pathing,
`viewport.ts`, and the whole Angular+Pixi `tree-view.ts` draw layer. The engine consumes `TreeData` and
does not care where it came from.

**New work, in rough order of cost:**
1. **A `TreeData` normalizer per graph** — the psg → `groups`/`nodes` with computed x/y. Mechanical.
2. **Sprite atlases.** The character tree gets sheets + an 838-key manifest from GGG's export. Atlas /
   Genesis icons are individual `PassiveSkills.Icon_DDSFile` paths (e.g.
   `Art/2DArt/SkillIcons/passives/AtlasMasters/…`) → extract per-icon webps + build our own manifest.
   Known pattern in this repo, but it is the bulk of the work.
3. **Arc edges must be INFERRED.** GGG's export flags which edges are arcs and gives the arc centre; the
   psg gives only node→node. tree-core's `placeConnection` already falls back to an arc around the
   shared group centre — verify that looks right rather than assuming.
4. **`TreeData` is class-centric** (`ClassDef` with baseStr/dex/int, `CentreArt` hub rings, ascendancy
   discs). Neither tree has classes; the organizing unit is the sub-tree — 6 for the atlas, 5 for
   Genesis (`BrequelPassiveSubTrees`, each with `MaxPoints`: Currency 15, Rings 10, Amulets 15…), each
   with its own background art and `IllustrationX/Y` + `CounterX/Y` offsets. Either synthesize a
   degenerate class/hub or teach the renderer to tolerate zero classes.
5. **Columns to add to `config.json`'s `PassiveSkills`** — currently extracted without them:
   `AtlasSubTree`, `IsRootOfAtlasTree`, `AtlasNodeGroup`, `Group`, `BrequelTree`, `IsJewelSocket`,
   `IsJustIcon`, `NodeFrameArt`, `SkillPointsGranted`, `FlavourText`. Cheap.

**Note the scope confusion to avoid:** the pending "Atlas v2" task is `AtlasClassPassives` (36 keystones
in 4 master classes — Doryani / Hilda / Jado, with `KeystonesUI` tab art). Those are a **separate tabbed
panel, NOT nodes in this graph** — none of the 574 are them. The atlas tree is a bigger, different
feature. See [atlas-feature](atlas-feature.md), [skilltree-feature](skilltree-feature.md), [breach-skill-tree](breach-skill-tree.md), [dont-declare-data-absent](dont-declare-data-absent.md).

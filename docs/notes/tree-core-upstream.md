---
description: "Findings against @poe2-toolkit/tree-core@1.0.0 worth sending upstream (rajtik76/poe2-toolkit, MIT): its docs claim GGG omits the orbit-radius constants (they don't — we recovered them exactly), and its arc-centre comment is wrong in 1697 of 1733 cases. Both are PR-shaped. Found 2026-08-01 building /atlas/tree. tree-core 2.0.0 (the UI's dep since) no longer carries either wrong comment."
type: reference
updated: 2027-01-01
---

# tree-core upstream findings

Recorded at the user's request while building [atlas-tree-feature](atlas-tree-feature.md): *"if we encountered problems with
using tree core, let's record that too - especially if it is something we can send a PR for."*

**Nothing blocked us** — reusing the engine for a completely different tree cost two edits in OUR
renderer and zero in tree-core. But two of its documented claims are provably wrong, and fixing them
would let it consume `.psg`-derived trees instead of only GGG's web export. Package:
`@poe2-toolkit/tree-core@1.0.0`, from sibling `C:\dev\poe2-toolkit` (MIT) — see
[poe2-toolkit-reference](poe2-toolkit-reference.md). Upstream is rajtik76/poe2-toolkit.

**Where the findings stand (checked against 2.0.0's dist, 2026-12-11; the UI has moved on to later majors,
see [dependency-upgrade-policy](dependency-upgrade-policy.md)):** the DOC halves of findings 1 and 2 are
moot. `geometry/orbit.js` no longer claims GGG omits the orbit-radius constants, and
`scene/connections.js` says arcs come from the `.psg` and no centre is guessed. The CODE half of finding 1
was not adopted: `nodePosition` still reads only baked `x`/`y`, with no orbital fallback. Finding 3 still
stands: `Scene.centre` is non-optional in `types.d.ts`. Not recorded here: whether we sent any of this
upstream. The sections below quote 1.0.0, the version they were found against.

## 1. ⭐ The orbit-radius constants DO exist (PR: add them + an orbital `nodePosition` fallback)

`dist/geometry/orbit.js` and `types.d.ts` both assert:

> GGG omits the orbit-radius constants PoB used for that computation; baking the coordinates is GGG's
> substitute.

True of the **web export**, false of the **game**. Every `.psg` graph in the bundle stores group centre +
orbit + orbit index and no coordinates, so the constants must exist — and they're exactly recoverable
from tree-core's own input, because the character tree ships both. Measure `|node − groupCentre|` per
orbit over GGG's baked data:

```
ORBIT_RADIUS   = [0, 82, 164, 334, 488, 657, 839, 250, 1076, 1320]   // orbit 7 IS out of sequence
nodesPerOrbit  = [1, 12, 24, 24, 72, 72, 72, 24, 72, 144]            // shipped in every .psg header
x = groupX + r·sin(2π·orbitIndex/slots) ;  y = groupY − r·cos(…)
```

Spread within an orbit ≤ 0.16 units; reprojecting all **5150** character-tree nodes reproduces GGG's
baked coordinates with a **worst error of 0.095 units** (float rounding in the export). So this is
recovery of real constants, not a fit.

**PR shape:** export `ORBIT_RADIUS`, and have `nodePosition` fall back to the orbital computation when a
node has no baked `x`/`y`. That single change makes `TreeData` expressible from a `.psg`, which is the
only source for the atlas passive tree, the Genesis/Brequel tree and the Royale tree — none of which
have a web export. (⚠️ `metadata/passiveskillgraphguidesettings.json` looks like this table and is NOT:
`Segmets: 36`, `Radii: [1700…11000]`, `Triangle_Step: 200` is the tree EDITOR's guide grid.)

## 2. ⭐ The arc-centre comment is wrong (PR: fix the doc; optionally derive arcs from the psg)

`dist/scene/connections.js` says the arc centre is:

> carried here as the explicit arc centre (**the owning orbit's group centre**)

Measured against GGG's own `edges[].orbitX/orbitY` on the character tree: of **1733** arc edges, the
centre equals the `from` node's group centre in **36**, the `to` node's in **0**, and **neither in
1697**. The parenthetical is wrong ~98% of the time. (The surrounding logic is fine — it just uses the
supplied centre — so this is a doc fix, but it's the kind of comment that sends the next person down a
wrong path. It sent me down one: I built "same group + same orbit ⇒ arc around the group centre" on it
and it was wrong on 2676 edges.)

**Bonus PR:** the arc is fully derivable from the psg's per-edge `i32 curve`, which tree-core doesn't
know about — radius `ORBIT_RADIUS[|curve|]`, centre on the chord bisector at
`−sign(curve)·√(r²−(d/2)²)`. That reproduces **1733/1733** of GGG's centres to within 0.134 units, so a
psg-fed tree needs no external arc table. Full spec in [psg-tree-graphs](psg-tree-graphs.md) / `dat-export/psg.ts`.

## 3. Classless trees are second-class (API change, lower priority)

`computeCentreLayout` handles `classes: []` gracefully — origin centre, zero-radius rings — and the
comment even says "a degenerate tree". But `Scene.centre` stays non-optional, so a renderer that trusts
it draws a zero-radius hub at the world origin; on the atlas tree that origin isn't even inside the
tree. We guard in our own view instead. Making `Scene.centre` optional (or adding `hasCentre`) would
make a hubless tree a stated case rather than one every consumer rediscovers.

## 4. A connectionless mastery is permanently inactive (renderer judgement, not a bug)

`buildScene` lights a mastery pattern via `node.connections.some(c => allocated.has(c.id))`. The atlas
tree's 38 mastery patterns are pure decoration with **no edges at all**, so they can never light and
render dim forever. Sensible for the character tree; worth knowing before assuming the art is broken.

Related: [psg-tree-graphs](psg-tree-graphs.md), [atlas-tree-feature](atlas-tree-feature.md), [skilltree-feature](skilltree-feature.md), [poe2-toolkit-reference](poe2-toolkit-reference.md).

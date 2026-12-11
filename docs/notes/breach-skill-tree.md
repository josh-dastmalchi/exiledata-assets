---
description: "BREACH is SHIPPED (2026-08-02: assets fdbc2a2+af7030e, ext 4cd9de7, ui 2aaf0fc): /breach + breachstones/encounter/grafting + /breach/tree, the 248-node Genesis Tree (dat codename `Brequel`). The 365-vs-248 passive discrepancy is RESOLVED — 97 are CHOICE VARIANTS of template notables, not missing nodes. The Breachstone Womb is UNFINISHED (0 allocatable passives)."
type: project
updated: 2026-12-11
---

# Breach / Genesis tree

`Brequel` is GGG's internal codename for the **Breach** mechanic. Player-facing: the **Genesis Tree**,
whose currency is **wombgifts**. Fully separate from the main passive tree (no `PassiveSkillGraphId`
overlap with our 4,901-node `skilltree.json`).

**SHIPPED 2026-08-02** — assets `fdbc2a2` + `af7030e` (incl. the Pages deploy), ext `4cd9de7`, ui `2aaf0fc`.
⚠️ The ship caught a production-only 404 in this feature's art: see the casing invariant in
[local-dev-and-deploy](local-dev-and-deploy.md).

## What shipped

- **`/breach`** — MechanicShell + `BREACH_NAV` (Overview · Breachstones · Chayula Encounter · Grafting ·
  Genesis Tree↗). Overview = the 5 Wombs, **where the points come from**, and Breach's Atlas content.
- **`/breach/breachstones`** — the 26 stones as a **lord × grade grid** (5 lords × 5 grades + 1 plain).
- **`/breach/encounter`** — the 16 Chayula radial options, **split by `mapAdded`**.
- **`/breach/grafting`** — the 7 crafting bases + the Graftblood curve (inline SVG + a milestone table),
  with an explicit "partly unreleased" note.
- **`/breach/tree`** — the Genesis Tree through the same renderer as `/atlas/tree`. See
  [atlas-tree-feature](atlas-tree-feature.md); the two pages are now thin wrappers over a shared `PsgTreePage`
  (renamed `TreeShell`, `features/skill-tree/tree-shell.ts`, ui `2d88a0e`).
  Update 2026-12-11: `MechanicShell` above is now `SectionShell` in `src/app/ui/` (ui `d4a4475`), with
  `BREACH_NAV` in `ui/section-nav.ts`.

## ⚠️ "Chayula Encounter" IS OUR PAGE TITLE AND IT IS AN INTERNAL CODENAME (found 2026-08-06, NOT FIXED)

`/breach/encounter` ships with the heading **"Chayula Encounter"**, and so do `BREACH_NAV`
(`section-nav.ts`), the page's SEO title, and the resolver's description. That name comes straight from
the dat id namespace `Metadata/Monsters/Breach/ChayulaSkills/*`. **The player-facing name for this
encounter is a "Breach Hive"** - a rift that already grew out of control, with walls to break and
**Ailith** defending the centre while monsters run inward, as opposed to the "Unstable Breach" (the
classic expanding ring off a Breach Hand, extended by kills, ends by stabilising into rares). Our own
blurb already says "Ailith holds the Hive"; only the title disagrees with it. Same class of mistake as
calling the Genesis Tree "Brequel". **Renaming it is a small, real fix.**

While there: the guide's chain is **300 Breach Splinters -> a Revelatory Wombgift -> birthed into a
Breachstone at the Genesis Tree -> placed on the Atlas to reveal a Breach Stronghold -> It That Was Tul
and It That Was Esh -> a Breachlord Sac -> through the hidden door past The Dreamer into the Twisted
Domain -> Xesht, We That Are One**. `ChayulaTulAndEshSpawnDaemon` in our own row set corroborates it.
⚠️ **OPEN QUESTION, do not assert either way:** the guide describes a single generic Breachstone, while
`/breach/breachstones` ships a **5-lord x 5-grade ladder of 26** (Xoph / Tul / Esh / Uul-Netol /
Chayula). The lords are demonstrably live in PoE2, but a per-lord GRADE ladder is the PoE1 shape. Check
the rows against a live drop source before trusting that page. Also unbuilt and named by the guide: the
**Grasping Orchid** (60 Breach Rings -> a `Grasping Mail` body armour that rolls RING mods and takes
Catalysts), unlocked by delivering The Head of Vruun to Ailith.

## ⭐ THE 365-vs-248 DISCREPANCY IS RESOLVED — don't re-investigate

365 `PassiveSkills` rows carry a `BrequelTree`; the graph places **248**. The 117 extra are NOT missing
nodes:

- **97 = CHOICE VARIANTS of 37 placed notables.** `BrequelTreeCurrency37` is the placed node "Rejection
  of One", whose own stat line is the bare template **"Birthed Items cannot be"**; `…37a`–`…37e` are the
  five selectable completions ("Cannot Birth Xoph's Catalysts", …). Variants have no position and no
  unlock row — they're outcomes of allocating the parent. The resolver attaches them as **`choices`** and
  the tree tooltip renders them under "Choose one". **The `_` suffixes on some Ids are GGG dedup noise —
  strip trailing underscores before matching, and match the parent by plain string, not a built regex.**
- **13** authored-but-unplaced rows that DO have a `BrequelTreePassiveUnlocks` row (e.g. "Increased Orb of
  Transmutation Chance") — an unlock recorded with no home in the live layout.
- **7** explicitly named `[DNT] Unused`.

**Trustworthy: the graph's 248 = 5 start points + 5 Womb slots + 238 allocatable.**
Membership comes from **`BrequelTreePassiveUnlocks`** (254 rows) for allocatable passives,
`BrequelTreeSlots` for the Wombs, and the row's own `BrequelTree` for the 5 start points (which have
neither). The tag AGREES with the unlock table on all 238 (0 disagreements) — it's just far broader.

## The five Wombs

| Womb | wombgift | grows into | allocatable | base points |
|---|---|---|---|---|
| Currency | Lavish | Currency | 78 (27N, 5 choice) | 15 |
| Amulets | Ornate | Amulet | 58 (22N, 8 choice) | 15 |
| Rings | Signet | Ring | 54 (23N, 14 choice) | 10 |
| Belts | Banded | Belt | 48 (20N, 10 choice) | 10 |
| **Breachstones** | Revelatory | Breachstone | **0** | 10 |

- ⚠️ **The Breachstone Womb is UNFINISHED**: start point + slot, zero allocatable passives. Corroborated
  by `RewardStringSingle` pointing at the **Currency** ClientStrings2 row — and no
  `ReceivedBrequelTreeBreachstonePassivePoint*` string exists at all. Both facts are surfaced on the page
  (`unfinished` / `rewardTextIsCurrencyCopy` flags), not smoothed over.
- ⚠️ **`MaxPoints` IS A BASE, NOT A CAP** — shipped as `basePoints`. `BreachTreeSlotPointsHoverPopup` says
  it outright: points come from the **Keepers of the Flame** quest and the **Breach sub-tree of the ATLAS
  tree** (and the Genesis icons are literally `Keepers*Node.dds`). The atlas nodes that raise it —
  "Diverse Control" +2/Womb, "Growing Wealth" +5 Currency, "Exquisite Design" +5 Amulet — ship as
  `atlasPassives`, a real cross-link to [atlas-tree-feature](atlas-tree-feature.md).

## Table quirks worth keeping

- ⚠️ **`RewardStringSingle`/`Multiple` target `ClientStrings2`, NOT `ClientStrings`** (837 rows vs 9619).
  Resolving them against `ClientStrings` yields plausible nonsense ("Play", "Max Level", "Cost") — which
  is exactly the failure mode that looks like correct data. The schema names the table; check `validFor:
  2`, since the PoE1 entry for the same table lists different columns AND lacks `MaxPoints`.
- ⚠️ **A lord's BASE Breachstone has no tier tag.** Only the four upgrades are tagged
  `breachstone2`…`breachstone5`; the base carries a bare `breachstone`. Reading the tag alone silently
  dropped all five base stones out of the ladder. **Derive the grade from the Id's numeric suffix**
  (`…FragmentFire` = 1, `…Fire5` = 5) — GGG's numbering starting at 2 for "Charged" is itself the evidence.
- **`BrequelEncounterSkills` = 16 rows, 9 map-added** (an earlier note said 7 — wrong). Rows 0–6 are
  always available; 7–15 each carry a `map_breach_additional_*` stat, i.e. a map/tablet modifier grants
  them. Phrased as player actions: "Heal Ailith", "Sacrifice half of Ailith's Life to gain Rarity".
  Row 6 tucks a caveat into an `<italic>{…}` block on a 2nd line → needs `stripRichText`, not just
  `stripLinks`, and the split becomes a footnote.
- **Icons are only 9 distinct sprites** — generic `Keepers{Currency,Equipment,Unique,Miscellaneous}{Node,Notable}`
  + `MasteryBlank` (the 5 Womb keystones), all under `Art/2DArt/SkillIcons/passives/` (the same dir as the
  character tree, but 8 of the 9 are NOT in the shipped skilltree sheet). Native sizes: 64² normal, 128²
  notable, 172² MasteryBlank. Plus the tree's OWN 6 frames from `PassiveSkillTreeUIArt` set 8
  (`BrequelSkillTree`): PSSkillFrame 92², Notable 152², **Keystone 157×240** — the Womb frame is
  `BreachTreeInventorySlot1x1`, an item slot, so it is PORTRAIT. Sheet: 15 sprites, 1014×354, **93 KB**,
  at a content-hashed filename.
  ⚠️ **This tree exposed THREE sprite bugs in one sitting, all mine, all detailed in
  [atlas-tree-feature](atlas-tree-feature.md):** (1) a flat 72² cap squashed the 128²/172² icon art — *"the nodes seem to
  render at a lower quality than I'd expect"*. (2) Repacking at the stable path `icons.webp` skewed
  against the `immutable` cache — *"a low quality border with two different square icons inside"*.
  (3) The **borders** were the character tree's frames at half the bundle's resolution — *"the borders on
  both the atlas and genesis trees still look low quality, even with caching off"*; each tree now packs
  its own, and the renderer learned to fit non-square frames.
  ⚠️ **`BrequelSkillTreeMultichoice` is unused** — GGG has a distinct "fancy" frame for the 37 choice
  nodes. Wiring it needs a renderer change (frames key off `kind`, and there's no `choice` kind); it would
  make choice nodes identifiable at a glance. Good follow-up.
  ✅ DONE 2026-08-05 (ext `ccb7fe6`, ui `6f1a205`): packed as `ChoiceFrame{Unallocated,Allocated}` and
  passed to TreeView as a `choiceNodes` input; see [atlas-tree-feature](atlas-tree-feature.md) "Polish pass".
- **A "graft" sub-system is only partially shipped**: `BrequelGrafts`, `BrequelGraftTypes`,
  `BrequelGraftSkillStats`, `BrequelGraftGrantedSkillLevels`, `BrequelGraftInventoryLayout` are
  `validFor: 3` with **no rows**, while `BrequelItemResourceValues` (the 100-row Fleshgraft→Graftblood
  curve, 8→1297) IS present. The page says so in as many words. Re-check after a patch
  (cf. [dont-declare-data-absent](dont-declare-data-absent.md)).
- Still unextracted if ever needed: `BrequelExchangeLayout` (60, Id + 3 unnamed floats — a stash layout),
  `BrequelLockerLayout` (0), `BrequelFruitQuests` (0).

## Verification (no eyes on the canvas)

Same headless dry-run as the atlas tree: **0 missing sprite keys**, **248/248 reachable from the 5 roots,
0 orphans**, every Womb has its slot, and all 38 item-art files already existed in the assets repo.
Gates: ext 60 tests + check clean; ui check (50/59/7) + build **6179 routes** (+4), sitemap 6183.

## Files

- ext: 4 more config tables for the frame art (`PassiveSkillTrees`, `PassiveSkillTreeUIArt`,
  `PassiveSkillTreeNodeFrameArt`, `PassiveSkillTreeConnectionArt`),
  `resolve-genesis-tree.ts` → `data/genesis-tree.json` (170 KB), `resolve-breach.ts` →
  `data/breach.json` (26 KB), `extract-breach-art.ts` (15 radial icons), `extract-tree-art.ts`
  (generalized from `extract-atlas-tree-art.ts`, takes the tree name), `BrequelTreePassiveUnlocks` in
  config.json, 3 new npm scripts + the `resolve` chain (**genesis-tree BEFORE breach** — breach reads it),
  2 sync:ui entries.
- assets: `genesis-tree/{icons.webp, manifest.json}`, `2dart/uiimages/ingame/BreachLeague/` (15 webp).
- ui: `breach.models.ts`, `breach.service.ts`, 4 page pairs, `genesis-tree-page.ts`,
  `skill-tree/psg-tree-page.ts` (shared; now `tree-shell.ts`), `BREACH_NAV`, routes + server routes + `_redirects` +
  `CSR_ROUTES` (since replaced: gen-sitemap derives CSR routes from `_redirects`), site-nav Endgame entry (that group is now "Content"), 2 copy-catalog blocks (4 breach slices + the tree),
  and in `tree-view.ts` the `fitSprite` aspect fix.

Related: [atlas-tree-feature](atlas-tree-feature.md) (the template + the shared page), [psg-tree-graphs](psg-tree-graphs.md) (the format +
geometry), [endgame-page-consistency](endgame-page-consistency.md), [flat-feature-routes](flat-feature-routes.md), [gold-economy-data-model](gold-economy-data-model.md)
(wombgifts carry a gold price), [skilltree-feature](skilltree-feature.md) (do NOT merge these trees).

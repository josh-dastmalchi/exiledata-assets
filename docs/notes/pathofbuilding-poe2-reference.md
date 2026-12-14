---
description: "Local sibling repo C:\\dev\\PathOfBuilding-PoE2 — PoE2 build-planner (Lua); what to reuse as data source / reference"
type: reference
updated: 2026-12-13
---

# PathOfBuilding-PoE2 reference

`C:\dev\PathOfBuilding-PoE2` — the Path of Building Community fork for PoE2 (Lua desktop app, MIT
license; unique/base data marked © GGG). Surveyed 2026-07-16 for passive tree / item tooltips /
unique modeling. Actively maintained (near-daily commits, patch 0.5 current).

**Upstream state, checked 2026-08-21 (origin/dev `5d173cbf8`, releases v0.23.0 + v0.23.1):** none of the
four paths we consume changed — `src/Data/Uniques/`, `src/Data/StatDescriptions/`,
`src/Modules/StatDescriber.lua`, `src/Data/QuestRewards.lua` all clean. So **no `pob:uniques` re-parse and
no StatDescriber re-diff was owed** despite two releases. What moved: `SkillStatMap.lua`,
`Data/Skills/sup_int.lua`, `Export/Skills/sup_int.txt`, `ImportTab.lua`, `TradeQueryRequests.lua`, the
`runtime/*.dll` set, changelogs. That 4-path `git diff --name-status HEAD origin/dev --` is the whole
per-patch check — cheaper than reading their changelog, and it answers the "RE-DIFF each patch" obligation
below directly.

**2026-11-12 sweep (clone fast-forwarded to `601768bd1`):** uniques changed in 11 files → re-parsed.
PoB caught up to 0.5.5: range drift vs crawl 16 → 5. Drop sources 49 → 51 (Blessed Bonds, The Road
Warrior, Merit of Service now "No longer obtainable"; none of the three has a site page, so zero UI
effect). StatDescriber gained a `{0:-d}` token (renders negative ranges `-(a-b)`); our
`stat-render.ts` renderToken treats `-` as unsigned, so a negative range would print `(-5–-3)`.
✅ CLOSED 2026-11-13: 3 .csd lines use `{0:-d}` (Abyssal Wasting cold/fire/lightning res) and render
`(-15–-10)%`, correct values, same style as our ~37 negative `+d` ranges. PoB writes `-(15-10)%` for BOTH
`+d` and `-d`; NOT adopted (the UI parses `(a–b)` tokens in many places; cosmetic only).
✅ The 5 "range drift" lines were OUR PARSER, not drift (ext, 2026-11-13): `parseBlock` assumed line 2 = base
type, but PoB puts `Variant:` lines first on some (Oaksworn, Pillar of the Caged God) and variant-TAGS the base
on others (Hand of Wisdom and Action, Voll's Protector, Seeing Stars, The Surrender), shifting variant indices
so "Current" picked pre-0.2 values. Also: ROLL-outcome variants (no Current/Pre names: Voices 2/3/4 sockets,
Split Personality, Guiding Palm, timeless jewels) now merge same-shaped lines into a range / keep every
word-different alternative instead of picking the last; `Corrupted` is metadata. Range drift 5 -> 0.

**2026-12-13 sweep (clone `master` fast-forwarded 184 commits to release 0.25.0, `9a094f808`):** `pob:uniques`
output is unchanged apart from its date, even though `git diff` showed 11 uniques files moving: the 2026-11-13 parse
had been taken from `dev`, which `master` has now absorbed. So diff against the commit that produced
`data/pob-uniques.json`, not the clone's last HEAD. StatDescriber's only change makes `{0:-d}` render like `+d`
(`-(a-b)`), the style NOT adopted on 2026-11-13. PoB still has 434 uniques (no 1.0 additions yet). The reconcile now
runs against the 1.0 crawl: 247 uniques with mod diffs, **76 range-drift lines, 14 backfill candidates: untriaged**
(could be PoB lagging 1.0 or real crawl bugs).

**USE as a data source — uniques overlay/cross-check (parser + reconcile SHIPPED 2026-07-16, ext `eeb1159`).**
`dat-export/pob-uniques.ts` (npm `pob:uniques`) parses all `src/Data/Uniques/*.lua` → committed
`data/pob-uniques.json` (434 uniques: resolved Current-variant mods, implicit/explicit split, `Source:`
drop boss/area, variant history) and reconciles vs the trade-crawl `unique-mods.json` →
`data/unique-mods.reconcile.json`. Reality check killed the "backfill everything" pitch: crawl already
covers ~all traded uniques (only ~15 names lack mods, PoB fills 11; PoB knows just 1 we don't). Real
value = (a) reconcile audit — 21 clean range-drift lines surfaced real crawl bugs (Hyrri's Ire renders
"0%", Xoph's Blood 20-30 vs 50-100, per-attribute 1%↔2%); (b) 49 `Source:` drop-restriction lines =
the curated overlay [chanceability-not-derivable](chanceability-not-derivable.md) needs. Precedence stays hand-overlay > crawl > PoB;
PoB never overrides crawl display text (no stat-ids/tooltips). Reconcile normalisers (shapeOf/numsOf)
cancel cross-source noise: en-dash/hyphen, leading +, parens, "(Local)", descending "reduced" ranges,
Grants-Skill lines. Tests in `pob-uniques.test.ts`. SHIPPED: reconcile audit + magnitude-misalignment
fix + `Source:`→drop-source tooltips (all live). Backfill of the 11 untraded uniques CLOSED — NO
backfill: all 11 had zero live listings (= the retired bucket), and PoB obtainability isn't trustworthy
(no `Source:` ≠ obtainable), so surfacing them with text-only PoB mods would hurt trust — trust the live
listing count over PoB. See [pipeline-upgrades-status](pipeline-upgrades-status.md). Below is the raw format the parser handles:
`src/Data/Uniques/*.lua` — ~435 uniques, one file per item class, format `return { [[block]], ... }`.
Each block: line1 name, line2 base type, then metadata lines (`Source:`/`League:`/`Variant:`/`Requires
Level N`/`Implicits: N`/`Sockets:`) then mod lines as display text with inline `(min-max)` ranges,
prefixed by `{tags:...}` and `{variant:N}`. Implicit vs explicit split via the `Implicits: N` count.
Trivially Node-parseable (strip `return {`, split on `]],[[`) — no Lua runtime. Gives canonical
DESIGN ranges + authoritative implicit/explicit split + base linkage, and catches unlisted uniques.
Recommended: use as overlay/backfill/cross-check on our trade-crawl (keep crawl as the live/freshness
signal); reconcile per patch. Caveats: `Special/Generated.lua` items are code-generated (skip/special-
case); must resolve `Variant: Current`. exile2exile already does exactly this (`poe2:sync-pob-uniques`,
daily). Fits our [game-data-first](game-data-first.md) rule. See [uniques-feature](uniques-feature.md), [unique-crawl-pipeline](unique-crawl-pipeline.md).

**✅ SUPERSEDED 2026-11-13: the dat HAS it** — `QuestStaticRewards` `#7` = weapon-set points, `#1` = passive points
(24 + 24 summed on /quests/bonuses, [quest-permanent-bonuses](quest-permanent-bonuses.md)). Historical note: **weapon-set + passive-point budget.** `src/Data/QuestRewards.lua`
hand-maintains 12× `"+2 Weapon Set Passive Skill Points"` → summed to `maxWeaponSets = 24` (Build.lua),
plus the normal quest passive-point budget per act. This is the weapon-set point number MISSING from
GGG's tree export (the unnamed QuestStaticRewards column). Either hardcode 24 or mirror the small quest
table (gives act progression + required-level estimate). See [skilltree-feature](skilltree-feature.md).

**ALREADY USED — stat-descriptor handler checklist.** `src/Modules/StatDescriber.lua` `applySpecial`
(+ `Data/StatDescriptions/*.lua`) is the canonical enumeration of GGG descriptor functions. Diffed it
against our `stat-render.ts` `applyHandlers` (2026-07-16) → found + fixed a ÷10000 ordering bug and 6
unhandled functions; applyHandlers is now a faithful mirror (shipped, ext `04d72d4`). RE-DIFF each
patch to catch new functions. Index/hash handlers (passive_hash, affliction_reward_type, …) need
lookup tables we don't wire — left as display no-ops.

**Do NOT copy (we're better):** PoB is TEXT-first — bakes English mod strings with inline ranges and
*infers* implicit/explicit via a heuristic FSM. Our stat-id + `.csd`-template model is more principled
and authoritative. Never port `ModParser.lua` (7325-line NLP grammar; exists only for their damage
calc). Reusable tooltip bits if wanted: mod ordering (enchant→rune→implicit→explicit), color palette
in `Data/Global.lua`, `StatColor(value, base)` "green if better than base".

**Passive tree:** their tree data is GGG's export + render metadata (we use poe2-toolkit tree-core
instead — see [skilltree-feature](skilltree-feature.md)). Worth learning from when hardening our allocator:
`src/Classes/PassiveSpec.lua` pathing = multi-source BFS labelling the whole graph, cost counts NEW
nodes only, weapon sets modelled as parallel graphs via one `CanPathThroughAllocMode` predicate,
`depends` set for cascade-dealloc, `unlockConstraint` honored in traversal. Relates to.

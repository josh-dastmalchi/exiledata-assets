---
description: "Never conclude PoE2 game data lacks something after one search — the user has been right every time it exists; exhaust loose files, alt paths, all ModDomains, and CHECK config.json's column subset first"
type: feedback
updated: 2026-07-30
---

# Don't declare data absent

**The binding rule lives in [`exiledata-assets/AGENTS.md`](../../AGENTS.md) ("Working style"). This is the rationale.**

Do not tell the user "the game data doesn't have X" after a single search. It has been wrong
**five times**, each time the user correctly insisting the data was there:

- **Desecrated mods** — I matched an `AbyssModGen` name prefix and found ~6; the real pool is
  **ModDomain 28** (198 entity-tagged mods). Wrong search key, not absent data.
- **Gem level requirements** — I said "not in the data" because the config column allow-list +
  PoE1/PoE2 schema split rejected `PlayerLevelReq`. The PoE2 column name is **`ActorLevel`**.
- **Tooltip art + skill videos** — I only searched the **bundle index**. Posters are at a
  `textures/interface/2d/` path I hadn't probed; videos are **loose `.bk2` files on disk** at
  `Art/Videos/SkillTutorials/`, never in the bundle index at all.

- **Spirit reservation** (2026-07-28) — declared "GENUINELY ABSENT" in a documented verdict after
  sweeps of all 27k Stats, every `Minion*` table and the mod pool. It is **not stored anywhere; it is
  DERIVED** from `ExperienceMultiplier` (`floor(50*(exp/100)^0.75)`). Every sweep asked "which column
  HOLDS this number" and none asked "is this number a function of another".
- **Spectre-ability** (2026-07-28) — no table, tag or enum gates it, and I nearly said so. It is
  `corpse_usable` in the **`.ot` object templates**, a data source outside the dat entirely.
- **The whole campaign graph** (2026-07-30) — a probe reported `Connections: []`, `LoadingScreens: []`,
  `HasWaypoint: false` on **all 444 `WorldAreas` rows**, which reads exactly like "PoE2 has no campaign
  graph." The cause: **`config.json` extracts a COLUMN SUBSET** (9 of 31 named columns), so every
  unlisted column is `undefined` and `(w.Connections ?? []).length` is 0 for every row. Widen the
  columns and 105 areas have connections. **A subset-extracted table cannot be probed for absence at
  all** until you check the config — and a resolver that depends on such columns should ASSERT them
  (`resolve-areas.ts` does) rather than emit a plausible-looking hollow dataset. See
  [campaign-quests-feature](campaign-quests-feature.md).

**Why:** absence in my first search almost always means I searched the wrong place/key, or asked the
wrong shape of question, not that the data is missing. The user is the domain expert on this game.

**How to apply:** before concluding absent, check (1) **loose files on disk**, not just the bundle
index; (2) **alternate texture/asset paths**; (3) **all `ModDomains`** (map=6, jewel=11,
desecrated=28, tablets=`tincture`, raw 36 from 1.0 and 34 before; 1.0 also added 29, 30 and 40); (4) **PoE2 vs PoE1 schema column names** (`validFor:2`); (5) the **`.ot`
object templates** — per-entity properties that exist in no table; (6) whether the value is
**DERIVED rather than stored** — take a trusted third-party's numbers, correlate them against every
numeric field, and test closed forms. Also (7) **skill/mod description text names its own gates** and
cites real columns (`[MonsterCategory|Beast]`), so read the strings before inferring a heuristic. And
(8) **whether `config.json` even extracts the column** — an unlisted column reads `undefined`, which is
silently indistinguishable from an empty array or `false` in every probe.

**The stopping condition is not "I searched" — it's "I can explain the mechanism."** A negative that
can't say where the game WOULD have put the value isn't finished. See [exiledata-extraction-tooling](exiledata-extraction-tooling.md),
[monster-data-investigation](monster-data-investigation.md), [game-data-first](game-data-first.md).

---
description: "The gem tooltip rebuild — SHIPPED, residuals reviewed and closed. Kept for the CSD architecture findings (subdir statset overrides, table_only shadowing, per-section templates), the two data-source corrections (requirements, crit), and the ng-serve freeze trap. DESIGN SPEC lives in-repo: exiledata-ui/docs/gem-tooltip/GEM-TOOLTIP-DESIGN.md."
type: project
updated: 2026-09-05
---

# Gem tooltip stat coverage

Rebuilt over 2026-07-13/14/21 and **shipped**; the tooltip is one self-contained panel (not `ItemFrame`)
matching the in-game gem hover. **The durable design source of truth is in the repo, not here:**
`exiledata-ui/docs/gem-tooltip/GEM-TOOLTIP-DESIGN.md` (it also holds `current-*.png` renders). Read it
before touching the visuals.

## ⭐ CSD architecture — the findings that made stats render at all

- **`specific_skill_stat_descriptions/` uses TWO shapes**: a flat `<skill>.csd`, OR a `<skill>/statset_<N>.csd`
  **SUBDIRECTORY** where N is the section index (Herald: statset_0 = Buff, statset_1 = Bolt). The resolver
  originally read only the 376 flat files and missed **75 subdir skills** — that was the empty Herald Buff
  tab. Reading both took overrides 363 → 438.
- **Per-SECTION templates matter**, because the same stat id is worded differently per section (Stormblast:
  "Impact radius is X" vs "Explosion radius is X"). `resolve-stat-descriptions.ts` emits `bySkillSection`
  (skillId → statset index → blocks, un-merged) and `resolve.ts` overlays the section's OWNING skill.
  Per-section quality ("Additional Effects From Quality") is attributed the same way.
- ⚠️ **`table_only` SHADOWING** — a `table_only` line parses to an empty `fmt` (its label lands in
  handlers) and often sits FIRST in a block with a matching range gate, so the renderer picked it and
  emitted `""`, **silently dropping the stat's real display line**. Empty-fmt lines are now dropped from
  ALL blocks. This had hidden many skill lines (Arc's Lightning-Infused lines, Detonate Dead's corpse
  damage).
- **The main `stat_descriptions.csd` stays FIRST** in the merge so first-wins keeps gear/implicit text
  byte-identical; the skill/gem CSDs only add ids the main file never defined.
- **Crossbow ammo gems** pair to their fired skill by stripping `_ammo` from the skill id, so all 16
  "Load X" gems show the bolt's sections. ⚠️ Their active-skill NAME is "Load <X>", which sorted them under
  L — copy-catalog uses the GEM base name for any `skillId.endsWith('_ammo')` in both the list row and the
  tooltip title.
- **ImplicitStats render as effect lines** (value 1), surfacing things the game hides —
  `global_always_hit` → "Hits can't be Evaded", `never_shock` → "Cannot Shock". The user WANTS these.
  Display-control markers (`display_*`, `quality_display_*_is_gem`) are filtered out as noise.

## ⚠️ Two data-source corrections, both instances of [dont-declare-data-absent](dont-declare-data-absent.md)

- **Gem requirements are NOT `GrantedEffectsPerLevel.ActorLevel`** (that is the skill's balance level —
  it climbs to 288 at gem 40). Real source is **`ItemExperiencePerLevel.Level`** keyed by
  (`SkillGems.ItemExperienceType`, gem level); skill gems share type 0. Only 20 rows per type, so
  **requirements CAP at gem 20**. `reqLevelAt(gl) = max(SkillGems.MinLevelReq, ItemExperiencePerLevel.Level)`.
  The attribute formula `round((1.7·level+4)·pct)` was already right — it just needed the right level.
- **Spell crit lives in `GrantedEffectStatSetsPerLevel.SpellCritChance` / `AttackCritChance`** (i32, ×100,
  constant across levels) — two columns we had never extracted. My first pass concluded "weapon-derived,
  omit" because I checked the stat arrays and the already-extracted columns but **not the full schema,
  which lists every AVAILABLE column.** Spells have their own base crit and don't need a weapon.

## Parked deliberately — do not "fix" these

- **Explosion raw-vs-computed values are DATA-FAITHFUL, not a bug.** The Explosion tab shows "Converts 40%"
  / "0.8m" where the game shows "100%" / "1.6m" — those ARE the correct per-statset dat values (the Impact
  set separately carries 60% / 0.8m). The game AGGREGATES via a display formula that is not in the dat.
  Faking it would mean inventing unverifiable numbers.
- ⚠️ **The display-CONTEXT template layer was never built, and the naive fix is a trap.** `table_only` and
  `gem_quality` are context markers ("show in the stat table / quality display, not in mod text"); we strip
  them globally, which is why Arctic's quality renders "Gains a Stage every 0 seconds" (the frequency
  partner of a 2-stat block is absent). **I tried skipping partial multi-stat lines and it removed
  THOUSANDS of legitimate lines** ("Guard duration is 4 seconds", Presence/per-level lines) — multi-stat
  zero-default rendering is entangled with real output. Reverted. Only a proper context layer fixes it.
- **Unwired chrome art** (`hoverframegem`, `gemhoverbuttonvideo` ▶, alt dividers) — vendored but
  unreferenced, cosmetic, and `hoverframegem` was superseded on purpose by the teal→gold CSS gradient.

## Tooling

`exiledata-ui/scripts/screenshot.mjs` drives system Edge via playwright-core (no browser download).
⚠️ Use `--spa` for gem pages — their `@defer (hydrate never)` block renders blank on a dev deep-link, so it
has to client-navigate. `extract-hover-images.ts` regenerates the whole hover art set in one run.

⭐ **The dev-loop trap worth remembering: a strict-type `.ts` error FREEZES `ng serve`'s JS rebuild while
template HMR keeps hot-swapping.** So template edits appear and `.ts` changes silently do not. If that
happens run `tsc --noEmit` (which checks `.ts` but NOT templates) and restart the server.
See [exiledata-ui-dev-server](exiledata-ui-dev-server.md) for the other staleness trap on that server.

Related: [skills-page-revamp](skills-page-revamp.md), [exiledata-extraction-tooling](exiledata-extraction-tooling.md), [ingame-item-frame](ingame-item-frame.md).

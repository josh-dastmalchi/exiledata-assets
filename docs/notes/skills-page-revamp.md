---
description: "SHIPPED 2026-07-13 (not planning, despite the name): /skills + /spirit + /supports dense tables and the /skills/:skillId hub, built on a two-entity model (Skill keyed by skillId, Support) that replaced four synthetic gem views. Granted Skills was RETIRED into it. Carries the Angular hydration trap."
type: project
updated: 2026-09-05
---

# Skills page revamp

Shipped 2026-07-13 (ui `cc6dd6c`, ext `8e82f0b`); spec `exiledata-extraction/SKILLS-DESIGN.md`.

**The model, which is the durable part.** Gems had been four synthetic views in the generic item browser
(`items/skill-gems|spirit-gems|support-gems|lineage-supports`, split by `gem.reservation` + `gem.lineage`);
the user called that separation incorrect. It was replaced by **two entities**:

- **Skill, keyed by `skillId`** — unifies active + spirit across ALL sources (uncut gem, unique item,
  ascendancy). ⭐ Behaviour (active vs spirit-reserving) is a **facet, never a route or a section**, because
  the same skill can reserve Spirit as a gem and 0 when item- or ascendancy-granted.
- **Support** — regular and lineage together; **lineage is a source facet**, not a peer section.

Shipped surfaces: `/skills` (active), `/spirit`, `/supports` as dense sortable tables with a switcher;
`/skills/:skillId` as the hub (gem tooltip + Sources + curated Recommended supports + all-applicable).
`/supports/:slug` reuses `app-gem-detail`. **The Granted Skills page was RETIRED into this** (ui `19a6ecd`):
`features/granted-skills/*` deleted, `/granted-skills[/*]` → `/skills`, sources now live on each hub. Its
extraction inputs (`granted-skills.json`, `ascendancy-skills.json`) STAY — `buildSkills` and the item-detail
"Grants Skill" backfill still read them ([granted-skills-followup](granted-skills-followup.md)).

⚠️ **Gemless skills still render a full tooltip** (ui `b1ba0c5`): item/ascendancy-exclusive skills
(`cuttable:false`) have a full gem RECORD, so copy-catalog emits a `gems/<slug>.json` per exclusive skill —
scoped to `exclusiveMeta` so the ~90 internal/DNT/monster non-cuttable gems don't leak pages.

### ⭐ The Angular hydration trap (still live, still bites)

A bare data-derived `@if` (true on the server) wrapping projected content inside `browse-shell`'s
`<ng-content>` got torn out on client hydration — content "appears then disappears". **Fix: render
unconditionally and toggle with a `[hidden]` binding**, which is structurally stable. Bare `@for` and
`@if/@else` chains hydrated fine; only the bare `@if` broke. Note this environment has no headless browser
for observing hydration directly — verify the markup and ask the user. (Same `[hidden]`-over-`@if` rule the
nav needs for a different reason: [nav-seo-crawlability](nav-seo-crawlability.md).)

Recommendation data and its two closed decisions: [gem-recommendation-data](gem-recommendation-data.md).
Related: [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md), [ingame-item-frame](ingame-item-frame.md), [gem-tooltip-stat-coverage](gem-tooltip-stat-coverage.md).

---
description: "Homepage patch-panel summary cards + grouped lists with icons SHIPPED 2026-12-10 (vaal.tools-inspired); the user's wording decisions and the data sources. Nothing else from the homepage pass is recorded as open."
type: project
updated: 2026-12-11
---

# Homepage patch cards

Shipped 2026-12-10 (exiledata-ui d935c76): a row of summary cards opening BOTH homepage patch panels
(upcoming 1.0 panel + the since-major league roll-up), via one shared `features/home/patch-cards.ts`.
Built after comparing the homepage with vaal.tools (competitor; its homepage is a release block of
image cards over a 7,000px wall of collapsible link lists).

Cards: Patch Notes (numeral "1.0.0", "published Dec 7") · New Ascendancies (portraits, names joined
" · ") · Updated Ascendancies (portraits) · Skills (New + Updated titles) · Supports (own card, pictures
of the NEW ones) · Uniques (New + Updated) · Acts 5 & 6 ("V · VI", "24 areas · 18 unique bosses").

**User's wording decisions (don't re-propose the rejected ones):**
- "Updated", never "Changed". Multiple counts are stacked full-size TITLES, not small bullet lines.
- NO patch-note change count, NO "most changed: X", NO "2 New Classes" grouping, NO skill-source
  breakdown (gems / ascendancy / unique), NO quest count on the campaign card.
- Don't copy vaal.tools' wording ("Official notes", "Updated nodes and skills" were removed for that).

**Data:** copy-catalog's patch-cards block (after the patch-notes block, because it reads the notes'
entity links) builds `cards` + collapsed "Updated" lists into upcoming.json / since-major.json. Updated =
distinct entities the version's notes LINK, joined by name with the reveal lists. Ascendancies match
the notes' per-ascendancy section HEADINGS (squashed: notes "Witch Hunter" = game "Witchhunter").
The 0.5.5 roll-up gets no cards (event league, notes name nothing); it gets the full set once 1.0.0
is extracted.

**Lists (built 2026-12-10, after the cards):** user said we needn't copy vaal's breakdown. Shared
`features/home/patch-list.ts`; copy-catalog `decorate()` adds `art` (only when it exists; no
placeholder, by user request) + `group`. Updated Skills by GGG's "<Family> Skill Changes" headings;
supports by attribute/Lineage; uniques by nav category with armour split by slot. Ascendancies and New
Skills stay FLAT on purpose: by-class was 8 headings over 19 entries; new skills by ascendancy would be
the source breakdown the user vetoed. Rule: group only if >=12 entries and groups average >=4.
Cost: homepage 203 -> 437 KB raw, 37 -> 49 KB gz (598 icon tags).

**Why:** the panel was a wall of amber text links; cards show the patch's shape at a glance.
**How to apply:** next session = "the rest of the homepage updates". Remaining from the vaal comparison:
group the long lists by category (vaal groups skills by weapon family) and put icons on each link
(wait for the 1.0 extraction: only 10/44 new skills and 2/7 new supports have art today). Known cost:
homepage HTML 112 KB -> 203 KB (23 -> 37 KB gz), almost all the ~530 names in the collapsed Updated
lists; capping them is the lever if size matters.
Update 2026-12-11: both remaining items SHIPPED 2026-12-10 (ui `72d67f0`, the "Lists" paragraph above). Icons show only
where art exists, so the missing ones arrive with the 1.0 extraction; the 0.5.5 roll-up's cards likewise wait for 1.0.0
to be extracted. No other homepage item is recorded as open.

Related: [home-since-major-rollup](home-since-major-rollup.md), [reveals-feature](reveals-feature.md), [patch-notes-feature](patch-notes-feature.md), [no-site-disclaimers](no-site-disclaimers.md).

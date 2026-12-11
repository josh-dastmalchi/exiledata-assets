---
description: "2026-12-10 started: forecast which ascendancies/skills will be strong in 1.0 from the patch notes + the Forbidden Rites meta. Scope, data source and decisions."
type: project
updated: 2026-12-11
---

# 1.0 meta forecast

Goal (user, 2026-12-10): a META perspective. Read the major-release patch notes to predict which
ascendancies/skills are most likely to be good. **Scope: only Forbidden Rites → 1.0** (Forbidden Rites
is the league ending as 1.0 launches 2026-12-11). No cross-major backtest wanted.

Method agreed: prior (the end-of-league meta) + the patch's effect on each build's core components
(skill, usual supports, ascendancy notables, keystones, uniques). Signals: direct buffs/nerfs, GGG nerf
clusters, top builds that ESCAPED nerfs, indirect hits (shared supports/uniques, tree pathing cost via
.psg), and peer comparison for brand-new content. Output = ranked list with the CHANGES THAT DRIVE each
rank shown; no confidence numbers, no disclaimers ([no-site-disclaimers](no-site-disclaimers.md)).

Data source:
- poe.ninja blocks ALL automated access (403 / Cloudflare challenge, even its docs); builds API is
  closed. Don't scrape around it.
- The user captures **HAR files** from the poe.ninja builds Time Machine in their browser; I decode them
  (may be protobuf). HARs carry the user's cookies: keep them OUT of the repos.
- Prior = Forbidden Rites at league end (the HARs carry no Time Machine param, so they're the CURRENT
  snapshot: 85,356 non-Gemling characters, Martial Artist 13,464 top). Week 13 (user screenshot: Gemling Legionnaire 31%, Martial Artist 11%,
  Disciple 7%, Oracle 7%, Spirit Walker 7%, Deadeye 6%, Infernalist 6%). Week 1 vs week 13 had the same
  top 6, so the in-league meta is stable.
- poe.ninja "Main skills" mixes in curses/heralds (Elemental Weakness, Herald of Ice/Thunder): filter
  by our extracted gem tags to get the real damage skill.
- **HAR format (decoded 2026-12-10).** The user uses Firefox; "Save All As HAR" gave 0 bytes, so they
  save one request at a time. Endpoint: `/api/protected/poe2/builds/<snapshotHash>/search?class=X&overview=forbidden-rites`
  (`class=!X` = exclude X), body is base64 protobuf. Root.1: `1`=total chars, repeated `2`=dimension
  `{1:id, 2:dictType, 3:[{1:index, 2:count}]}` (index or count 0 = omitted), repeated `6`=dictionary refs
  `{1:type, 2..:hash}`. Dimensions: class, weaponmode, items, skills, traits, keypassives, anointed,
  allskills, spiritgems. **Class index = alphabetical ascendancy+base-class name (31, verified on 7 anchors).**
  Gem/keypassive/item NAMES live in separate hash-addressed dictionary responses (browser-cached, so
  not in the first HARs). Decoder scripts were in the session scratchpad: rewrite them if it's gone.
- GGG's ladder API (`service:leagues:ladder`, confidential OAuth client) gives ascendancy share only,
  no skills, and no history. Not pursued.

**Status 2026-12-10:** 14 ascendancies captured (87.5% of 124,083 chars; missing Titan, Acolyte,
Ritualist, Witchhunter, Pathfinder, Chronomancer, Smith, Warbringer, Invoker). Dictionaries are a custom
`NDIC` format (header, block table of (strOffset, firstIndex), varint lengths, concatenated UTF-8),
decoded and self-checked. First notes-only forecast delivered. **Open for launch day:** ~all "Rebalanced
Unique item: X" lines carry NO numbers (Cadiro's Gambit, Brass Dome, Adonia's Ego, Headhunter, Sacred
Flame, Alpha's Howl, The Taming...) and the tree JSON ships "shortly before release": both resolve from
the 1.0 data diff, not the notes.
Update 2026-12-11: the tree half is in. GGG's 1.0.0 tree export was vendored 2026-12-10 (assets `06a09cb`,
ext `51d4101`; `data/skilltree.json` reports 1.0.0). The unique numbers still wait on the 1.0 dat
extraction: the dat datasets (`base-items.json`, `monsters.json`, ...) still carry provenance 0.5.5h.

**Matcher lessons (v2, user caught v1 missing Spirit Walker's Loyalty-stacking fix):** include SUPPORT gems
(poe.ninja `allskills` dim: the biggest misses were supports, many "Can no longer be obtained"); strip
"Companion: "/"Spectre: " prefixes; notes often quote STAT TEXT, not the gem name, so match against
`base-items.json` `gem.skillStats[].baseLines` + `skilltree.json` node stats. The engine flag (>=3x the
all-character rate) can't flag Gemling: at 31% of all chars its max lift is ~3.2, so review it separately.
Even v2 can't see WHY an engine works (e.g. Loyalty stacking = near-immortality): that needs the user.

**Engine step (2026-12-10):** Mobalytics also 403s direct fetches; WebSearch EXCERPTS are readable. Works when
the query NAMES the data-flagged components ("<ascendancy> build guide <top engine pieces> how it works");
unhinted queries only return the engine family. Result: `engines.md` in the session scratchpad, a line per
ascendancy with source links. Thin for Disciple, Deadeye, Abyssal Lich: the user offered to paste full guides.
Best example of the join paying off: Shaman's Sacred Flow (+Spirit per EMPTY charm slot) x 1.0's max charm
slots 3 -> 6.

**PoB codes beat pasted guides.** A Mobalytics paste loses gems/items/tree and can hide the engine: the
Phylaris Shield Wall page read as chaos ignite (called a 1.0 riser), but its decoded PoB showed a Nebuloch
guaranteed-crit engine that 1.0 reworks (call flipped to down). Decode = URL-safe base64 -> zlib inflate ->
XML (PathOfBuilding2: `<Build>`, `<Skill><Gem nameSpec>`, `<Item>` text, `<Spec nodes=>` ids that join
`skilltree.json` ids). Unique-item note DETAILS are child entries (depth>0) under "Reworked/Rebalanced
Unique item: X", so name search alone misses them. Check PoB's PlayerStat config (charges etc.) before
trusting its DPS split. Guide PoBs are often LEVELING-only (several `<Spec title>`/`<SkillSet>`/`<ItemSet>`
stages, no ascendancy, placeholder rares): list the stages first and read the last one. Real endgame
characters (poe.ninja character pages) beat guide PoBs.

**Why:** the user wants to know what'll be strong at 1.0 launch.
**How to apply:** pick up from the user's HARs; the 1.0 notes are already in via `npm run notes`
([patch-notes-moved-to-poe2-site](patch-notes-moved-to-poe2-site.md)).

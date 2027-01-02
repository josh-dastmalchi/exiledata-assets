---
description: "Granted Skills. Since 1.0 base skills come from TWO places: ItemInherentSkills (casters, amulets) and class defaults shown by a display implicit (shields, bucklers, spears, swords, traps; `display-skills.ts`, proved against CharacterMeleeSkills). Mod-granted from dat ModGrantedSkills. The standalone /granted-skills page was retired 2026-07-13; sources show on /skills/:skillId hubs"
type: project
updated: 2026-12-24
---

# Granted skills follow-up

## 2026-12-24: base skills since 1.0 come from TWO places (Raise Shield / Parry restored, ext `200fed0`, ui `fb8be2d`)

1.0 cut `ItemInherentSkills` from 253 rows to 58: every shield and buckler row went (149 + 52). Caster weapons and
amulets still use it. The rest are now **class defaults**:
- **`CharacterMeleeSkills`** (44 rows: main-hand class, off-hand class, SkillGems) is the real edge: any + Tower/Crest
  Shield = Raise Shield, any + Buckler/Targe = Parry, trap = Shrapnel Trap, spear = Spear Throw, sword in both hands = Parry.
- Each base also carries a **stat-less display implicit** that names it (`ShieldImplicitDisplayRaiseShield1`,
  `BucklerImplicitDisplayParry1`, `SpearImplicitDisplaySpearThrow1`, ...). It renders no text and has no link to the
  skill anywhere (Mods columns, ModGrantedSkills, `.it` templates all checked).
- The implicit is per BASE, so it catches what the class table can't: one Runemastered tower shield Parries, and one
  Runemastered Targe has Raise Shield.

So `dat-export/display-skills.ts` maps implicit id to skill by hand (7 entries) and `resolve.ts` reads that map.
**`resolve-granted-skills.ts` proves the map against `CharacterMeleeSkills` on every live run and exits 1** on an unknown
display implicit, a changed class skill, or a class skill no base shows. If it fails after a patch, fix the map.
- ⚠️ The check is NOT in `resolve.ts` on purpose: the changelog re-resolves every archived patch with `resolve.ts`, the
  old snapshots lack `CharacterMeleeSkills`, and this machine has no depot archive to top them up from.
- Checked against 1.0.1 trade listings: all Tower/Crest Shields show Raise Shield, all Targes/Bucklers Parry, spears
  Spear Throw. Trade shows nothing for a one hand sword, because its Parry is off-hand only (`offHand: true`, the game's
  "Grants Skill if in off hand"). No trap uniques in the crawl, so traps rest on the class table + implicit alone.
- 1.0 really did change Targes from Raise Shield to Parry (patch notes agree); the changelog shows those 45 now instead
  of 200 false losses.
- Four skills are named Parry (`parry`, `parry_sword`, `parry_sword_twohand`, `parry_dagger`), each with its own
  `/skills/<id>` page; site search adds the item class to tell them apart.
- The changelog's re-resolve can be run 4 patches at a time (`catalog-reresolve.ts <v>` per patch; all 36 took 72s).
  Not built into `catalog-changelog.ts`, which still runs them one by one.
- Known gap: a skill granted only by bases has an EMPTY "Source" list on its hub page (Chaos Bolt too, since July).

## 2026-08-13 — the "Grants Skill: X" lines were never LINKED on item pages. Fixed.

The user spotted it on two uniques (Twisted Empyrean, Atziri's Contempt). **It was not those two:
NO granted line on ANY item page had a link — 50 of them.** `app-item-mods` had no linking path at
all, while `/passives` had linked granted skills for ages via `StatText`.

⚠️ **THE TRAP, and it is the whole lesson: the obvious fix is wrong and would have LOOKED right.**
The natural move is to reuse the passive tree's name→id map at
`public/data/skilltree/granted-skills.json`, since the passives pages already link with it. **That
map is PASSIVE-granted only — 53 entries, containing NEITHER Shattering Spite NOR Starborn
Onslaught.** Wiring it into item pages compiles, ships, and links nothing while appearing fixed.
**The skill-centric `skills[]` array in `data/granted-skills.json` is the only source naming
ITEM-granted skills.**

Fix: resolve ids at generation time in `copy-catalog.mjs` (`grantedSkillIdByName`, built from
`skills[]`) and bake them onto the item's mod record as `granted.skillIds`; `item-mods.ts` splits
`Grants Skill: <name>` and links the name. A name with no hub page stays PLAIN TEXT rather than
linking to a 404. Closed a TODO that had sat in `catalog.models.ts` waiting for skill routing.

**Verified in the built artifact, not the source: 50 linked, 0 still plain.** Counting rendered
`href="/skills/..."` in `dist/` is what actually proves this one — the data was correct the whole
time, so checking the data proved nothing. **When a report says "X doesn't link", check the RENDER
first, not the dataset.**

---

**Granted Skills** = a Skills-section sub-area (sidebar group "Granted Skills" with pages **Items** +
**Ascendancies**) listing skills you get from gear/ascendancies rather than gem sockets.
Update 2026-12-11: that PAGE was RETIRED 2026-07-13 (ui `19a6ecd`): `features/granted-skills/*` deleted,
`/granted-skills[/*]` redirected to `/skills`. Item and ascendancy sources now show on each skill's hub
(`/skills/:skillId`). The extraction inputs (`granted-skills.json`, `ascendancy-skills.json`) stay, read by
copy-catalog for the hub sources and the item-detail "Grants Skill" backfill. Read the page sections below as history.

**Items page — BUILT (2026-07-11).** Skill-centric: one card per granted skill (name, art,
description, `exclusive` badge = "Item only" vs "Also a gem", source item(s), link to its gem page
when a cuttable form exists). Route `/granted-skills/items` (+ `/granted-skills/ascendancies`
placeholder). Data flow:
- **Edge source = trade `item.grantedSkills[]`** (`{name:"Grants Skill", values:[["Level N X", q]]}`).
  The client dat has NO item→skill edge (same server-side reason unique mods come from trade). Captured
  roster-wide from the archived crawl, offline: `npm run derive:grants` (`resolve-unique-mods.ts
  derive-grants`, also a step of `npm run crawl:post`) → `.cache/granted-skills/*` (SEPARATE from the mod
  cache). It used to be its own ~1.8h network crawl (`crawl:grants`, removed).
- **`resolve-granted-skills.ts`** (`npm run resolve:granted-skills`) joins those labels to the dat gem
  catalog (`base-items.json`) → `data/granted-skills.json` = `{skills[], byUnique}`. `exclusive` =
  no cuttable gem form for that skillId. Corrections in `granted-skills.overlay.json` (`edges: {"<name>|
  <baseType>": {add?,remove?}}`).
- **Base-inherent skills are dropped via the "Level N" prefix**: spears→Spear Throw, shields→Raise
  Shield, wands/staves→Power Siphon/Chaos Bolt, talismans (complex) render WITHOUT a level; real unique
  grants render WITH one. `hasLevel` filter keeps only leveled grants. (User: ignore base-item skills
  for now; **capture normal-item base skills LATER as a separate feature** — wands/staves esp.)
- **copy-catalog**: emits `public/data/granted-skills/items.json` (art prefers `heroImageFor(skillId)`;
  `gemSlug` from a skillId→gem-page map built during gem-slice emit) + **backfills** `granted.fixed`
  ("Grants Skill: X") onto unique detail pages via `byUnique` (fixes Atziri's Contempt→Shattering
  Spite, The Coming Calamity→3 Heralds, which the mod crawl couldn't see). Nav group added to the
  `skills` section's itemsNav; page renders in `<app-browse-shell sectionHint="skills">`. Sidebar
  highlight for `link`-based entries via `routerLinkActive` (added to item-sidebar).
- UI: `src/app/features/granted-skills/{granted-skills.models.ts, .service.ts (fromTransfer),
  granted-skills-page.ts/html}`. Follows [dataset-backed-page-recipe](dataset-backed-page-recipe.md).

**Ascendancies page — BUILT (2026-07-11), UNPUSHED.** The edge IS in the dat. Pipeline:
- Widened `dat-export/config.json`: **PassiveSkills** += GrantedSkill, Ascendancy, VisibleForAscendancy,
  Characters, IsAscendancyStartingNode, PassiveSkillGraphId, Stats, Stat1Value..Stat5Value,
  PassiveSkillBuffs, **Icon_DDSFile**; added **Characters** (Id,Name,BaseClass,BaseStr/Dex/Int) +
  **Ascendancy** (Id,Name,Character,ClassNo,FlavourText) tables. Schema **validFor=2** is the PoE2 layout.
- **`resolve-ascendancies.ts`** (`npm run resolve:ascendancies`) → `data/ascendancy-skills.json`
  `{classes:[{class,ascendancies:[{id,name,flavourText,grants:[{node,skillId,skillName,exclusive,art,
  description,descriptionSegments,tags}]}]}]}`. Join: `PassiveSkills{Ascendancy!=null,
  GrantedSkill!=null}.GrantedSkill → SkillGems row → GemEffects → GrantedEffects.ActiveSkill →
  ActiveSkills`; joins base-items by skillId for desc/exclusivity; 4 meta-skills not in base-items
  (cast_fire_spell_on_hit, hollow_form, mirage_deadeye, meta_deadeye_marks) fall back to ActiveSkills.
  **Do NOT filter by IsNotable** — Pathfinder concoctions are notable=false. Drops `[DNT-UNUSED]`
  ascendancies. **Node-centric** ("Command: {0}" → "Command"; several nodes can grant the same skill).
- **Art = the passive NODE icon** (`PassiveSkills.Icon_DDSFile`), NOT the gem (granted-skill gems are
  BlankGem placeholders). Normalised like gem heroImage (drop `Art/`+`.dds`, **lowercase** — the
  self-hosted `2dart/skillicons/passives/<ascslug>/<icon>.webp` tree is all-lowercase, already in the
  assets repo). All 55 icons resolved.
- **copy-catalog** emits `granted-skills/ascendancies.json` + wires the sidebar count. UI reuses the
  granted-skills page (`page()==='ascendancies'`): `granted-skills.service.loadAscendancies()`, cards
  grouped class → ascendancy. Result: **55 nodes / 21 ascendancies / 8 classes** (PoB tree.json = 54, ✓).

**Commits (all UNPUSHED, on main):** ext `f11aa02` (asc pipeline) + `aa6ea0f` (full-crawl granted-skills
data); ui `1bd4d10` (asc page) + `dd9e35b` (full-crawl data). Items page now **39 skills / 34 uniques**
(full crawl of 497, 60 granting). **Push deploys to prod (git push main → CF Workers Build)** — pending
user OK.

**Art source (FIXED 2026-07-11):** item-granted skills are mostly BlankGem gems with no 2D art, so
**art = `ActiveSkills.Icon_DDSFile`** (the skill's own icon), normalised like heroImage (drop `Art/`+
`.dds`, lowercase → `2dart/skillicons/<name>.webp`, already in the assets repo, all-lowercase). Added
Icon_DDSFile to the ActiveSkills config; resolve-granted-skills builds `iconBySkillId` and prefers it
over gem art; copy-catalog items emit now `s.art || heroImageFor` (skill icon wins). All 41 skills +
all 55 ascendancy nodes have art (ascendancy still uses the **passive node** icon, which better
distinguishes same-skill nodes like Disciple's Command ×7). Also added an **ActiveSkills-by-name
fallback** to resolve() for gem-less meta-skills → **recovered Mjölner→Thundergod's Wrath +
Svalinn→Cast on Block** (now 41 skills / 36 items, 0 unresolved). Commits: ext `27bbd49`, ui `eedf5fa`.

**BASE-INHERENT SKILLS — RESOLVED 2026-07-26 (ext `58b4305`, ui `9d5ac81`).** The "no item→skill edge
in the dat" claim is true only for UNIQUES (where the missing link is unique→mods). For BASE items the
edge is first-class: **`ItemInherentSkills`** (`BaseItemType → SkillsGranted[] → SkillGems`, 253 rows,
+ `ModGrantedSkills` for mod-granted). Added to config → `base-items.json` `inherentSkills[{id,name}]`
on **250 bases** (Shields 148, Bucklers 52, Staves 17, Sceptres 16, Wands 14, Amulets 3). Verified
10/10 against live trade listings (Siphoning Wand→Power Siphon, Withered Wand→Chaos Bolt, …).

**The live bug it fixed:** `resolve-granted-skills` identified base skills by the ABSENCE of a
"Level N " prefix — but PoE2 scales a caster base's spell with item level, so those labels DO carry a
level and sailed through. **21 of 70 granted skills were a base's own spell credited to whichever
unique sat on that base** (Power Siphon→Adonia's Ego, Chaos Bolt→The Wicked Quill, …), each wrongly
flagged `exclusive: true`. Now excluded by data, matched on base name. Precise, not blanket: Earthbound
keeps its real grant Spark while losing the base's Lightning Bolt; Corpsewade keeps Decompose. Result
**49 skills / 43 items**; Mjölner/Svalinn recoveries intact.

**UI knock-on (caught by a failed build):** removing those 21 removed their `exclusiveMeta` entry and
hence their `gems/<slug>.json`, but the skill hub routes still existed → prerender died with
`Unable to handle request: '/data/gems/bone-blast.json'`. Fix = register a new **`'base'` acquisition
source** in copy-catalog from `inherentSkills`, which restores the pages and models the source
correctly (328 → 362 skills). ALSO: `npm run build` piped through `tail` reports the PIPE's exit code
and hid this failure — never pipe the build.

**MOD-GRANTED SKILLS — WIRED 2026-07-27 (uncommitted).** The *mod*→skill edge IS in the dat:
**`ModGrantedSkills`** (`Mod → SkillGems`, 65 rows on 0.5.4d = 59 unique-item mods `ModDomain 1 /
GenerationType 3` + 6 desecrated **Kulemak** prefixes `domain 28`). Only the *item*→mod half is
trade-only. Added to config.json (Mod, Skill); `resolve-granted-skills.ts` resolves each row via
`activeSkillFromGemRow` (already in gem-catalog.ts), stamps **`modIds[]`** on crawled skills and ADDS
the ones no listing carried, `sources: []`. Result **49 → 56 skills, 56/56 dat-confirmed** (+7:
Blasphemy, Coiling Bolts, Curse on Block, Gelid Palm, Pinnacle of Power, Smash to Smithereens,
Spiraling Conspiracy) — the crawl found nothing the dat doesn't know, so the two agree completely.
Two filters matter: **placeholder-check the GEM BASE name** (`[DNT] Lightless Stalker` has a clean
`ActiveSkills.DisplayedName` and sails through otherwise), and **skip dat-only skills whose
description starts with a DNT/UNUSED marker** (His Dark Horizon, Kinetic Bash — a listing proves
liveness, a dat row alone doesn't; they return automatically when GGG clears the marker). The shrink
guard fires on these intentional reductions → `resolve:granted-skills -- --allow-shrink`.

**Open follow-ups:** (1) spears/talismans base skills are in the table but the UI doesn't surface
inherent skills on base item pages yet (data is shipped, rendering deferred). Update 2026-12-11: DONE,
ui `4a71001` (2026-07-26) renders a "Grants skill" section from `inherentSkills` in `item-detail.html`. (2) ascendancy stat/buff-only nodes (no GrantedSkill, e.g. Deadeye "Gathering Winds") are
not shown — only skill-granting nodes. (3) NOTE: extraction repo also has unpushed unique-pools commits
(d90fce2/e301cda — separate feature); extraction isn't CI-deployed so pushing it just publishes to git.
Update 2026-12-11: extraction `main` is level with origin/main, so (3) is moot.

Ref (game data is source of truth; these corroborated): `C:\dev\PathOfBuilding-PoE2\src\TreeData\0_5\
tree.json`, `C:\dev\poe2-toolkit`.

See [unique-pools-and-cultivation](unique-pools-and-cultivation.md), [keyword-popups-glossary](keyword-popups-glossary.md), [dataset-backed-page-recipe](dataset-backed-page-recipe.md).

# Project notes

Durable working knowledge for the exiledata workspace: decisions, rationale, data-model quirks, shipped-feature
history, the backlog, and lessons from past sessions. Written by and for the agents (and people) who work here.
The binding rules are in [`AGENTS.md`](../../AGENTS.md); these notes are the detail and the "why" behind them.

**Before pitching or building anything, read [Pending work](pending-work.md)** (the backlog and the
do-not-re-propose list), then the notes this index points you to. Read the note itself, not just its line here:
index lines go stale.

## Keeping these notes

- One note per topic, named `<kebab-case-slug>.md`, with frontmatter `description` (one line, used to judge
  relevance), `type` (`feedback` = how to work, `project` = work/decisions, `reference` = external pointers,
  `user` = the user's preferences) and `updated` (YYYY-MM-DD).
- Add a line to this index for every new note. Update an existing note rather than duplicating it, and delete or
  correct a note that turns out to be wrong.
- Don't restate what the code, git history or another doc already records; link to it. Dates are absolute.
- Notes are point-in-time observations. Verify a named file, function or flag still exists before relying on it.
- These notes are committed to the repo: never put secrets, tokens or personal contact details in them.

## ⭐ START HERE
- [Pending work](pending-work.md) — ⭐⭐ THE canonical backlog + DO-NOT-RE-PROPOSE list and ship history; read before pitching anything. 2026-12-30: 1.0.1 Hotfixes 6-9 = notes only (data depot unchanged), no extract. 2026-12-24: 1.0 reveals retired, developer text out of patch history, 1.0.1 Hotfixes 4 and 5 = notes only. 2026-12-23: 1.0.1 Hotfix 3 extracted as `1.0.1.3` (skill text only). 2026-12-23: 1.0.1 extracted as `1.0.1` (1 URL 301'd, tree-additions proof passes again, monster templates refreshed; full unique re-crawl done). 2026-12-17: 1.0.0c Hotfixes 2-5 = notes only (data depot unchanged), no extract. 2026-12-17: 1.0.0c extracted as `1.0.0c` (Sanguar renames, 13 URLs 301'd, tree-additions proof fails on group renumbering only until GGG's 1.0.0c tree export; unique re-crawl on hold). 2026-12-15: 1.0.0b Hotfixes 1-3 = notes only (data depot unchanged), no extract. 2026-12-14: 1.0.0b client patch extracted as `1.0.0b` (a letter label outranks 1.0.0.7; first granted-skills overlay entry). 2026-12-14: 1.0.0 Hotfixes 8 and 9 = notes only (check Steam's public build via api.steamcmd.net), no extract. 2026-12-13: upstream sources refreshed, all PUSHED (ui `724357a`, ext `127d424`) (dat-schema caught up to 1.0, /temple bench-currency fix, tree-core 3.5.1). 2026-12-11: 1.0.0 game data SHIPPED (second pre-launch build); 2026-12-13: Hotfix 6/7 build extracted as `1.0.0.7` (from 1.0 the label's 4th number is GGG's hotfix number), no site-visible change; 1.0 unique crawl completed. 2026-12-12: Hotfixes 1-5 were exe-only. TODO: investigate Cloudflare's `cf` CLI
- [PoE2 1.0 launch prep](poe2-1-0-launch-prep.md) — ⭐ 1.0 shipped 2026-12-11: FOLLOW `exiledata-extraction/LEAGUE-LAUNCH.md` (the runbook); launch-day status inside
- [The two pre-launch 1.0 builds, diffed](poe2-1-0-prelaunch-build-diff.md) — 27308842 vs 27312575: where the saved diff lives, the FK-index-noise trap, AssassinCoin mods = borrowed ascendancy notables
- [Accuracy audit 2026-12-24](accuracy-audit-2026-12-24.md) — ⭐ 90 confirmed site-vs-game problems on 1.0.1.3 with cause and fix place; all fixed the same day
- [1.0.0 notes vs data](poe2-1-0-notes-vs-data.md) — 2026-12-11 reconcile: ~85% match; notes wrong on Stormblast, Corrupting Cry, Construct crossbow, Igniferis (Hotfix 5 confirms the dat)...; Hotfixes 1-5 server-side only; silent Amazon/Finality nerfs; our own gaps (inherent skills, gem renderer) fixed 2026-12-24
- [The 1.0.0 extraction](poe2-1-0-extraction.md) — six schema overrides (3 tables silently misaligned), ModDomains renumbered, the catalog-tables hang, Shield split into Tower/Targe/Crest, acts 11-13 endgame, base renames re-keyed by baseItemId, KB2n skill videos, the user's 1.0 calls (swords/daggers/traps, new domains, unverified hideout uniques), the second pre-launch build, art re-encode noise
- [Currency analytics rollup](currency-analytics-rollup.md) — `/market/history` + the outlook SHIPPED; outlook gated per currency by a leave-one-out backtest, no disclaimers
- [1.0 build theorycraft](build-theorycraft-1-0.md) — 2026-12-10: Reverie Amazon core (Azmeri + MoM-style; Meginord's is on-use, dead with Reverie), companion Knight vs Tactician banners, unique-change combos, open in-game tests
- [Tree/notes queries](tree-and-notes-queries.md) — how to answer build questions from tree-data.json, patch-notes.json, unique-mods; ⚠️ `unlockConstraint` gates notables
- [PoE2 mechanic readings](poe2-mechanic-readings.md) — wordings I misread (charm "when used", Cup Runneth Over, 1 banner per type); quote the exact trigger first
- [1.0 meta forecast](meta-forecast-1-0.md) — 2026-12-10: predict strong ascendancies/skills from the 1.0 notes + Forbidden Rites wk13 prior; poe.ninja blocks bots, so the user supplies HARs
- [Codebase review 2026-09-13](codebase-review-2026-09-13.md) — first Angular-app review; most built
- [Session lessons](session-lessons.md) — ⭐ per-session ⚠️ lessons . Recurring: ask the domain expert; an absurd tool result IS the bug; probe production before costing a finding; check the Steam build before ANY extraction
- ⚠️ If I stop the assets server on :4201, RESTART IT (dev `assetsUrl` points there; "the passive tree won't load")
- ⚠️ "Verified live" = shipped slice → requested URL → served asset; URLs come from `app.routes.ts`, never prose
- ⚠️ Build the thing and look at it: a temp page in `exiledata-ui/public/` beats reasoning about visuals ([no-artifacts](no-artifacts.md))

## Working rules / prefs
- [Hold pushes until asked](hold-pushes-until-asked.md) — don't commit/push each change while iterating; a push to ui main deploys live. Once pushed, don't watch the deploy
- [App-side upstream fixes](app-side-upstream-fixes.md) — ⭐ fix upstream gaps (GGG export, tree-core) in OUR code, list each one, re-check at every update; the live list. 2026-12-31 walk at tree-core 6.0.0 + tree-scene 6.0.0: all four tree workarounds still needed
- [Stage by file, not wholesale](stage-by-file-not-wholesale.md) — one file can hold two unrelated changes; re-verify after commit hooks reformat
- [Bash permission friction](bash-permission-friction.md) — Read/Glob/Grep not cat/ls/grep; keep Bash bare to hit the allowlist
- [Grep is blind to NUL files](grep-blind-to-nul-files.md) — ripgrep SILENTLY skips a file containing a NUL byte, so "no matches" is NOT proof of absence
- [Verify my own wiring first](verify-my-own-wiring-first.md) — when the user can't see a change, check WHERE I put it before blaming their browser or a cache
- [SEO audit 2026-12-10](seo-audit-2026-12-10.md) — 6 findings, all BUILT same day (gem canonicals, h1s, real 301s, auto breadcrumbs); GSC/Bing setup is on the user
- [Nav SEO / crawlability](nav-seo-crawlability.md) — nav panels always-rendered + CSS-hidden, never behind `@if`: Googlebot renders but never hovers
- [No site disclaimers](no-site-disclaimers.md) — no caveat/warning prose on site panels; gate unreliable data out instead of explaining it
- [Site copy never names the pipeline](site-copy-no-internals.md) — no trade/crawl/dat/extraction words in rendered text; say what the player cares about (never "Awaiting trade data")
- [Suggestions: evidence only](suggestions-evidence-only.md) — market suggestions come from past-league data only, never the user's habits; when this league diverges from history, hide the suggestion, never show a warning
- [UI container grid preference](ui-container-grid-preference.md) — grid > flex > anything else
- [UI shared primitives](ui-shared-primitives.md) — ⭐ check before writing page chrome: `ui/` PageHeader, FilterBar, StateNote, sort-state, and the renamed utilities
- [Never use an em dash](no-em-dashes.md) — in site copy, my responses, and new code. GAME text is exempt; watch for structural uses in normalisers
- [No artifacts, ever](no-artifacts.md) — never publish an Artifact; show visual work as a temp `.html` in `exiledata-ui/public/` and delete it before committing
- [What colour means](link-treatment-convention.md) — amber = INTERACTIVE only; headings stone; dotted RESERVED for keywords. ⚠️ the VALUES moved 2026-08-08
- [Theme ground & chrome](theme-ground-and-chrome.md) — ⭐ the 2026-08-08 retone: override Tailwind's own ramps in @theme; chrome darker than content
- [exiledata-ui dev server](exiledata-ui-dev-server.md) — ⭐ `ng serve` (:4200) IS the loop, HMR OFF; the VERIFIED table of live vs startup-only inputs; `dev:status` says which
- [Prefer node scripts](prefer-node-scripts.md) — tooling/one-offs in node/JS-TS, not python
- [Game data first](game-data-first.md) — prefer extracted dat/.ot data; PoB only as attributed backup
- [Don't declare data absent](dont-declare-data-absent.md) — never say game data lacks X after one search; check loose files, alt paths, all ModDomains, .ot templates, and whether it's DERIVED
- [.ot object templates](ot-object-templates.md) — a 2nd game-data source outside the dat: per-entity props, extends-inheritance, UTF-16LE, lowercase paths
- [Windows drive casing / vitest](windows-drive-casing-vitest.md) — invoke npm/node with uppercase `C:/` or vitest 4 errors

## Infra / tooling
- [Untapped data survey 2026-09-23](untapped-data-survey-2026-09-23.md) — ⭐ unused tables/.csd/.ot at 0.5.5c with a ranked list; most of it since SHIPPED, plus the reproducible re-extraction method
- [Untapped data survey 2026-12-24](untapped-data-survey-2026-12-24.md): ⭐ the 1.0 re-survey (new tables + all 695 unread columns). BUILT from it: the game's real support rule on skill pages, map monster rosters, lineage flavour text. Unbuilt: Conquerors, Prospero's Coin, combination supports
- [Link survey 2026-12-09](link-survey-2026-12-09.md) — unparsed tables/.csd that point at shipped data: 3 fixed (tree choice text, sceptre Spirit, Undying Hate pools), 5 open; a variant `.csd` is FALLBACK wording only
- [Extraction code audit](extraction-code-audit.md) — 2026-09-05 review AND refactor of dat-export, all pushed; provenance recorded at extraction, `read()` ENOENT gate, `loadConfig()`/`ROOT` everywhere
- [copy-catalog review](copy-catalog-review.md) — ✅ ALL 13 findings BUILT, don't re-propose. Survives: **hash public/data before/after every change**, the only test this script has
- [Worker review](worker-review.md) — 2026-09-05, 13 findings: most BUILT; still open: #8 (no route/SQL/Workflow tests), #9 (no cron status surface)
- [UI layout measurement](ui-layout-measurement.md) — playwright-core IS installed; drive the dev server to MEASURE rather than estimate. Never `waitUntil: networkidle`
- [Dependency upgrade policy](dependency-upgrade-policy.md) — what's HELD and why; `npm update` only; pixi is the one shipped lib no test covers; tarball-diff load-bearing libs (2026-12-31: tree-core 6.0.0 + tree-scene 6.0.0, pathofexile-dat 16.1.1)
- [Lint/format tooling speed](lint-format-tooling-speed.md) — ⛔ oxc/oxlint/oxfmt REJECTED; ⚠️ never `npx prettier <abs path>` from another repo's cwd
- [Build heap OOM](local-build-heap-oom.md) — ⚠️ 2026-12-08 prod deploys failed (OOM): reveals.json inlined into 2763 pages. Fixed via reveals-meta.json; verify-build now gates prerender size. 2026-12-11: uniques + skill-hub supports sliced; the page-weight audit's open items + "Inter is already subset" live here
- [CI gaps & deploy gates](ci-gaps-and-deploy-gates.md) — no hosted CI; `.husky/pre-push` runs the full `npm run check`; Workers Builds runs only `npm run build` + the postbuild guard
- [poe2scout upstream](poe2scout-upstream.md) — API shape unchanged after its .NET port; currencies now priced from CX 24h VWAP (`exchangeValuation.ts`), poe2scout only for uniques + thin currencies; NEVER average across hubs
- [Monitoring proposal](monitoring-proposal.md) — BACKLOGGED 2026-11-13: /api/health + one GitHub Action (deploy check on push, scheduled freshness); open: alert channel
- [WorldAreaLeagueChances](world-area-league-chances.md) — per-map Extra Content odds decoded + SHIPPED; `#<index>` names unnamed columns; the 8 flavour-less maps are UNUSED (dropped, 301'd)
- [Pricing review 2026-11-13](pricing-review-2026-11-13.md) — all shipped: missed-deploy diagnosis (check-runs on the commit), /filter multi-base uniques + INCOMPLETE excluded, flips priced at worst-case quotes
- [Retired worker disarmed](retired-worker-disarmed.md) — /c/dev/exiledata-worker could still clobber prod; outage signature = root 404s while /api works
- [Cloudflare observability](cloudflare-observability.md) — TWO tokens: account-owned for workers/D1/R2/logs, a USER token for zone analytics. ⚠️ /api 504s are Cache API misses: filter `requestSource: eyeball`
- [Local dev & deploy](local-dev-and-deploy.md) — full stack; canonical doc DEVELOPMENT.md. ⚠️ ART PATHS ARE CASE-SENSITIVE ON CF PAGES
- [Backend hosting direction](backend-hosting-direction.md) — SETTLED + executed: CF Worker + D1 + R2 + Cron. Only the GGG-OAuth/user-filter half is unbuilt
- [CSD duplicate stat blocks](csd-duplicate-stat-blocks.md) — ⭐ a .csd defines a stat id TWICE and the LAST is live. One mod showing two wordings = our pipeline, not the game
- [League rollover](league-rollover.md) — what a NEW LEAGUE breaks that a patch does not: poe2scout flags FOUR leagues IsCurrent (or ZERO, seen at 1.0: now handled by the newest-fed-league pick), the empty-economy window, a league is NOT a major version
- [Dat schema drift](dat-schema-drift.md) — community schema moves and npm can't track it; `schema:check`/`schema:pull`; extraction reads the VENDORED schema by default. 2026-12-13: caught up to 1.0, but upstream can be WRONG when it catches up (WorldAreaLeagueChances); `rename` overrides; diff offsets, then re-extract to scratch
- [Exiledata extraction tooling](exiledata-extraction-tooling.md) — run npm/node bare (node v24), EBUSY tables/ lock, schema validFor:2
- [Exiledata UI data tiers](exiledata-ui-data-tiers.md) — index + per-route slices (full tier removed; `search.json` is the cross-cutting one); `loadOnce`/TransferState; hand-maintained routes
- [Dataset-backed page recipe](dataset-backed-page-recipe.md) — 5-touchpoint recipe for a new self-contained page; bestiary is the template
- [poe2-toolkit reference](poe2-toolkit-reference.md) — sibling repo; BC7/DDS decoder now VENDORED; UI on tree-core 6.0.0 + tree-scene 6.0.0
- [PathOfBuilding-PoE2 reference](pathofbuilding-poe2-reference.md) — parseable unique→mods source; don't copy their text-first model
- [exile2exile reference](exile2exile-reference.md) — competitor by the same author; build planner is the feature we lack. 2026-12-14: how they use tree-core (extractor-only source, per-patch trees + build migration, attribute picks)
- [UI texture padding](ui-texture-padding.md) — ⚠️ since 0.5.5f UI textures carry +8px padding; crop to `art/uiimages1.txt` rects (extractors do now)
- [Art inventory](art-inventory.md) — full PoE2 art survey; canonical doc in the asset-extraction skill
- Data catalog (exiledata-extraction, not a note here) — DATA-TABLES/DATA-FILES/DATA-CATALOG.md; labels in `dat-export/catalog-notes.json`

## Data models / quirks
- [Minion command skills](minion-command-skills.md) — "Command: {0}" → minion skill has NO dat join (4 tables ruled out); derived 3-pass join; minion rows scale with minion level
- [Augments data model](augments-data-model.md) — /augments; per-slot effects from SoulCoreStats.StatCategory
- [Flask/charm data model](flask-charm-data-model.md) — charges via ComponentCharges; recovery + charm duration extracted; immunity charms' effect is the buff Description (no stats); Wildwood Empowerment (Pragmatism) per-charm bonuses via CharmEmpowerments, own resolver
- [Amulet instilling recipes](amulet-instilling-recipes.md) — ✅ SHIPPED as a recipe on each notable's page (NOT a list). `Blight*` is a CODENAME
- [Affix zero-spanning range bug](affix-zero-spanning-range-bug.md) — ✅ FIXED 2026-08-26: `(-40—40)% reduced X` rendered with the wrong DIRECTION. Suspect it whenever an affix text match fails
- [Liquid emotion schema quirks](liquid-emotion-schema-quirks.md) — ⚠️ the Emerald/Sapphire swap is NO LONGER TRUE; the map is DERIVED per run. ⭐ encode the EVIDENCE, not the conclusion, when compensating for an upstream bug
- [Chanceability not derivable](chanceability-not-derivable.md) — boss-only drop restriction isn't in the dat
- [Gold economy data model](gold-economy-data-model.md) — curves EXACT; the trade gold-FEE formula is NOT in the dat
- [Breach / Genesis tree](breach-skill-tree.md) — SHIPPED; ONE 248-node .psg = 5 Wombs; reward strings are ClientStrings**2**
- [Minion inheritance tables](minion-inheritance-tables.md) — SIDELINED, reverted, don't re-propose
- [Unique culture](unique-culture.md) — UniqueOrigins; Vaal + desecrated header symbols
- [In-game item frame](ingame-item-frame.md) — detail pages render as PoE2 tooltips; 3-slice header art per rarity; ⭐ how local mods fold into the weapon block, with the exact crit and reload formulas
- [Modifier page pools](modifier-page-pools.md): what a /modifiers page lists, how bases link to it, waystone tier bands, mods unlocked by runes and the Genesis Tree

## Features (shipped — reference)
- [Pre-release reveals](reveals-feature.md) — ⭐ 2026-09-23 SHIPPED: `reveals/reveals.json` renders revealed content like extracted data; auto-retires at the patch
- [1.0 reveals retirement](reveals-retirement-1-0.md) — ✅ done 2026-12-24 (a unique stuck "awaiting a crawl" was a RENAME); ⭐ READ BEFORE RETIRING the next patch's: ⚠️ revealed uniques stay PER UNIQUE until a trade harvest sees them (mods only come from the crawl); their lines are TEXT-LINKED to 1.0 mods for real ranges (591/655); code `reveals:retire` doesn't clean (grantedBy, revealed URLs, keywords), every reveal-period issue, and the homepage must keep its 1.0 panel's look when the league roll-up takes over
- [Bestiary feature](bestiary-feature.md) — monster stat browser; Life/Damage multipliers off the base curve; PoB removed, summon data from the dat
- [Currency arbitrage feature](currency-arbitrage-feature.md) — /market Cross-Currency Flips from GGG's CX feed (was poe2scout SnapshotPairs)
- [Filter generator feature](filter-generator-feature.md) — /filter: Density knob + AreaLevel-adaptive gear/gold
- [Hover tooltips](hover-tooltips-feature.md) — per-entity `tips/` tier; ONE delegated listener
- [KeywordPopups glossary](keyword-popups-glossary.md) — /guide + /buffs; how to tell a PoE1 leftover buff (row order); per-section `keywords/` slices (keywords.json RETIRED 2026-12-11), keyword-tips.json for app-wide tooltips
- [Skills page revamp](skills-page-revamp.md) — /skills + /spirit + /supports dense tables + hub
- [Equipment page revamp](equipment-page-revamp.md) — 2026-07-13 revamp, mostly superseded; keeps the named-Tailwind-breakpoint finding + UniqueRow model
- [Quest permanent bonuses](quest-permanent-bonuses.md) — /quests/bonuses from QuestStaticRewards; #1/#7 = passive/weapon-set points; placement routes + user-confirmed retirements
- [Campaign & quests feature](campaign-quests-feature.md) — WorldAreas column-subset trap; QuestStates.Order runs BACKWARDS
- [Vendor recipes feature](vendor-recipes-feature.md) — 3:1 ladders from ThreeToOneRecipes
- [Atziri's Temple feature](atziris-temple-feature.md) — Incursion* ClientStrings are PoE1 leftovers; ModValues override positionally
- [Trials: Sekhemas + Chaos](sanctum-sekhemas-data.md) — Sanctum chains are COUNTDOWNS; MapStats = the per-modifier ITEM-RARITY PAYOUT
- [Expedition runeforging data](expedition-runeforging-data.md) — UniqueName is the INPUT unique; Words[18]="Void" is a SENTINEL
- [Chaos trial rework pending](chaos-trial-rework-pending.md) — 2026-11-14 investigated, NOT built: currency "stakes" are probably REWARDS, "10 rounds" probably the first leg of 30, wagers ungrouped, Fates missing; two questions open
- [Abyss fissure data](abyss-fissure-data.md) — 2026-11-13 investigated, NOT built: no Abyss page exists; 3 fissure patterns (one per lich) x 6 step mods; two questions open with the user
- [Atlas Hideouts](atlas-hideouts-feature.md) — /atlas/hideouts from 2 tables the schema lacked (upstream defines them since 2026-12-13; our names kept as rename overrides); ⭐ `local-tables.json` for schema-less tables
- [Atlas feature](atlas-feature.md) — /atlas + /atlas/masters; Atlas* tables mix PoE1 leftovers into LIVE tables
- [Ritual feature](ritual-feature.md) — /ritual + /ritual/rites; the Rite system is in **Mods**, not a Ritual table
- [Delirium feature](delirium-feature.md) — /delirium + /delirium/{progression,simulacrum,emotions}; the mechanic lives in **KeywordPopups**; they're **Liquid** not Distilled Emotions
- [Classes guide section](classes-guide-section.md) — /classes sidebar + per-ascendancy read-only tree
- [Ascendancy diff feature](ascendancy-diff-feature.md) — data-derived ascendancy patch history; no tree needed
- [Class/ascendancy icons](class-ascendancy-icons.md) — dat convention `IconDex<Id-seg>[_<AscId>]`
- [Home since-major roll-up](home-since-major-rollup.md) — homepage "Patch <ver>: <league>" roll-up anchored on curated `LEAGUE_LAUNCHES` (build fails on a major missing from it)
- [Homepage patch cards](homepage-patch-cards.md) — ⭐ SHIPPED 2026-12-10: card row on both patch panels; the user's wording rules ("Updated", no change counts); grouped lists + icons also shipped
- [Nav restructure](nav-restructure.md) — ⚠️ read `ui/site-nav.ts` for the CURRENT nav; this file is the 2026-07 history
- [Flat feature routes](flat-feature-routes.md) — every feature is a flat top-level segment; `redirectTo` needs a leading slash AND a 301 line in `_redirects`; `/endgame/*` is gone
- [Endgame page consistency](endgame-page-consistency.md) — one shell+rail+card for all mechanics. ⚠️ utility NAMES are stale, see ui-shared-primitives
- [Mechanic page convention](mechanic-page-convention.md) — ⭐ read before building a mechanic page: overview opens with the GAME's prose, depth goes on the rail
- [Site look-and-feel revamp](site-look-and-feel-revamp.md) — SHIPPED; homepage redesign is DONE, don't re-propose

## Rendering / tree stack
- [Detail body hydration seed](detail-body-hydration-seed.md) — ⭐ detail bodies hydrate from a TransferState seed; without it the first tap on any body link was LOST (live bug, 2026-09-25). Fetch-on-touch provably can't fix it
- [.psg tree graphs](psg-tree-graphs.md) — the bundle ships the atlas (574) + Genesis (248) trees as .psg; format cracked byte-clean
- [Atlas tree feature](atlas-tree-feature.md) — ⭐ the sprite bible: CONTENT-HASH every sheet, 3 causes of header seams
- [Skill tree feature](skilltree-feature.md) — /passives list+changes and /passives/tree SHIPPED; doc SKILLTREE-DESIGN.md (extraction repo)
- 2026-12-11 tree review: preview export == 1.0 bundle bar Blood Mage 13254; Dance with Death REMOVED (user; page 301s); tree skill/item links now from our data, reveals no longer needed; tree-additions KEPT dormant; tree-core 3.1.1 + tree-extractor 2.0 upstream, UI still on 2.0.0 (see skilltree-feature, app-side-upstream-fixes, poe2-toolkit-reference)
- [tree-core upstream findings](tree-core-upstream.md) — findings vs tree-core 1.0 (orbit radii recovered); 2.0 dropped the wrong comments, `Scene.centre` still required

## Open threads
- [Stonefist mod transforms](stonefist-mod-transforms.md) — ✅ SHIPPED `/stonefist`; read the "never take `to` from a text match" trap
- [Patch-diff feature](patch-diff-feature.md) — ⭐ owner rule: anything GGG tags DNT / UNUSED is not in game, so it is off the site and out of the changelog (2026-12-24; a tagged stat line alone proves nothing); the config-growth regression recurs whenever config.json gains a table
- [Patch notes moved to poe2 site](patch-notes-moved-to-poe2-site.md) — from 1.0.0 notes live on pathofexile2.com/community; BUILT + pushed 2026-12-08, `npm run notes` reads both sources. `tags[]=` must be an array; GGG edits posts, so `--refetch-posts`
- [Patch-notes feature](patch-notes-feature.md) — /notes verbatim + entity-linked; merged with data changes into one Patches section
- [Unique retunes feature](unique-retunes-feature.md) — 89.3% match hinges on one normaliser; 3 noise classes read as fake buffs
- [Unique crawl pipeline](unique-crawl-pipeline.md) — ⭐ BUILT: per-policy limiters, targeted re-crawl. 2027-01-01 review: `--since` missed most retuned uniques (it joined on a mod's NEW text), now joins on the pre-patch text and refuses `unattributed` mods; cultivated fallback only for cultivable uniques (`--cultivated-fallback=all`); `mutated` filter dropped only on proof. Built (ext `89f58f5`), no crawl due from it; the limiter finding is open. ⚠️ `item.mutated` is a CAPABILITY flag, not history; reduceItem MUST be a denylist; crawl ONLY when staleness names changed uniques. 2026-12-16: 1.0 gaps listed (14 real + 2 not on trade; 11 "carried" are legacy base-move rows); NEW crawl:post gate `audit-published --strict` (listed unique with no page / unreviewed varying lines fails); Byrnabas/Vertex/Fallen Formation/Serpent's Egg (hatch)/Watcher (veiled desecrated) bound, crawl:post clean, dat swept with no more Demand-style losses; unique tooltips list the base's granted skill (`baseByUnique`, from listings); 1.0.0b bucket crawled; base moves in patch history; rune tiers = base-tier mods (no crawl needed), rung shows one-of base variants + own implicits + mods; implicit/explicit split by trade's `fixedStats` category (charm slots were explicit); Pale Sovereign's Demand bound via Affinities; Tabula Rasa published via overlay `noMods`; unique relics wired (`/items/relics`, /uniques/relics). 2026-12-13: 1.0 bucket COMPLETED (491 observed on 1.0, 22 carried; new `--no-cultivated-fallback`); 2026-12-14: bucket gap-filled with `--version=1.0.0` (⚠️ archive names its bucket after versionLabel) + 1.0 cultivated sweep, Rathpith Globe pool +2; recon pools hand-fixed for 1.0 rewords (re-harvest before re-running make-recon-snapshots); 2026-12-12: partial crawl via `--carry-from`, limiter fixed; ⚠️ don't `crawl:post` a thin bucket without `--carry-from` (empties drop uniques)
- [Uniques feature](uniques-feature.md) — Phase 1 + 2 both shipped; see the crawl pipeline for what's live. ⚠️ 2026-12-14: a unique that moved base keeps a LEGACY roster row (dropped when the crawl never observed it); retune diffs deduped; unique flasks fold local mods. ⚠️ 2026-12-24: the dat keeps a unique's FIRST name, so a renamed one loses its art, gold and runeforge step silently (ext `unique-names.ts`); tablets and relics find their art through the flavour text (ext `unique-art.ts`)
- [Unique pools & Vaal cultivation](unique-pools-and-cultivation.md) — ⭐ 2026-11-16: EVERY pool complete + audited; `npm run crawl:post` after any crawl; cultivated sweep + lossless `pool`. 2026-12-24: unique text and requirements come from the listings, ordered spawn weights, hidden elemental weapon damage
- [Pipeline upgrades status](pipeline-upgrades-status.md) — PoB thread FULLY CLOSED; the point budget now comes from the dat (QuestStaticRewards), only the tree consuming it is unbuilt
- [Monster data investigation](monster-data-investigation.md) — queue CLEARED, PoB fully removed; defences need the UNION across variants
- [Granted skills follow-up](granted-skills-followup.md) — ⭐ since 1.0 base skills come from TWO places: ItemInherentSkills (casters) + class defaults via a display implicit (shields, bucklers, spears, swords, traps), proved against CharacterMeleeSkills
- [Spirit reservation gap](spirit-reservation-gap.md) — RESOLVED; only Catha's multiplier parked
- [Gem tooltip stat coverage](gem-tooltip-stat-coverage.md) — ⭐ 2026-12-24: which game file words a gem line, set inheritance (`IgnoredStats`), costs, support requirements; read before touching gem text
- [Gem recommendation data](gem-recommendation-data.md) — DONE; synergies were a stale-PoE1 dead end; per-class recs WON'T DO
- [Endgame mechanic survey](endgame-mechanic-survey.md) — ⚠️ verdicts all WRONG and every mechanic has shipped; only the corrected METHOD survives
- [@defer heavy tables KILLED](defer-heavy-tables-killed.md) — measured: 44–54 KB brotli, and the only correct shape swallows the search box
- [Angular template whitespace traps](angular-template-whitespace-traps.md) — prettier reflows inline `@if`; Angular strips whitespace around `@for`; build strings in TS

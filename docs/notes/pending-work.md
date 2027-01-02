---
description: "THE canonical backlog: what is in flight, what waits on the user, what is open, what was offered, what is parked, and the do-not-re-propose list. Read before pitching anything. What shipped, and the traps found on the way, is in ship-history.md."
type: project
updated: 2027-01-02
---

# Pending work

What is open, and what must not be proposed again. The record of what shipped is
[ship-history](ship-history.md) (newest first; grep it, do not read it whole).

Keeping this file honest:
- **Status rots.** Three times a "next" list here turned out to be work that had already shipped. Before pitching
  an item, check `git log` in the repo it names and the note it links.
- When something ships, delete its line here and add a section at the top of [ship-history](ship-history.md).
  Keep this file to what is still open or decided.
- An item carries the date it was last known true.

## In flight
- **Unique crawl review fixes 1 to 3** are committed but NOT pushed: ext `89f58f5` (2027-01-01). The two search-side
  changes are unit-tested only; no crawl has run against the live API since. Finding 4 is open: limiter ghosts are
  keyed by window period alone (harmless today). [unique-crawl-pipeline](unique-crawl-pipeline.md).

## Waiting on the user
- **Tower Shields modifiers page:** drop the 5 evasion mods? Only Golden Shield and Golden Flame can roll them.
  (2026-12-25)
- **Trial of Chaos:** are the 21 currency stacks rewards or stakes; can a level 75+ run go past room 10. Blocks a
  4-item build list. [chaos-trial-rework-pending](chaos-trial-rework-pending.md)
- **Abyss fissures:** two open questions, and whether to build `/abyss` at all. [abyss-fissure-data](abyss-fissure-data.md)
- **Facts only the owner may know** (2026-12-24): does a lineage support also show "Level 65" in game; where
  `G5_6_7_FishCaught` (+1 passive point) comes from; is the campaign passive total +22; rename the
  `/buffs/immunities` heading (8 of ~120 are immunities)?
- **`/ritual/rites` Chaos/Exalt bounty weights** follow the ID stems (text "2 Chaos Orbs" = weight 100000): is that
  the known text/id swap? (2026-11-14)
- **Kalguuran gem-level / support-limit system** (`KalguuranGemLevelCurrency`,
  `KalguuranSupportGemLimitPerLevel`): live or not? (2026-11-14)
- **`/atlas/hideouts` is 570 KB of HTML:** split the rewards to a sub-page? [atlas-hideouts-feature](atlas-hideouts-feature.md)
- **Token permissions:** Workers CI: Read on the USER token (`CF_ANALYTICS_TOKEN`, under My Profile), so a failed
  Workers Build can be read; the account-owned token is rejected by every builds endpoint even with the permission
  ticked. Billing: Read is denied on both. [cloudflare-observability](cloudflare-observability.md)
- **Search Console / Bing setup.** [seo-audit-2026-12-10](seo-audit-2026-12-10.md)

## Open, not started
- **Worker:** #8 route/SQL tests on Miniflare D1 (no test touches a route, a SQL string or a Workflow; the
  2027-01-01 hono probe in [dependency-upgrade-policy](dependency-upgrade-policy.md) is the closest thing), and #9 a
  status surface for the cron jobs. [worker-review](worker-review.md)
- **From the 2026-12-13 upstream sweep:** triage the PoB reconcile against the 1.0 crawl (76 range-drift lines,
  14 backfill candidates); label the 80 newly described dat tables in `catalog-notes.json`; `schema:check` exits 1
  because upstream named `QuestStaticRewards` #1 `WeaponPassives` (a re-pin must update config.json and
  resolve-quest-bonuses).
- **Report the tree-core `skillOverrides` gap upstream** to poe2-toolkit. [app-side-upstream-fixes](app-side-upstream-fixes.md)
- **Unique crawl:** `staleness` is in no hard gate; `/uniques/changes` is unbuilt.
- **Known small gaps** (2026-12-24): skill hubs of skills only a base grants have an empty Source list (Chaos
  Bolt); "Requires Any ArmouredShield / ThrownShield" on five shield skills; `/sekhemas/merchant` prints
  "Restore {0} of your Honour" twice; `/atlas/maps/player-hideout` is a real Atlas node with an empty page;
  `base-items.schema.json` lacks 36 older fields (nothing validates it); the changelog's Monsters spec ignores
  `skills`, so a monster gaining a skill shows as no change.
- **Currency:** past-league tails after a successor launches (matters from about day 90); the history picker is
  limited to current-league currencies. [currency-analytics-rollup](currency-analytics-rollup.md)
- **Tests:** the cheap pure-module tests from [codebase-review-2026-09-13](codebase-review-2026-09-13.md).
- **`StateNote` on the remaining bare loading/empty lines** is a judgement pass, not a codemod: about half are
  in-table states where the page-sized note is wrong. [ui-shared-primitives](ui-shared-primitives.md)
- **ui `npm audit`** shows 3 high dev-tooling findings (2027-01-02: `ws@8.23.1` under `wrangler@4.177.0` ->
  `miniflare@5.20261217.1`; the minimatch moderates cleared). Wait for an upstream miniflare bump.
- Small: `worker/src` file names are camelCase while the app is kebab-case.

## Offered, not asked for
Raise these only when the user is choosing what to build next.
- **Conquerors section.** About 255 troop portraits by faction, and NPC portraits per act, are unused because no
  page would show them (the site has only the Conquerors currency section).
  [untapped-data-survey-2026-12-24](untapped-data-survey-2026-12-24.md)
- **Combination supports** (44) and **Prospero's Coin mods** (337), same survey.
- **Azmeri spirits page** (TormentSpirits: 11 spirits, possession mods, Idol drops); **splinter and map device
  recipes** (`EndgameSplinterRecipes`, `MapDeviceRecipes`) folded into existing pages; a **GameConstants**
  reference; Strongboxes and Shrines. [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md)
- **A cx status surface** ("poe2scout has been down for N hours"), which is worker #9 above.

## Parked or shelved by the user
Not killed. Ask before re-pitching; do not raise unprompted.
- **Monitoring** (`/api/health` + one GitHub Action). Backlogged 2026-11-13; open question is the alert channel.
  [monitoring-proposal](monitoring-proposal.md)
- **`EndgameCorruptionMods`** (map corruption odds). Shelved 2026-11-14: it is not waystone corruption and the
  user does not know what mechanic it drives. Decoded already (15 Mods FKs + SpawnWeight).
- **D1 size** (3.4 GB of 10 GB, flat; the risk is league count, not time). Three options recorded and shelved
  twice: drop `item_prices` (one writer, zero readers), per-league retention, interned ids. Do not re-queue unless
  `size_after` moves. Also left alone on the user's word: `[limits] cpu_ms = 300000` for `CxRederiveWorkflow`
  (only a full rebuild reaches the 30 s limit).
- **Zarokh's Gift**, the one instilling recipe with no page. [amulet-instilling-recipes](amulet-instilling-recipes.md)
- **Stonefist:** the missing desecrated glove affix, and the 383-row ordinary glove transform table (validated,
  unbuilt). [stonefist-mod-transforms](stonefist-mod-transforms.md)
- **Dev-loop items** assessed 2026-09-05: `npm run check` in the Workers Builds command, a post-deploy smoke
  script, git-based assets deploy, a serve config against the live CDN.
- **Uniques outlook** on `/market`. Declined for now: it needs an unbiased all-uniques backfill.
- **Needs in-game evidence; the user does not know either, so do not ask again** (2026-12-24): can Karui Warrior
  or Count's Guard be raised as spectres (the game flags 123 of our spectres as not); which unique sword "Can be
  Tempered in Soulflames". Nothing on the site changes until a check settles it.

## Watch
- **Script budget:** the Pixi tree chunk is now 376 of 380 kB `anyScript` (2027-01-02, at `pixi.js` 8.24.0; 4 kB
  headroom left). The next pixi bump will likely trip it; decide then.
- **TypeScript 7** is blocked by Angular's peer range. [dependency-upgrade-policy](dependency-upgrade-policy.md)
- **A new patch:** `npm run patch:status` (also a SessionStart hook here) compares the Steam data depot and the
  forum against what is extracted. A hotfix that moves only the exe depot is notes only.

## ❌ Do not re-propose

Killed with reasons:
- **`@defer` / hydrate-on-interaction for the dense list tables.** Measured and killed 2026-08-05: 44 to 54 KB
  brotli, and the only correct shape swallows the search box. [defer-heavy-tables-killed](defer-heavy-tables-killed.md)
- **`width`/`height` on `art-thumb` / `res-icon`.** Both are sized by the caller's host box with
  `max-*`/`object-contain`, so the space is already reserved; art-thumb renders several native aspect ratios, so
  fixed intrinsics would be a lie.
- **`SearchAction` in the JSON-LD.** There is no `/search` route (search is a header overlay), so it would
  advertise a URL that 404s.
- **`noindex` on the three WebGL tree shells.** Listing them is what makes them discoverable at all.
- **A homepage redesign.** Already done. User: *"we redesigned the homepage already in the past feature the most
  relevant things — the latest patch, and poe news."* [home-since-major-rollup](home-since-major-rollup.md)
- **Tier 3 of the unique retunes** (a hand-authored structural overlay from the notes). Skipped by the user
  2026-08-04. [unique-retunes-feature](unique-retunes-feature.md)
- **Trials cross-links from `/classes` and the Act pages.** Killed 2026-08-03. I invented it as a comment
  justifying a rename, and this file then promoted it into a task I pitched twice. **A justification I write for
  my own design decision is not a commitment the user made.**
- **The `/expedition/recipes` rune filter.** *"You don't choose the runes, they are randomly rolled."* **Check how
  the player interacts, not just the data shape.** [expedition-runeforging-data](expedition-runeforging-data.md)
- **Linking Lost Temple + Vaal Ruins from `/temple`.** Deferred by the user 2026-07-31. They are still orphaned
  (dat Act 1 vs 3 contradict their AreaLevel). Raise only if asked about orphaned pages.
- **The `IsMultipleChoice` "Type Selector" atlas-master lead.** Dead end: no stats, no variants, in no graph.
  [atlas-feature](atlas-feature.md)
- **Minion inheritance tables.** Reverted, reference only. [minion-inheritance-tables](minion-inheritance-tables.md)
- **A standalone amulet instilling recipe list.** *"Making a list isn't what we want"*: the recipe lives on each
  notable's page. [amulet-instilling-recipes](amulet-instilling-recipes.md)
- **`toSignal` for route params.** It is the documented `/quests` hydration bug; `util/route-param.ts` is the
  answer.
- **oxc / oxlint / oxfmt.** Rejected; both gates still closed. [lint-format-tooling-speed](lint-format-tooling-speed.md)
- **Per-class gem recommendations.** Won't do. [gem-recommendation-data](gem-recommendation-data.md)
- **Cloudflare's `cf` CLI.** Not adopting (2027-01-01): `cf migrate` refuses an Angular project that has a Worker,
  and elsewhere it only wraps Wrangler. Re-check only if Wrangler gets a deprecation date.
- **Dead or leftover game tables:** `RecombinableClasses` (the Recombinator was removed in 0.5), `ExpeditionDeals`
  (pre-0.5 deals), `MonsterMap*Difficulty` (all zeros), `EndgameMapTablets` / `NodeStats` (redundant).

Decided, so not pending:
- **D1 migrations stay manual** (worker #7). The answer is `db:migrate:status` plus the ordering rule in
  [`DEVELOPMENT.md`](../../DEVELOPMENT.md).
- **Build a 301 whenever a URL moves** (`public/_redirects`); the old "no redirects" rule was retired 2026-12-11.
  [flat-feature-routes](flat-feature-routes.md)
- **The unique crawl is not a per-patch obligation.** User, 2026-08-26: *"we only need to crawl uniques when a
  patch lands that contains changes to uniques."* The gate is the dat-based staleness check
  (`npm run staleness:unique-mods`) naming actual uniques, or patch notes retuning one; a version bump is not
  evidence. [unique-crawl-pipeline](unique-crawl-pipeline.md)
- **Art is complete as far as the game goes** (checked over the whole built site at 1.0.1.3). Do not go looking
  again before a patch. Only The Dancing Dervish is on base art, and GGG has none for it.
- **Anything GGG tags DNT or UNUSED is not in the game**, so it is off the site and out of the changelog.
  [patch-diff-feature](patch-diff-feature.md)
- **Closed investigations, do not reopen:** the `/api` 504s (edge-side log lines; the worker answers 200), the
  bot-invented content 404s, `/valuation` 404ing (correct: renamed to `/market`), D1 "growth" (there is none).
  [cloudflare-observability](cloudflare-observability.md)

## Known gaps, not scoped
- **The Atlas node tree** (`EndgameMapAtlas`, 1242 rows): a visual-tree project on the scale of `/passives/tree`.
  Deliberately parked; do not let it arrive as "one more page".
- **A build planner:** the one real feature [exile2exile-reference](exile2exile-reference.md) has that we lack. Large.
- **The GGG OAuth / per-user filter half** of the backend is unbuilt and dormant behind `isConfigured()`.
  [backend-hosting-direction](backend-hosting-direction.md)

Related: [hold-pushes-until-asked](hold-pushes-until-asked.md), [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md),
[dont-declare-data-absent](dont-declare-data-absent.md), [session-lessons](session-lessons.md).

---
description: "Ship log, newest first: what shipped when (commits, counts, build ids) and the traps and corrections found on the way. Split out of pending-work.md on 2027-01-01. Grep it for a date, commit, version or keyword; do not read it whole (about 150 KB)."
type: project
updated: 2027-01-02
---

# Ship history

The open backlog and the do-not-re-propose list are in [pending-work](pending-work.md); this file is the record
behind them. Add one section at the top per ship. A status inside a section is as of that section's date: later
sections and `Update` lines supersede it. Several sections hold traps that are not written anywhere else (D1
reclaims space on a table DROP; a 7429 on heavy DDL means it committed; never pass `--pages` to `npm run notes`;
diff the built sitemap against the live one), so search here before repeating an investigation.

## ✅ 2027-01-02: Presentation layer review fixes and simplifications (ui `3df70c0`, pushed)
Reviewed `exiledata-ui/src/app` and shipped sections 1 through 3 (`71` files, `+854/-1176`, no worker or assets changes; `npm run build` green at `9,020` prerendered routes / `7,852` sitemap URLs; `npm run check` green with `151` UI + `147` worker + script tests):
- **Shared keyed loader + error wiring:** added `loadKeyed` and `skipTransferCtx` to `interceptors/data-transfer.ts` (with unit tests in `load-once.spec.ts`), migrated 15 per-key slice loaders across 9 services (fixing stale skill detail in `SkillsService.loadDetail`) plus `ValuationArtService` to `loadOnce`, and surfaced previously swallowed slice errors on skills, supports, bestiary, and catalog views (guarded behind `!ready()` / `!item()` / `!gem()` so a stale error cannot mask a ready or seeded view).
- **Bug fixes:** reset `SearchService.started` on fetch failure so global search retries on refocus; settled `CurrencyHistoryPage` loading and cancelled in-flight history requests when `request()` becomes `null` (unknown `?c=`, failed snapshot, or empty leagues); stripped `?query`/`#fragment` from `BrowseShell` active-URL matching and added Escape/Safari-safe `focusout` dropdown closing; cleared `chooser` in `PassivesTreePage.reset()`; added `takeUntilDestroyed` to `NewsFeed` and `PatchWidget`.
- **A11y and design-system drift:** moved `browse-frame`, `filter-page`, and `vendor-recipes-page` onto `field`/`FilterBar` and restored `:focus-visible` on `supports-list-page`'s `text-xs` select; added `scope="col"` to all 11 non-sortable `<th>` cells (`thNoScope` = 0), `aria-label`/`<label>` on unlabelled inputs, `aria-pressed` on toggle chips/presets, `aria-hidden="true"` on chrome SVGs, and `aria-current="page"` on mobile nav links; fixed non-interactive `text-amber-200` spans, raw `text-red-400` error, and raw card containers (`rawCard` = 0); replaced all 3 inlined `external-link` SVGs with `<app-icon>`.
- **Helpers:** added `util/asset-url.ts` across all 28 `assetsUrl` `.webp` call sites and `features/skill-tree/tree-assets.ts` for shared manifest/atlas/class-atlas loading and tooltip anchoring across `PassivesTreePage`, `TreeSceneService`, and `TreeShell` (with reactive `headers` computed in `TreeShell`).

## ✅ 2027-01-02: Angular build review and simplification (committed, not pushed; ui `0a686b7`)
Audited the `exiledata-ui` Angular SSG build pipeline and shipped two batches of fixes and speedups:
- **Removed unused SSR server and dead config:** dropped `src/server.ts`, `ssr.entry`, `security.allowedHosts`, `express`, `@types/express` (79 packages pruned; `ng serve` still renders dev-SSR via Angular's internal middleware on `main.server.ts`, verified on `/`, `/items/bow/crude-bow`, `/passives/tree`), obsolete `.npmrc` (`legacy-peer-deps=true`; `wrangler@4.177.0` has no peer conflict), `scss` config (zero `.scss` files), divergent `lint` architect target, `npm run watch`, stale `dist/{deploy,verify}` (~493 MB), legacy `.woff` Fontin fonts, and redundant `provideZonelessChangeDetection()`. Moved `@angular/ssr` + `@angular/platform-server` to `devDependencies`; bumped `engines.node` to `>=24`.
- **Cleaned 45 shadowed 301s and hardened guards:** removed 45 `/items/gem/*` 301 rules in `public/_redirects` that collided with prerendered HTML; unified `drop-redirect-stubs`, `gen-sitemap`, and `verify-build` into single-pass `scripts/postbuild.mjs` (+ `scripts/postbuild-lib.mjs` + unit tests) honoring `BUILD_OUT_DIR` with a shadowed-301 rejection gate (`32.4 s -> 6.6 s`, byte-identical `sitemap.xml`); wired `typecheck:app` (`ngc --noEmit`) into `npm run check`; added `existsSync` guard in `scripts/check-nul.mjs`.
- **Build speed and HTML weight:** disabled `optimization.styles.inlineCritical` and `optimization.fonts` (`979 -> 753 MB` prerender HTML, `ng build` `69.9 -> 54.6 s`, `items/bow/crude-bow` `13.0 -> 8.5 KB` brotli) and added an input-stamp skip to `scripts/copy-catalog.mjs` (`16.8 -> 0.11 s` cached, 0 SHA-1 diffs across 7,040 files; `npm run catalog` passes `--force`). Full `npm run build` dropped `2m 44s -> 1m 32s` (-44%); `npm run check` green (`147` UI + `147` worker + script tests).

## ✅ 2027-01-02: 1.0.1 Hotfix 10: notes only, NO data change (no label, no extract; ext `4d4cab7`, ui `ac52258`)
Post 39171 (Hotfix 10, Jan 2: server-side reduction of enemy Veteran/Elite troop bonuses from 50%/100% to 5%/10%, client still displays 50%/100%). Steam install remains on build 27775983 with data depot 2694491 unchanged (`929911663210155425`, the extracted 1.0.1.3). Done: `npm run notes -- --refetch-posts` + `sync:ui` (ext `data/patch-notes.json` + `patch-notes-raw/post-39171.json`, ui `data-src/patch-notes.json`). Reverted 27 older raw posts that only had `commentCount` churn. Prod UI build green (9020 prerendered routes, sitemap 7852 URLs, +0/-0 vs live). No assets deploy.

## ✅ 2027-01-01: hono 5.0.8 TAKEN and PUSHED (ui `335f1d2`; user said yes)
`hono ^5.0.8` (was 4.13.24), `package.json` + lockfile only. Typecheck and the 147 worker tests pass, and a
131-response probe of the real app under `worker:dev` is identical on v4 and v5 bar timestamps. v4 gets security fixes
only until the end of April 2027. Detail and method: [dependency-upgrade-policy](dependency-upgrade-policy.md).
Pre-push `check` green; remote D1 15/15 applied, no migration, no assets change. Deploy not watched. If the live `/api`
misbehaves, revert `335f1d2` and push. Also noted: ui `npm audit` shows 5 dev-tooling findings (ws under wrangler,
minimatch), left for the next `npm update` sweep.

## ✅ 2027-01-01: Cloudflare's `cf` CLI investigated: NOT adopting, nothing changed
Read-only look at `cf` 1.4.0 (npm `cf`, repo `cloudflare/cf`, Node >= 22.19). Verdict: stay on Wrangler everywhere.
- **The UI worker cannot migrate.** `npx cf migrate --dry-run` in exiledata-ui refuses: "cf can only set up Angular
  projects that build a single client-rendered application with a root index.html and no existing Worker. You can still
  use Wrangler". It also misdetects the build (`ng build --prod`, output `dist\`) and then crashes on Windows with a
  libuv assertion (exit 3221226505) after printing the error. It wrote nothing.
- **Even where migration works it is a wrapper here.** For a plain Worker, `cf dev` / `cf deploy` run Wrangler through a
  generated `wrangler.config.ts` that the docs call experimental; Workflows (we have four), `migrations_dir` and
  package scripts are manual; project commands stop reading `wrangler.toml`; local state moves to `.cloudflare/state/v3`
  (the "local D1 looks empty" trap). Whether Workers Builds runs `cf deploy` is not documented.
- **No auto-migrations.** `cf d1 migrations apply <DATABASE_ID> --dir worker/migrations` is wire-compatible with
  Wrangler's but takes the ID, not the name, and nothing applies migrations at deploy. No gain.
- **Pages:** the docs have no `wrangler pages deploy` equivalent (`cf pages deployments create` is the raw API call;
  `cf deploy ./dist` makes an assets-only WORKER, a different product). The assets deploy stays as is.
- **The one useful piece: `cf builds logs`** ("Get Workers build logs") plus `cf builds workers purge-cache`. Both are
  resource commands that work beside a Wrangler project without migrating. Untested. The blocker is the token, not
  the tool: the builds API rejects the account-owned token outright and needs Workers CI: Read on the USER token
  ([cloudflare-observability](cloudflare-observability.md)), which `cf` would have to be given as `CLOUDFLARE_API_TOKEN`.
- Wrangler has no deprecation notice or timeline in the docs ("You do not need to migrate a project to start using cf").
  Re-check only if that changes or `cf migrate` accepts an Angular project with a Worker.
- Allowlist: `npx cf ...` needs no new leading token; a global install would add `cf` (or `cloudflare`).

## ✅ 2026-12-30: 1.0.1 Hotfixes 6-9: notes only, NO data change (no label, no extract; ext `07fdc99`, ui `81b8a29`)
Posts 33477 (Hotfix 6, Dec 29: couch co-op Ritual reroll fix), 33665 (Hotfix 7, Dec 29: corrupted Zalatl's Ire login crash), 35082 (Hotfix 8, Dec 30: Sevira level +1 after first kill, Oriana/Eldra damage, Augment Stash Tab search, controller Dreamer's Wrath / gemcutting popups, Skills panel re-enable), and 36526 (Hotfix 9, Dec 31: Execratus Poleaxe revive 100% -> 80%, Bloodbound Archer Siphoning Shot placement, minion impale extraction, instance crash). Local Steam install moved to build 27775983 (2026-12-31 00:41 UTC), touching only exe depot 2694492 (`2235380423009006839`); data depot 2694491 is still `929911663210155425` (the extracted 1.0.1.3). Done: `npm run notes -- --refetch-posts` + `sync:ui` (ext `data/patch-notes.json` + `patch-notes-raw/post-{33477,33665,35082,36526}.json`, ui `data-src/patch-notes.json`). Reverted 24 older raw posts that only had `commentCount` churn.

## ✅ 2026-12-25: the audit's last 5 entries SHIPPED (ext 11b2d9b, ui 1098dad)
All 90 audit entries are now fixed. No art change. Sitemap 7863 -> 7852.
- **Ended Ritual quests** (11 pages, and the phantom "Act 7") removed and 301'd to `/quests`.
- **Weapon stat block** counts crit and reload mods (7 uniques). Formulas: [ingame-item-frame](ingame-item-frame.md).
- **Modifier pages:** waystone tier bands, honest links from bases, and the mods unlocked by six runes and the Genesis Tree:
  [modifier-page-pools](modifier-page-pools.md).
- **Open, for the user:** drop the 5 evasion mods from the Tower Shields page? Only Golden Shield and Golden Flame can roll them.
- **Offered, not asked for:** a Conquerors section; combination supports (44); Prospero's Coin mods (337); Trial of Chaos, which
  needs two facts from the user (are the 21 currency stacks rewards or stakes; can a level 75+ run go past room 10).

## ✅ 2026-12-24: support rule, map monsters, lineage flavour text SHIPPED (ext 69a7230, ui 2c15b3f)
Picked by the user from [untapped-data-survey-2026-12-24](untapped-data-survey-2026-12-24.md). No assets change, no URL added or removed.
- **Skill pages:** "Other applicable supports" follows the game's own rule (ext `support-rules.ts`) instead of shared tags.
- **Map pages** list their regular monsters and monster pages list those maps: [bestiary-feature](bestiary-feature.md), last section.
- **Lineage supports** show their flavour text.
- Four extracted tables gained columns (`GrantedEffects`, `ActiveSkills`, `SupportGems`, `EndgameMaps`). They were extracted from the live
  install to scratch, and the other 191 tables came out byte-identical, so only these four were replaced and the build stamp
  stays 27639729. Archived patches lack the columns; no changelog section reads them.
- **Open, needs evidence (asked 2026-12-24, the user does not know either, so do not ask again):** can Karui Warrior or Count's
  Guard be raised as spectres (the game flags 123 of our spectres as not); which unique sword "Can be Tempered in Soulflames".
  Nothing on the site changes until an in-game check or another source settles it.

## ✅ 2026-12-24: 1.0 reveals RETIRED, patch history cleaned, 1.0.1 Hotfix 4 notes (ext 1919f93, ui bccb715)
- **Hotfix 4** (post 25389): notes only. The install moved to build 27643583, but `patch:status` finds the data depot unchanged
  since 1.0.1.3, so no extract and no label.
- **Developer text is out of the patch history.** Content GGG tags unused does not exist to the changelog until the tag goes
  (rule and cases: [patch-diff-feature](patch-diff-feature.md)). Smoke Clone, a rare monster mod tagged the same way, is gone.
- **Reveals retired in full**, nothing kept back. The two left "awaiting a crawl" were never going to be crawled: GGG RENAMED them at
  1.0.0 (Aerisvane's Wings -> Pledge of Absolution, The Dancing Mirage -> Vow of Naoma) and the crawl had the new names all along,
  so each had two pages. Old URLs 301. `FORMER_UNIQUE_NAMES` in copy-catalog.mjs maps old names to pages for the notes linker, the
  homepage list and the hideout rewards. The loot filter had marked both bases ambiguous because of the duplicates; fixed.
- ⚠️ **"Not on trade" can mean "renamed": search the patch notes for the name before calling a unique uncrawlable.** GGG's data does
  not say so: `Words` and the stash layout keep the OLD name, and the notes misspell Naoma as "Noama".
- **Owner rule: anything tagged DNT or similar is not in the game.** `resolve.ts` drops a base whose name, description, support text
  or flavour carries the tag (11 at 1.0.1.3), so it reaches neither the site, the loot filter nor the changelog. Gone from the
  site: Dreamer's Knell, Atziri's Call and Styrn's Anthem (301 to `/supports`) and their text on ~510 skill pages. Details and
  the one trap (a tagged STAT LINE proves nothing): [patch-diff-feature](patch-diff-feature.md).
- **12 uniques had their plain base's art, and no gold price or runeforge step**, because the dat still has their old name or a
  typo. One table fixes all of it: ext `unique-names.ts`. See [uniques-feature](uniques-feature.md).
- **`exiledata-assets/Reveals/1.0/` deleted** (87 webps) after the new site was live.
- **Art for the 20 uniques with no stash tab row**, plus Grand Spectrum's Emerald and Sapphire: 22 new webps (assets 454d23c, ext 586c86f, ui 10380c4). How they are matched:
  [uniques-feature](uniques-feature.md). Only The Dancing Dervish is left on base art (GGG has none for it).
- **Art is complete as far as the game goes (checked over the whole built site at 1.0.1.3), so do not go looking again before a patch.**
  The 40 placeholders that were left, all on `/buffs`, are gone with the clean-up below. Skill
  posters 97 of 97 and tutorial videos 235 of 235; the 73 cuttable skills without a video have none in the install.
- **Unused art that would need a page first:** ~255 troop portraits of the Conquerors league, by faction
  (`art/textures/interface/2d/2dart/uiimages/ingame/conquerors/portraits/<faction>/4k`), and NPC portraits per act
  (`.../npcwindow/portraits/poe2/act <n>`). The site has no Conquerors mechanic page, only its currency section.

## ✅ 2026-12-24: 1.0.1 Hotfix 5 notes (post 26966, dated Dec 25)
Notes only: build 27643583 and data depot 2694491 are the ones already extracted as 1.0.1.3, so no extract and no label. It switches off,
"to be reenabled at a later date", the 1.0.1 effect of the temple notable Secrets of the Ancients (32210). The game data still has the
line, so `/atlas/tree` still shows it, as the game's own data does. Left alone; nothing to undo when GGG turns it back on.

## ✅ 2026-12-24: /buffs cleaned of PoE1 leftovers, 938 -> 593 entries
Named list in ext `poe1-buffs.ts`, and how to tell a leftover: [keyword-popups-glossary](keyword-popups-glossary.md), last section.
Also fixes nine texts: five were PoE1's wording, four came from a hidden row of the same name. `/buffs/links` 301s to `/buffs`. No assets change.

## ✅ 2026-12-24: accuracy audit DONE, 84 of 90 problems FIXED and PUSHED (ext `f554855`, ui `912ad25`); 6 wait for the owner
Full list, each entry marked: [accuracy-audit-2026-12-24](accuracy-audit-2026-12-24.md). No assets change. Sitemap 7895 -> 7869:
3 added, 29 removed and 301'd.
- **Open, owner decisions:** (1) ~~Dreamer's Knell, Atziri's Call and Styrn's Anthem~~ answered: not in game, removed. (2) to (5), the Ritual quests, the weapon block, the mod links and the unlocked mods: approved and shipped, see the top section.
- **Open, facts only the owner may know:** does a lineage support also show "Level 65" in game; Ancestral Cry's "next 0" line (gone
  now); where
  `G5_6_7_FishCaught` (+1 passive point) comes from; is the campaign passive total +22; rename the /buffs/immunities heading (8 of
  ~120 are immunities)?
- **Known gaps, not in the audit:** skill hubs of skills only a base grants have an empty Source list (Chaos Bolt); "Requires Any
  ArmouredShield / ThrownShield" on five shield skills; `base-items.schema.json` lacks 36 older fields (nothing validates it);
  `/sekhemas/merchant` prints "Restore {0} of your Honour" twice; the per-level table of 33 gems starts with a "0% increased" row (left on purpose, it keeps level 1);
  `/atlas/maps/player-hideout` is a real Atlas node with an empty page.
- ⚠️ The gem and weapon columns added for this exist in `1.0.1.3` only. Archived patches re-resolve through `legacyGemText`
  (`gem-text.ts`), so do not compare gem LINES across patches; the changelog does not.

## ✅ 2026-12-24: base-granted skills restored (Raise Shield, Parry, ...), PUSHED (ext `200fed0`, ui `fb8be2d`)
The live gap since 1.0: no shield showed Raise Shield or Parry. 290 bases gain their skill line (shields, bucklers, and,
new to the site, spears, one hand swords, traps, 2 longswords, 1 dagger); 40 unique tooltips gain theirs; 7 skill pages
return or are new, plus `/mechanics/bucklers` and `/mechanics/targes`; the 1.0 rules 301ing `/skills/parry`,
`/skills/shield_block` and `/mechanics/bucklers` are removed. Built sitemap = live +9, 0 lost. The 0.5.5h → 1.0.0
changelog loses ~200 false losses. No assets change. Method and traps: [granted-skills-followup](granted-skills-followup.md).

## ✅ 2026-12-23: 1.0.1 Hotfix 3 EXTRACTED as `1.0.1.3`, build 27639729
Post 25208. The data depot moved (manifest 929911663210155425), so it gets a label: no letter in GGG's title, so the hotfix
number is the 4th part. 3 of 194 tables differ: Tornado Shot, Blazing Vortex and Tempest of the Snowy Peaks may copy
chaining projectiles again (text), Shadow Illusion loses a misleading sub-skill section, and a monster tornado gains a
stat (the Snipe shotgun fix). `1.0.1 → 1.0.1.3` is empty in every changelog section. No art, video, tree or route change.
No crawl needed: the 1.0.1 bucket stays current.
- ⚠️ **`npm run resolve` does not refresh `granted-skills.json`**, so the first Hotfix 3 ship kept two old item-granted skill
  texts (Blazing Vortex on The Flame of Hope, Shadow Illusion on Gloomform). Fixed the same day by `crawl:post`. After a hotfix that changes skill
  text, run `crawl:post` too: it is offline and rebuilds from the archived crawl.

## ✅ 2026-12-23: 1.0.1 EXTRACTED as `1.0.1`, build 27637013 (ext `63ea0e8`, ui `474ea93`, assets `395004d`, then the crawl commits)
Notes post 24252; also ingested 1.0.1 Hotfix (24401) and Hotfix 2 (24659). Steam manifest 7211423709482584314, public
23:05 UTC: after Hotfix 1 (21:54), 8 minutes before the Hotfix 2 post (23:13). Labelled `1.0.1`, GGG's title.
- **Changelog `1.0.0c → 1.0.1`** (33 older transitions identical): Base Items +34/~6, Gems +2 (Scattered Fragments,
  Toxic Residue)/~2, Affixes +46/~118, Uniques +1 (Anoint in Blood), Ascendancies ~2 (Infiltrator, Stormweaver).
- **Passive tree:** GGG published 1.0.0c and 1.0.1 exports; both vendored. 1.0.1 is +17/-1/~60: new notables Harmony of
  Elements, Explosives Expert, Infinite Incantation; Shaper of Winter gone. `resolve-tree-additions` now has 0 mismatches,
  so the 1.0.0c `--report` workaround is no longer needed.
- **Monster templates were stale since 0.5.5** (`monster-templates.json`): no step in the catalog-extraction skill runs
  `extract:templates`, so 1.0 monsters had no spectre/defence data. Regenerated. Upstream had also named the column
  the script read as `_col8` (`BaseDamageIgnoresAttackSpeed`), which silently gave 0 flags; it now accepts either name (82).
- **URLs:** live sitemap 7827, new build 7881: 55 added, 1 gone (Runemastered Torment Jacket, renamed), 301'd.
- ⚠️ **A returning page stays blocked by its old 301** (Cloudflare applies the rule before the page). 1.0.1 brought back 9
  monsters that 1.0.0 had removed; 10 older pages (9 mechanics, Mezzanine) were blocked the same way. All 19 rules removed
  after the first deploy. The sitemap diff cannot see this: also check that no sitemap URL has its own 301 rule.
- **Art:** 11 item webps, 4 buff icons, new skill tree + passives-tree sheets. The old hashed sheets are deleted by the
  vendoring scripts. Skill videos: none new. Not run: `extract:atlas-art` (noisy, see 1.0.0c), `extract:hover`,
  `extract:class-icons`.
- **Unique re-crawl DONE (user lifted the hold, 2026-12-23).** Details in [unique-crawl-pipeline](unique-crawl-pipeline.md):
  517 observed on 1.0.1, 23 carried. New pages: Goldshaper, Gatecrasher, Zalatl's Ire, Anoint in Blood.
- **Thunderstep no longer says "No longer obtainable"** (user, 2026-12-23): 1.0.0c fixed its drop and the crawl saw 8098
  listings, but Path of Building still lists the restriction, so `LIFTED_SOURCES` in `pob-uniques.ts` skips it.
  The Fallen Formation was lifted the same way (1353 listings on 1.0.1, no GGG note). User rule: real listings on the current
  league mean the label goes. The other 7 labelled roster uniques have 0 listings, so theirs stay.
- The contact address in every User-Agent (scripts + `CONTACT_EMAIL` in `wrangler.toml`) is the user's GGG account address
  since 2026-12-23. GGG's API rules want a real contact there: change it, never drop it.
- **Open:** `schema:check` exits 1 because upstream named `QuestStaticRewards` #1 `WeaponPassives`. Harmless while the vendored
  schema is pinned; a re-pin must update config.json and resolve-quest-bonuses.
- `notes` rewrote 15 older raw posts with only `commentCount` churn (restored). Post 12865 has a real GGG text edit (kept).

## ✅ 2026-12-17 — 1.0.0c Hotfixes 2-5: notes only, NO data change (no label, no extract; ext `6b0e17a`, ui `5c4a99d`)
Posts 13417 (Hotfix 2, Dec 17: Melting Maelstrom self-damage block fix, The Vermin Lord early damage fix, 2 instance
crashes), 13854 (Hotfix 3, Dec 17, client restart: texture unloading on consoles/lower-end PCs, instance crash), 15301
(Hotfix 4, Dec 18: Cyclone chilled ground/visual fixes, Vermin Lord stuck fix, Act 6 final boss flask charges +
lingering ability fixes, Cradle of Blood 1/sec use limit [description deferred to next restart patch], 3 client
crashes, 1 instance crash), and 15409 (Hotfix 5, Dec 18: Civil Contentment invading Citadel Bosses no longer respawn on
Map Boss death, endgame minimum enemy army power floor 1800). Steam public build 27491293 (2026-12-18 01:40 UTC) moved
only exe depot 2694492; data depot 2694491 is still 4620350677933730975 (the extracted 1.0.0c). Done:
`npm run notes -- --refetch-posts` + `sync:ui` (ext `data/patch-notes.json` +
`patch-notes-raw/post-{13417,13854,15301,15409}.json` + `post-12865.json` where GGG removed the Divine Orb sentence
from the Blood Marked bullet; ui `data-src/patch-notes.json`). Reverted 14 older raw posts that only had `commentCount`
churn.

## ✅ 2026-12-17 — 1.0.0c EXTRACTED as `1.0.0c`, build 27434897 (committed: ext `5513e65`, ui `834212f`, assets art + notes; NOT pushed; assets ship first)
Post 12865 (2026-12-17 00:06 UTC); Steam installed manifest 4620350677933730975 at 01:19 UTC (a 9.3 GB data
depot download). The 1.0.0c Hotfix (post 13080, 02:00 UTC, "an instance crash") came after the install:
server-side, no label. Normal run: 3 active overrides gained `"1.0.0c"`, `extract:tables:patched` (no
clipping, schema:verify clean), catalogs, it-tags, `resolve:offline`, `notes`, snapshot, `changelog`,
snapshot again, `sync:ui`, `extract:atlas-art` + `extract:assets`.
- **Changelog `1.0.0b → 1.0.0c`** (all 32 older transitions byte-identical): Crimson Copper/Leather/Silver ->
  Sanguar Resin/Thread/Oil (new art at new paths), Bloodstone of Sevira removed, Runemastered Studded Boots
  buffed; Atsak's Sight "Ambushing Hits inflict Poison", Igniferis 0.2 -> 0.5, Blood Marked leech 1% -> 30%,
  desecrated "reduced Movement Speed Penalty" sign fix, 4 Prospero's Coin lines filled in, Far Shot / Point
  Blank names swapped; 3 gem tag fixes; 5 ascendancies changed; 1 new unique mod (below).
- **resolve-tree-additions' proof fails, harmlessly.** The `.psg` renumbered its groups (+1/+2 from ~2001: the
  Greatsword wheel / Path Seeker fixes) and GGG has not published a 1.0.0c tree export (newest is still
  "1.0.0 preview"), so all 83 mismatches are group numbers only; positions, orbits, links and arcs match. Its
  output is empty anyway (no announced classes). Ran it with `--report` (which now lists every mismatch), then
  `resolve:offline --from=tree-additions --skip=tree-additions`. Re-check poe2-skilltree-export; vendoring
  the new export clears it.
- **Art:** `extract:atlas-art` re-encodes its BC-compressed icons differently from the committed copies
  (91 files with max channel delta 10-34 spread over most pixels: decoder/encoder noise, not new art). Kept
  only the new `atlasiconcontentcow`; discarded the rest. `extract:assets` (bit-identical on unchanged art):
  the 3 Sanguar icons + 46 genuinely redrawn bases (1H/2H swords, daggers, Int boots, ...; deltas up to 255).
- **URLs:** sitemap 1.0.0b vs 1.0.0c build: 13 gone (4 currency, 9 maps GGG swapped for the enabled Act 5
  maps), 301'd in `public/_redirects` (renames to the new slug, the rest to their list); the old
  `/items/currency/crimson-*` rules now point straight at the final pages.
- **Unique re-crawl: ON HOLD (user, 2026-12-17).** Unique pages keep pre-1.0.0c mod text until it runs.
  `archive --since=1.0.0b --plan`: 24 targets (9 named in the notes:
  Atsak's Sight, Igniferis, Agnar, Grip of Kulemak, Makoto, Pale Sovereign's Demand, Solerai's Radiance,
  The Master's Reach, Thunderstep (now drops); the rest are previous empties, incl. the 11 the user said to
  skip). It refuses without `--accept-gaps`: 1.0.0c ADDED `UniqueColdDamageOnWeapon1` ("(100–140)% increased
  Cold Damage", a weapon prefix) and nothing offline says which unique gained it.

## ✅ 2026-12-15 — 1.0.0b Hotfixes 2 and 3: notes only, NO data change (no label, no extract; ext `6315152`, ui `0acf0d3`)
Posts 9380 (Hotfix 2, restart patch: Conquerors Troops' Vampiric only in the player's army, weapon set III passives,
Trialmaster time stop, Arbiter of Divinity/Ash atlas points, client crashes incl. Holyflame Link) and 10735
(Hotfix 3: Burning Monolith completion). Steam public build 27404403 (2026-12-15 07:18 UTC) moved only exe depot
2694492; data depot 2694491 is still 2069690316359934793 (the extracted 1.0.0b), so every bullet is
server-side/exe. Done: `npm run notes -- --refetch-posts` + `sync:ui` (ext `data/patch-notes.json` +
`patch-notes-raw/post-{9380,10735}.json`, ui `data-src/patch-notes.json`). The refetch rewrote 7 older raw posts
with only `commentCount` churn: don't stage those.

## ✅ 2026-12-15 — 1.0.0b Hotfix: notes only, NO data change (no label, no extract; ext `d63f5a4`, ui `e882df4`)
Post 8957 (2026-12-15 01:20 UTC, restart patch): Conquerors battles in maps can be reattempted by respawning,
The Mutable Star effective-armour bonus fixed, Eviscerate + Conduit of the Stormy Seas client crashes, 3 instance
crashes. Steam public build 27398086 (01:17 UTC) changed only exe depot 2694492; data depot 2694491 is still
2069690316359934793 (the extracted 1.0.0b). The Mutable Star fix is therefore server-side/exe; our mods are
unchanged. GGG also EDITED post 8442 (1.0.0b restartless): the Eviscerate crash line moved into this hotfix,
picked up by `--refetch-posts`.

## ✅ 2026-12-14 — Currency views: Conquerors + Atziri's Temple sections (ui `b3b915d`, pushed)
User asked for a league-mechanic section. 60 of General Currency's 98 items were mechanic currency the game
stashes in the plain Currency tab. Now grouped by the game's currency EXCHANGE category (`currencyView` in
`copy-catalog.mjs`; the base's `stashTab` is untouched, so mod-grant sources and vendor recipes are unchanged):
new `/items/currency-conquerors` (19, the 1.0 league) and `/items/currency-temple` (14, labelled "Atziri's
Temple"); Thaumaturgic Flux x20, Perfect Flux and the 5 Starlit Ores join Expedition (Flux 1-4 have no exchange
row and inherit from their id siblings). General: 39. 59 old detail URLs 301'd in `public/_redirects`. Nav
icons (user's pick): Vaal Cultivation Orb for Temple, Crimson Iron for Conquerors. Future leagues: see
[league-rollover](league-rollover.md) #6.

## ✅ 2026-12-14 — 1.0.0b (restartless) EXTRACTED as `1.0.0b`, build 27379638
Post 8442 (2026-12-14 20:35 UTC), "You will need to update your game". Steam installed manifest
2069690316359934793 the same day; `patch:status` flagged it. Scratch-extracted first (no layout change,
clip-to-width clipped nothing), then the normal run: 3 active overrides gained `"1.0.0b"`,
`extract:tables:patched` (schema:verify clean), catalogs, it-tags, `resolve:offline`, `notes`, snapshot,
`changelog`, snapshot again, `sync:ui`.
- **Label (user decision 2026-12-14):** copy GGG's title when it has a letter, so `1.0.0b`, not `1.0.0.10`.
  `cmpVersion` (crawl-targets.ts) used to read "0b" as 0 and sort 1.0.0b BEFORE 1.0.0.7; a trailing letter
  is now one more part that outranks any numbered hotfix (tests added). Nothing in the UI compares labels
  (release order comes from the changelog; `isMajorVersion` treats 1.0.0b as a hotfix).
- **Changelog `1.0.0.7 → 1.0.0b`: Gems ~1, Affixes ~333.** Viper's Bite gains its Mana cost (9 to 63 at
  gem levels 1-20; the notes' "no Mana cost" fix). All 333 affixes are Assassin coin mods whose level went
  to 1 (from 0, or 75-79 on 17 suffixes). Outside the diffed sections: Festering Wounds lasts 8s
  (KeywordPopups), The Beast Phase 1 `cannotBeKnockedBack` (monsters.json; the "Act 6 boss knocked back"
  fix), Gemling Mage Lightning Slam retuned (not a resolved field), ActiveSkills `Skewer` -> `skewer`.
- **Atsak's Sight:** the notes remove an unintended skill; the dat agrees (ModGrantedSkills 162 -> 161),
  but our edge comes from pre-fix trade listings. Fixed with the FIRST entry in
  `data/granted-skills.overlay.json` (a `remove` with a `why`), then `derive:grants` +
  `resolve:granted-skills --allow-shrink` (148 -> 147: only [DNT] Poison Coating left). Drop the entry
  if a re-crawl stops seeing the skill.
- No unique crawl needed (staleness: no uniques added/removed). The stonefist "AMBIGUOUS PICK DIVERGED"
  warning (Aerisvane's Wings, Valako's Vice) was fixed 2026-12-24 (rebound; the resolver now checks each line).

## ✅ 2026-12-14 — 1.0.0 Hotfix 9: notes only, NO data change (no label, no extract; ext `b26b206`, ui `ca883e0`)
Post 7232 (2026-12-14 09:07 UTC): Blazing Vortex / Tornado Shot returning projectiles deal no damage, a
Fragmentation Rounds freeze-explosion fix, two instance-crash fixes. The post itself says "a further change in a
restart patch", i.e. this one was not a restart. Evidence: the local install could not tell (last played 06:23 UTC,
before the post), so checked Steam's public branch without launching the game:
`node -e "fetch('https://api.steamcmd.net/v1/info/2694490')…"` (third-party SteamCMD mirror; no auth) → public
`buildid` still 27353744 (`timeupdated` 2026-12-13 06:07 UTC), depot 2694491 manifest still 7324918523607184716.
**Use that check first** when the install is older than the post. Done: `npm run notes` + `sync:ui` (ext
`data/patch-notes.json` + `patch-notes-raw/post-7232.json`, ui `data-src/patch-notes.json`).

## ✅ 2026-12-14 — 1.0.0 Hotfix 8: notes only, NO data change (no label, no extract)
Post 6360 (2026-12-13 23:36 UTC): two instance-crash fixes (one on equipping Pale Sovereign's Demand), both
server-side. Evidence it shipped no client: the install stayed on build 27353744 (manifest 7324918523607184716,
`StateFlags` 4, `TargetBuildID` = current) through a launch at 2026-12-14 06:16 UTC, ~7h after the post; the newest
Bundles2 write is the Hotfix 6/7 depot (2026-12-13 00:49 UTC). Done: `npm run notes` + `sync:ui` (ext
`data/patch-notes.json` + `patch-notes-raw/post-6360.json`, ui `data-src/patch-notes.json`). ⚠️ Client.txt
timestamps are LOCAL (UTC-6 here); the acf's `LastUpdated`/`LastPlayed` are UTC epoch seconds.

## ✅ 2026-12-13 — upstream data sources refreshed: ALL PUSHED (ui `724357a` shipped, ext `127d424`, assets notes `a8fe50f`)
- **dat-schema** pulled (1,550 → 1,687 tables, caught up to 1.0): 5 of the 6 1.0 overrides retired, 190/190 tables
  re-extract identical; WorldAreaLeagueChances (upstream reads it wrong) and the two Atlas Hideout tables (upstream
  unnamed) kept as `rename` overrides; `local-tables.json` empty. Detail: [dat-schema-drift](dat-schema-drift.md).
  ⚠️ `extract:tables:patched` is STILL the extraction command (plain `extract:tables` would lose the hideout names
  and swap Ritual/Expedition), and a new version label still has to be added to every remaining override.
- **Live fix it carried:** /temple bench currencies were wrong since 1.0 (Exalted Workbench showed Regal Orb, etc.;
  `Incursion2Crafting` points into CurrencyItems). `temple.json` re-resolved and synced to ui `data-src`.
- **tree-core 3.5.1** (ui lockfile) and **pathofexile-dat 16.1.1** (dat-export lockfile) taken; PoB re-parsed (no data
  change); GGG tree export unchanged. Workarounds walked in [app-side-upstream-fixes](app-side-upstream-fixes.md).
- Shipped by file: ext `127d424` (schema files, config, resolvers, `data/temple.json`, catalogs, lockfile), ui `724357a`
  (`package-lock.json`, `data-src/temple.json`, `data-src/unique-sources.json`). No assets change. The Cradle of Blood
  hand import was left out, then DISCARDED 2026-12-14 (the next crawl picks it up); `unique-mods.reconcile.json`
  was then rebuilt against the committed 1.0 crawl (`pob:uniques -- reconcile`: same 14 / 76, 87 crawl-only).
- Open from the sweep: PoB reconcile vs the 1.0 crawl has 76 range-drift lines + 14 backfill candidates to triage;
  hono 5 ready to re-assess; 80 newly described dat tables unlabelled in catalog-notes.json.

## ✅ 2026-12-13 — Hotfix 6/7 build 27353744 EXTRACTED as `1.0.0.7` (NOT yet committed or shipped)
**Label rule from 1.0 (user decision 2026-12-13): `<major>.<minor>.<patch>.<hotfix>`.** GGG now titles
patches "1.0.0 Hotfix 7", with no letter, and Client.txt still tags this client `poe2_production/tags/1.0.0`,
so there is no letter to copy. The 4th number is GGG's hotfix number. Checked before choosing: `cmpVersion`
sorts it numerically (test added: 1.0.0.10 > 1.0.0.9), release order comes from `manifests.json`, the UI's
`isMajorVersion` treats it as non-major, and the stale-label warning compares only 3 numbers. Spaces
("1.0.0 Hotfix 7") would break folder names and sorting. Exe-only hotfixes (1-5) get no label.
Done: the 6 schema overrides gained `"1.0.0.7"` (overrides are gated on EXACT labels: add the new label to
every override still needed, every build), `extract:tables:patched` (schema:verify clean), catalogs, it-tags,
`resolve:offline`, `notes` (Hotfix 6/7 posts), snapshot, `changelog`, snapshot again, `sync:ui`.
**Result: `1.0.0 → 1.0.0.7: no changes`**, and every resolved file is provenance-only. The shield/focus weight
0 changes no mod pool, and the Beast/Lumerius skill retunes are on fields we don't resolve. Two non-provenance
diffs come from today's `resolve:uniques`, not the game: item-rules gains Pale Sovereign's Demand's jewel
limit and stonefist adds a Killjoy base. Neither hotfix's noted data change is in the dat (Gemling Mage, a
monster, has no Lightning Slam in its skills; Prospero's Coin mods are unchanged).
- ⚠️ The data label moving past 1.0.0 switched OFF the 1.0 reveals in copy-catalog ("reveals: none active"),
  as designed (archived 2026-12-24).
- Patch-notes posts keep the title's version (`versionOf("1.0.0 Hotfix 7")` = `1.0.0`), so the Hotfix 6/7
  notes file under 1.0.0, not 1.0.0.7. That only matters to `--plan`'s "uniques named in notes" span.

Original finding (kept for the method): Unlike Hotfixes 1-5, Steam rewrote the data depot (2694491 manifest 7324918523607184716: `_.index.bin`,
`data/balance.datc*64` + `statdescriptions` bundles; no art/audio). Checked by extracting to a scratch dir
and diffing against `patches/1.0.0`: 186 of 190 tables identical. Real changes: 3 `ConquerorsBodyArmour*`
mods gained `shield`/`focus` weight 0 (no longer roll on shields/foci); The Beast's 26 skills gained
`base_skill_can_be_avoided_by_dodge_roll`, its Phase 2 variety got `MonsterNoDropsOrExperience`; Lumerius
boss damage retuned (bombard, P2 lasers all to 13 effectiveness, flamethrower, dash strikes). Resolved
stat-translations are byte-identical, and no `Unique*` mod changed, so the unique crawl is unaffected. NOT
yet: extract/resolve/snapshot as a build, `npm run notes` for the Hotfix 6/7 posts. Ask the user for the label.
- ⚠️ **Extract with `npm run extract:tables:patched`, never plain `extract:tables`**: the plain one reads the
  VENDORED schema (1.0.0 was extracted with `.cache/schema-patched.json`), fails on GrantedEffects /
  GrantedEffectStatSetsPerLevel / PassiveSkills, and silently misreads Characters.BaseClass. And it
  `rmSync`s `tables/English` FIRST, so a failed run leaves the working tables half-gone (restore by copying
  `patches/<ver>/*.json` minus `_meta.json`). To just inspect a build: `node extract-tables-clip.ts
  "<steam dir>" <scratch out> --allow-missing --schema=<abs .cache/schema-patched.json>`.

## ✅ 2026-12-12 — 1.0.0 Hotfixes 1-5 ingested: notes only, NO data change (PUSHED: ext `d7d628b`, ui `af367f6`)
`npm run notes -- --refetch-posts` + `sync:ui`: 5 new posts (ext `data/patch-notes.json` + `patch-notes-raw/post-*`,
ui `data-src/patch-notes.json`); the 1.0.0 post's bullets unchanged. Steam buildid moved 27312575 -> 27340507,
but every update since 1.0.0 touched only depot 2694492 and wrote only the two `PathOfExile*Steam.exe` files
(install mtimes; the data depot 2694491 manifest and `_.index.bin` are the shipped 1.0.0 ones), so no extract,
snapshot or manifests.json entry. ⚠️ Method for the next hotfix: `patch:status` only compares the 2694491
manifest, so also list install files newer than the last extraction (skip `logs/`); a Bundles2 change there
means re-extract. Balance bullets are server-side, see [poe2-1-0-notes-vs-data](poe2-1-0-notes-vs-data.md).

## ✅ (TODO of 2026-12-11) 1.0 inherent skills missing from our data: FOUND and FIXED 2026-12-24
See the 2026-12-24 section at the top and [granted-skills-followup](granted-skills-followup.md).

## ✅ (TODO of 2026-12-11) investigate `cf`, Cloudflare's new CLI: DONE 2027-01-01, not adopting (see the top section)
wrangler 4.173's banner (seen on the assets deploy) says `cf` 1.0 is now Cloudflare's recommended default
CLI, used alongside Wrangler, with typed Workers config and reusable builds. Investigate whether it helps
here: the assets Pages deploy (`exiledata-assets/scripts/deploy.mjs`), the UI Worker deploy and Workers
Builds, the hand-applied D1 migrations, and `worker:dev`. Docs: https://developers.cloudflare.com/cf/.
Read-only first (`npx cf migrate --dry-run` previews a migration); installing it or changing a project needs
the user's go-ahead. Note any new leading token it would need in the Bash allowlist.

## ✅ 2026-12-11 — 1.0.0 game data SHIPPED, all three pushed (assets `f255ff6` deployed first, ext `05fc847`, ui `a654d92`)
The whole pipeline ran on the 1.0 install, first on build 27308842 and again on the second pre-launch build
27312575 (the shipped one): tables, resolve, catalogs, notes, changelog, snapshot, art, class icons, hover
posters, videos, `sync:ui`, UI build (8731 routes, verify-build clean). What it took is in
[poe2-1-0-extraction](poe2-1-0-extraction.md); the reveal gate in [reveals-retirement-1-0](reveals-retirement-1-0.md).
The user's answers are applied and the 1.0 301s are in `exiledata-ui/public/_redirects`. Still owed: a unique
re-crawl ONCE THE GAME IS LIVE (116 uniques are shown from the reveal until one sees them, and 48 unrevealed
new uniques have no page), then `reveals:retire`. Run `reveals:retire` only AFTER that crawl: before it, the
cut drops the scraped keyword popups (`keepRevealedUniques` keeps unique popups only), and copy-catalog
learns the keyword links for hand-typed unique lines from those popups, so the still-shown revealed uniques
would lose underlines (Stun, Freeze, Ignited...). Checked 2026-12-11: 104 learned labels fall to 43.
Update 2026-12-13: 1.0.0 bucket COMPLETED and shipped: 491 uniques observed on 1.0, 22 carried; only 4
reveals still await a crawl. Still owed: `archive:cultivated` for 1.0, then `reveals:retire`. Steps in [unique-crawl-pipeline](unique-crawl-pipeline.md).

## ✅ 2026-12-10 — 1.0.0 passive tree SHIPPED a day before the game update (ext `51d4101`, ui `ae3656a`, assets `06a09cb`)
UI first, then assets: the old live UI would have merged stale Duelist placeholders into the new tree data.
Verified live: tree-data has 1995 arcs and the Duelist ascendancies; old notable URLs 301, new pages 200.
Details + the `edges` format trap in [skilltree-feature](skilltree-feature.md). **OWED at the 1.0 game update:**
- Re-vendor the tree when GGG updates the export: Dance with Death is MISSING from the preview export (1.0 notes
  rework it); its page 404s until then. User chose to wait, not to carry it forward.
  Update 2026-12-11: CLOSED. The user says GGG removed it from live 1.0; its keystone page now 301s to /passives
  (ui `_redirects`, shipped 2026-12-11 with the tree skill-link fix).
- `resolve:tree-additions` on the 1.0 bundle (Duelist already out of ANNOUNCED_CLASSES) and
  `extract:class-icons` (Duelist + Shadow icons are blank).
- The notes-vs-tree scan (scratchpad, may be gone) found no other discrepancy across 376 entries.
Update 2026-12-11: none of the owed items is done yet. `dat-export/config.json` `versionLabel` is still `0.5.5h`
(no 1.0 bundle extracted), and the local `poe2-skilltree-export` clone is still at `73854d1`, the preview already
vendored. Also open for launch: the 1.0.0 export still has no `replaces` on Abyssal Lich (`Witch3b`), see
[poe2-1-0-launch-prep](poe2-1-0-launch-prep.md).
Update 2026-12-11 (later): FIXED. `vendor-skilltree.mjs` now synthesizes `replaces: "Witch3"` on `Witch3b`; re-vendored (only `tree-data.json` + `ascendancy-tree-data.json` changed, identical apart from the field) and verified in the running app: Abyssal Lich is in the Witch picker and draws on the Lich disc. Deployed to assets.exiledata.com the same day; verified in the live picker. See [app-side-upstream-fixes](app-side-upstream-fixes.md).

## ✅ 2026-11-14 (evening) — "cheap untapped tables" SHIPPED as-is (ext `1c84dba`, ui `2f191a3`; real build clean). Chaos/Exalt swap left for later
New `resolve-item-rules.ts` -> `data/item-rules.json` (kept OUT of resolve.ts so re-resolve of the 26 snapshots
can't break; no backfill needed): unique jewel "Limited to" (tooltip), Orb of Chance item classes + Tablet currency
gate (Chaos/Exalt/Regal/Alch need Reverse Transcription OR Partial Translation; item-detail sections), waystone
"Area Level" (tooltip), Magic 1/1 + Rare 3/3 line on equipment/waystone /modifiers pages only (NOT jewels/flasks/
tablets). `resolve-ritual.ts` + RitualAtlasLineMods -> per-bounty/effect odds on /ritual/rites (10 chase uniques
gated by Hour of the Nameless). Gates green (ext check + 159 tests, ui lint/format/86+96 tests), verified in
ng serve. NOT yet run: the real `npm run build`. DROPPED (recorded in catalog-notes): MonsterMap*Difficulty (all
zeros), EndgameMapTablets/NodeStats (redundant), RecombinableClasses (user 2026-11-14: the Recombinator WAS in
PoE2 but was removed in 0.5; leftover, DON'T RE-PROPOSE). ⚠️ OPEN QUESTION to the user: the Chaos/Exalt bounty
weights follow the ID stems (text "2 Chaos Orbs" = weight 100000), evidence on the known text/id swap.

## ✅ 2026-11-14 (late) — SHIPPED, ALL THREE PUSHED (assets `1e2808c` deployed first, ext `b05cd62`, ui `961bf6d`)
Real build 7340 pages, verify-build clean, sitemap IDENTICAL to live (7342/7342). Assets deploy uploaded exactly
the 2 new webps; both verified 200 on assets.exiledata.com. Deploy not watched. Detail of what shipped below.
- **Data catalog** (ext): `DATA-FILES.md` (new: every non-table file type, the 27 top-level .csd one by one,
  loose install files) via `catalog:files` / `catalog:files:doc`; `DATA-TABLES.md` now labels every table;
  labels live in `dat-export/catalog-notes.json` as `known` or `guess`, and both renders warn on anything
  unlabelled. DATA-CATALOG.md numbers + shortlist refreshed. catalog-extraction SKILL.md lists the commands.
- **Unique Culture + header symbols**, see [unique-culture](unique-culture.md). ext: `UniqueOrigins` + `Origin` in config.json,
  `culture` in resolve-uniques, `extract:tooltip-art`; data/unique-items.json regenerated (culture only).
  ui: copy-catalog (`culture`, `desecrated`), catalog.models, item-frame (`symbol` input), item-tooltip; data-src
  synced. assets: `vaalitemicon.webp` + `veileditemsymbol.webp` (new files only, so assets-first is fine).
- assets `CLAUDE.md` + `DEVELOPMENT.md` showed edits that were NOT mine; deliberately left UNCOMMITTED in the
  assets tree. Ask the user before committing them. Update 2026-12-11: committed as assets `265d6ef` (2026-11-14).
- **Candidates surfaced by the labels, not built** (sample rows read, user not yet asked): `UniqueJewelLimits`
  ("Limited to N"), `Chanceableitemclasses` / `RecombinableClasses` / `CurrencyPerItemClassConditions` (what a
  currency works on), `MapTiers` + `MonsterMapDifficulty` / `MonsterMapBossDifficulty` (per-tier scaling, dump
  first: samples were zeros), `RitualAtlasLineMods` weights, `EndgameMapTablets`, `Rarity` mod counts.
  `AzmeriWoodsDustType` belongs with the Azmeri page. Update 2026-12-11: the "cheap untapped tables" section above
  (ext `1c84dba`) shipped UniqueJewelLimits, Chanceableitemclasses, CurrencyPerItemClassConditions, RitualAtlasLineMods
  and Rarity, and dropped RecombinableClasses, MonsterMap*Difficulty and EndgameMapTablets. Unread file leads: `ritualrules.geal` /
  `ultimatumrules.geal` (may help the Chaos rework questions), `passivejeweldistancelist.pjd`, 13 unparsed .csd.
- User facts: `ExpeditionDeals` = pre-0.5 Expedition deals, replaced at 0.5 (don't propose). Open question to the
  user: is the Kalguuran gem-level/support-limit system (`KalguuranGemLevelCurrency`,
  `KalguuranSupportGemLimitPerLevel`) live or 1.0?

## 2026-11-14 — all repos pushed and clean (ext `e93e5b3`, ui `258eddd`, assets `5a5b93e`)
- **/atlas/hideouts SHIPPED** (pushed 2026-11-14). Flagged to the user, undecided: the built page is 570 KB
  HTML (rewards could split to a sub-page). [atlas-hideouts-feature](atlas-hideouts-feature.md)
- **Trial of Chaos vs the 0.5.5 rework: investigated, nothing built.** Two probable live mislabels and a
  4-item build list, blocked on two questions to the user. [chaos-trial-rework-pending](chaos-trial-rework-pending.md)
- **Abyss fissures: investigated, reported, nothing built.** Waiting on the user's answer to two questions
  and on whether to build `/abyss`. [abyss-fissure-data](abyss-fissure-data.md)
- Still uninvestigated from the same survey: AzmeriWoodsDustType (4 wisp types), UltimatumModifiers.NextTier.

## ⭐ 2026-11-13 — SHIPPED, ALL THREE REPOS PUSHED AND LEVEL (ui `edf0822` building 17:12 UTC, ext `5e886bd`, assets `4932318`)
- Currency values from our own GGG exchange data (ui `aa57caf`); LIVE from the 17:00 UTC harvest: 457/638
  currency rows `provenance: exchange`, 181 poe2scout fallback. [poe2scout-upstream](poe2scout-upstream.md)
- Missed deploy: aa57caf's push never got a Workers Builds check run; empty commit `f658f9f` retriggered.
  ⭐ Diagnose with `gh api repos/josh-dastmalchi/exiledata-ui/commits/<sha>/check-runs` (account token
  can't read the Builds API). Deploy is git push only (user: "git push is right").
- /filter multi-base uniques + INCOMPLETE excluded (`f84d089`); flips at worst-case quotes (`38c7116`).
  [pricing-review-2026-11-13](pricing-review-2026-11-13.md)
- Passive tree (`edf0822`): override nodes merged from `skillOverrides` (live fix, 61 start-area nodes),
  replacing-ascendancy support for 1.0, tooltip markup. [poe2-1-0-launch-prep](poe2-1-0-launch-prep.md), [poe2-toolkit-reference](poe2-toolkit-reference.md)
- PoB uniques re-parse + dat-schema re-pin (ext `5e886bd`); tree-core 1.2.0 (ui `8929e4a`).

**Later 2026-11-13, PUSHED:** (f) npm audit DONE (ui `35ef4d7`: 27 -> 9 moderate, all one lint-only minimatch
chain; see [dependency-upgrade-policy](dependency-upgrade-policy.md)). Game-data items 1+2 DONE (ext `4b5e13d`, ui `6320f99`, build started
17:47:43): map content odds + special-map text + 8 unused maps dropped/301'd, see [world-area-league-chances](world-area-league-chances.md).
oxc re-checked: still no (both gates closed). Flaky test: dat-export `trade-limiter.test.ts` "observe adopts the
advertised rules" failed once in the full run, passes alone (timing). allScript budget re-baselined to 2000/2400 kB (ui
`a84884b`; it sums all lazy chunks, grows per page). ⚠️ WATCH anyScript: the Pixi tree chunk is 373 of 380 kB
(330 in Aug); the next pixi bump will trip it, decide then.

**End of 2026-11-13: ALL THREE REPOS PUSHED, CLEAN AND LEVEL** (ui `b2075f2` build started, ext `1aa7441`,
assets `5a5b93e`). Done today after the list above: 1.0 dry run + LEAGUE-LAUNCH.md runbook (ext `1cf02d1`,
ui `1ecc4e6`, assets `5a5b93e`; [poe2-1-0-launch-prep](poe2-1-0-launch-prep.md)); outlook gated per currency + divergence flags and intro
REMOVED by the user's call (ui `163ecbd`; [currency-analytics-rollup](currency-analytics-rollup.md)); worker #12 cold-304 FIXED (ui `b2075f2`:
cache warmed before the 304, 304s carry ETag+Cache-Control; verified on worker:dev); PoB leftovers CLOSED (ext
`1aa7441`: `{0:-d}` renders fine, the 5 "range drift" lines were our parser; [pathofbuilding-poe2-reference](pathofbuilding-poe2-reference.md)).

**⭐ END OF 2026-11-13: ALL THREE REPOS PUSHED, CLEAN AND LEVEL** (ext `c9f7e0a`, ui `fa47e46` build started,
assets `5a5b93e`). Last two ships: Starlit Ore <-> unique forge links from `Expedition2VerisiumCrafts.NewUniqueName`
([expedition-runeforging-data](expedition-runeforging-data.md)) and fixed-relic descriptions on /expedition/areas from the relic csd (now
`relicBlocks` in stat-translations, overlaid only in resolve-expedition; variable relic = has a text-bearing
downside). Testing note: browser checks use the INSTALLED `playwright-core` driving system Chrome
(`channel: 'chrome'`); nothing to install.

**Evening 2026-11-13, PUSHED (ext `2151bda`, ui `a9b1d0d`, build started):** permanent campaign bonuses, see [quest-permanent-bonuses](quest-permanent-bonuses.md).
Game-data backlog re-surveyed (verdicts in [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md)); user picked quest bonuses first.
⚠️ The new Steam build (manifest 3381779890205441559) is NOT data-neutral: +9 ItemVisualIdentity rows shift FK
indices in BaseItemTypes/UniqueStashLayout. `extract:tables` was run for the new tables, then those 3 tables were
restored from a 0.5.5f backup. Still needs the proper catalog-extraction patch run.

**NEXT (ordered):** (d) route/SQL tests on Miniflare D1 incl. `loadHubVwaps`, worker #8 ([worker-review](worker-review.md));
(g) report the tree-core skillOverrides gap upstream to poe2-toolkit; then the game-data backlog below:
✅ DONE 2026-11-13 (ext `5b2151e`, not pushed): Steam build 3381779890205441559 / buildid 26650308 classified
DATA-NEUTRAL for the site (only +9 cosmetic IVI rows + the FK shift; resolve reproduced all data/*.json bar
provenance), recorded unlabelled in manifests.json, table catalog refreshed; working tables are now that build.
Then: ✅ 2026-11-14 the Freythorn raw-markup bug SHIPPED (ext `10f5422`, ui `43baee3`): `shownText` moved to
util.ts with tests and now strips links + rich text (25 strings in areas.json); area-detail-page keeps line breaks.
Then Azmeri spirits page (TormentSpirits: 11 spirits, player possession mods, Idol drops), splinter costs folded
into existing pages, GameConstants reference.
⛔ EndgameCorruptionMods (map corruption odds) SHELVED by the user 2026-11-14: NOT waystone (Vaal) corruption, and
the user doesn't know what in-game mechanic it drives, so don't build or re-propose until they do. Read and
decoded already (15 Mods FKs + SpawnWeight, sum 600, RarityQuantity weight 0); scratch reader was peek-table.ts.
later Strongboxes/Shrines (deferred), skip reliquary keys / shapeshift / planner inputs.
BACKLOGGED by the user: monitoring (design in [monitoring-proposal](monitoring-proposal.md), open: alert channel). Watch items: Pixi
chunk 373/380 kB anyScript; FR activity drop looked anomalous (34% of peak by day 14) in the outlook analysis,
unverified whether real or a rollup gap.

## ⭐ NEXT (as of 2026-11-12)
-4. 2026-11-12 (later) PUSHED, all three repos level (ext `91b56c5`; ui `e8b0507` data + `4dcbd7d` feature; real
   build 7346 pages, sitemap = live +26 `/items/gem/*`, 0 lost). ⚠️ TRAP: `scrape-reveals.mjs --no-assets`
   NULLS every art/icon path in reveals/scraped/*.json (it rewrites the file whole), and copy-catalog then
   ships every reveal art-less. I misread the resulting ◆ placeholders as "the reveal had no icon". Restore
   with git checkout; to check for page changes, run it WITH assets or diff and discard. (a) Root Hollow `[DNT-UNUSED]` flavour dropped (resolve-areas `shownText`);
   (b) ⭐ catalog-diff unique DATING rule changed, user-confirmed: a unique is introduced at its first
   wordlist build if its first UniqueStashLayout row lands in the SAME content line (0.3.0->0.3.0b), else at
   the stash row; never-stashed names count only if on the trade roster. Wordlist alone dated reserved names
   (Watcher in the Dark 0.3, AbyssExile* placeholders); stash alone lags (Kulemak uniques 0.3.0b). Moved
   Mageblood/Ironbound to 0.5.0, 66 uniques to 0.2.0. (c) homepage 1.0 panel gained Changed Skills/Supports/
   Uniques rows. (d) 26 NEW revealed skills/supports now have real gem pages (`popupToGem` in reveals-lib,
   GGG props verbatim as `revealedProps`) so hover tips + gem layout work; changed ones keep GGG popup cards.
   Abyssal Pact link deferred to 1.0 (user's call).
-3. 2026-11-12 patch hygiene COMMITTED (ext `547a284`, ui `3a78fc1`), PUSHED: Steam manifest 3660677004355809147 (buildid
   26579160, 0.5.5f Hotfix + Restart) proven DATA-NEUTRAL (173/173 tables byte-identical to patches/0.5.5f,
   stat-translations byte-identical); recorded unlabelled in manifests.json. ext: manifests.json, patch-notes
   (+2 threads), table-catalog.json, DATA-TABLES.md, DATA-CATALOG.md headline; ui: data-src/patch-notes.json.
   ⚠️ TRAP: the committed table-catalog.json was STALE (never refreshed at 0.5.5f), so the row-count oracle
   diffed 0.5.5e vs now and showed 78 moved tables. Diff the snapshot's raw tables (`patches/<v>/*.json` vs
   `tables/English`) to classify a build; refresh `catalog:tables` on EVERY patch run.
-4. ✅ 0.5.5h SHIPPED + PUSHED 2026-11-18 (ext `606c754`, ui `279d107`, assets untouched; no 0.5.5g exists).
   Manifest 6445032384375371587 / buildid 26744644, labelled + snapshotted. 5 of 1286 tables +1 row each, all
   the new GASabreSpiderLeap effect; only real resolved delta: Sabre Spider gains Dash in monsters.json.
   Changelog transition is EMPTY because catalog-diff's Monsters spec ignores `skills` (gap, not fixed).
   Built sitemap vs live: exactly +/notes/0.5.5h.
-1. Reveals pipeline rework SHIPPED 2026-11-10 (ui `e315746`, assets untouched): per-source files, field
   patches, schema check, search entries, retirement report + `npm run reveals:retire`; detail and the one
   open question (scraped page's announcement date) in [reveals-feature](reveals-feature.md). On 1.0 launch day: read
   `reveals/retirement-report.md`, then retire.
-1. Small open bits from 1.0 reveals: Herald of Chayula's "Active" tab and Molten Forge's own tab still
   unshown (only the user's screenshots can fill them). A future atlas re-extract yields 94x94 icons vs the
   committed 96x96: correct, expected diff ([ui-texture-padding](ui-texture-padding.md)).
0. 1.0 (2026-12-11) launch-day checklist: [poe2-1-0-launch-prep](poe2-1-0-launch-prep.md). Small open bits from 2026-10-30: Sword Slash
   skill link not in the 1.0 panel; Root Hollow flavour text carries "[DNT-UNUSED]" (pre-existing, unfixed;
   Update 2026-12-11: fixed by -4 (a) above, ext `91b56c5`).
1. ✅ 0.5.5d BACKFILLED 2026-11-12 (ext `5535605`, ui `0873cb2`, PUSHED): both new transitions "no
   changes"; real build 7320 pages, sitemap identical to live. ⭐ A skipped build's manifest id needs NO
   SteamDB: grep `Steam/logs/content_log*.txt` for `finished update ... 2694491 (<manifest>)` (log goes back
   to Jan 2025); `Steam/depotcache/2694491_*.manifest` only holds the last two.
2. Map flavour gaps: 8 real maps have no EndgameMaps row (Arroyo, Geode, Karst, Mezzanine, Terrace, Freight,
   The Voyage, Precursor Vault). Search other sources before calling it absent ([dont-declare-data-absent](dont-declare-data-absent.md)).
3. Rest of the maps/endgame survey: EndgameSplinterRecipes + MapDeviceRecipes (cheap reference tables),
   WorldAreaLeagueChances (most useful; 22 unnamed columns to decode), EndgameCorruptionMods, special-map unlocks.
4. Older backlog: build-planner inputs, core-league pages (Shrines/Strongboxes/Azmeri), worker #12, cheap tests.
Update 2026-12-11: #2 is CLOSED, the 8 maps are UNUSED areas, dropped and 301'd (ext `4b5e13d`, ui `6320f99`,
[world-area-league-chances](world-area-league-chances.md)). #3: WorldAreaLeagueChances + special-map unlocks SHIPPED
(same commits), EndgameCorruptionMods SHELVED by the user; EndgameSplinterRecipes + MapDeviceRecipes still unbuilt.
#4: worker #12 FIXED (ui `b2075f2`); the rest still open.
Verify UI work with production data: playwright `page.route('http://localhost:8787/api/**')` → exiledata.com/api.

## ✅ 2026-11-10 — 1.0 stream reveals + 0.5.5f SHIPPED AND PUSHED
Reveals (ui `1768096`, assets `5283b49`): `scripts/scrape-reveals.mjs` scrapes pathofexile2.com/fullrelease
popups into `reveals/scraped/`; hand `reveals.json` gained `skills[]`, `bases[]`, Knight (Duelist); see
[reveals-feature](reveals-feature.md). 0.5.5f (ext `d4e9026`, ui `6d9d3f7`, assets `9a4d4ca`): the "+8px re-authored" atlas
textures were NOT new art, just GGG padding; 37 discarded, 5 new icons trimmed; extractor now crops to
`art/uiimages1.txt` rects (ext `38ef8d3`, [ui-texture-padding](ui-texture-padding.md)).

## ✅ 2026-10-30 — 0.5.5e Hotfix 1 + 1.0 reveals SHIPPED AND PUSHED (ext `bb5710c`..`545efef`, ui `152ad8e`, `ffa0f27`)
Hotfix 1 (manifest 4712263798014036045, version null) proven data-neutral; pathofexile-dat 16.0.1, dat-schema
re-pinned. snapshot:verify SoulCores/UltimatumWagerTypes fixed (`reshaped` category); engine<->player mapping
no longer assumes `4.x`. Homepage "Patch 1.0: Full Release" panel above the 0.5.5 one, showing REAL game data:
Duelist ascendancies (from the .psg), sword classes, Act 5 quests. Detail: [poe2-1-0-launch-prep](poe2-1-0-launch-prep.md).
Other repos under C:/dev with pending changes (activities, gracklesoft-identity-api, stratosheet-api, …) are
NOT mine; exiledata-worker is ahead 3 and must never be pushed or deployed.

## ✅ 2026-10-14 (end) — process guards SHIPPED; ALL THREE REPOS PUSHED (ext `8924944`, ui `aa540b1`, assets `a235a4e`)
From the end-of-day review: `npm run patch:status` (Steam manifest vs manifests.json + forum vs patch-notes.json;
runs in sync:ui and as a SessionStart hook in exiledata-assets/.claude/settings.json); catalog-reresolve tolerates
config tables its 3 resolvers don't read (adding a non-diffed table no longer needs backfill:chain first);
`npm run snapshot:refresh-stats` (tested, additive-only); check-nul in both repos' `check` (found a 2nd raw NUL in
ui worker/src/exchange.ts, fixed). Skill doc: Step 0, notes-before-snapshot. Still open from the review: backfill
0.5.5d from Steam (needs its manifest id from SteamDB) to split the 0.5.5c->0.5.5e changelog entry.
Update 2026-12-11: 0.5.5d BACKFILLED 2026-11-12 (ext `5535605`, ui `0873cb2`), no SteamDB needed.

## ✅ 2026-10-14 (latest) — market → history links SHIPPED (ui `78e7d64`)
Flips board, currency category tables AND the outlook link each currency to /market/history (`history-link.ts` +
spec). The history PAGE now picks Divine (no `?in=`) for a currency worth >= 1 Divine: its Exalted default had NO
data for Mirror/Hinekora (0 days vs 38 in Divine). Verified by clicking through with production data.

## ✅ 2026-10-14 (later) — SHIPPED AND PUSHED: ext `5dca02f`, ui `f24e13e` (deploy not watched); assets untouched (no CDN deploy). All three level with origin.
ext: changelog cache-key fix · snapshot tablet stat-translations · 0.5.5e patch · map flavour (EndgameMaps in all
snapshots via add-only; 0.4.x UNREADABLE, 0.3.x lacks the WorldArea link; resolve-areas NULs -> `\0`).
ui: 0.5.5e data sync · /atlas/maps shows each map's flavour (150/166; 16 have no EndgameMaps row). Real build
7252 clean, sitemap vs live +2 notes only. Push order when asked: ext then ui (ui push = live deploy).
Map/endgame survey item still open beyond flavour: special-map unlock rules, WorldAreaLeagueChances (22 unnamed
cols), EndgameCorruptionMods, EndgameSplinterRecipes, MapDeviceRecipes.

## ⏳ 2026-10-14 — 0.5.5e patch run DONE LOCALLY, NOTHING COMMITTED (started as "add map flavour text")

Found mid-task: Steam install had silently moved to build **25740136 = 0.5.5e** (installed 2026-10-06; forum
lists 0.5.5d Sep 27 + 0.5.5e Oct 5). **0.5.5d was never extracted** (install skipped it as far as we know);
the 0.5.5c->0.5.5e transition carries both. CDN had pruned the whole 4.5.5.x line; repoe-fork still said 4.5.5.2.
Done (uncommitted): ext `config.json` versionLabel 0.5.5e, `manifests.json` entry, `patches/0.5.5e/` snapshot,
data/ re-resolved (27 provenance-only; the ONLY real delta = **Sacred Bloom goldPrice 20000**, no notes bullet),
`table-catalog.json`, patch-notes (+0.5.5d, +0.5.5e); ui `data-src` synced + real build 7252 routes clean;
sitemap vs live = exactly +`/notes/0.5.5d` +`/notes/0.5.5e`, nothing lost.
✅ **FIXED (user said go): the 23 PHANTOM tablet affix changes.** Cause: every snapshot's archived
stat-translations predated the 09-24 tablet csd fix. ⚠️ `backfill 0.5.5c --allow-rewrite` was the WRONG tool:
it replaced the snapshot with a narrow backfill set (DELETED 47 resolved files, monsters.json without templates);
restored from git, kept only stat-translations. Real fix = scratchpad `refresh-stat-translations.mjs`: re-run
ONLY resolve-stat-descriptions per depot archive; 0.5.5/b/c strictly additive (+119 blocks, 0 changed); 0.5.0-0.5.4f
got the 16 new `map_*` id blocks APPENDED (older-era files, rest byte-identical); 0.4 and older untouched (0 new ids).
Also fixed `catalog-changelog.ts`: cache key now includes each snapshot's `_meta.json` + stat-translations (a
corrected snapshot used to keep its stale cached re-resolve). Net changelog vs HEAD: 0.5.5c->0.5.5e "no changes";
0.5.5->0.5.5b gains ONE REAL change hidden before ("MirrorShards" -> "Mirror Shards"); 0.5.5's Demolition tablet
now shows its new text. ext check + 138 tests green; ui build 7252 clean; sitemap vs live = +2 notes, 0 lost.
STILL UNCOMMITTED; ready to commit when the user asks.
⚠️ Trap hit: adding `EndgameMaps` to config made EVERY snapshot un-re-resolvable (all 26 transitions
drift-exposed). Removed for the patch run; the flavour change needs `backfill:chain -- --stale --add-only` first.
NEXT after ship: map flavour text (EndgameMaps.FlavourText, 172/173 rows; area page already renders `flavour`,
resolve-areas.ts only reads MapPins today). resolve-areas.ts contains NUL bytes: Edit/Write refuse it, edit via node.

## ✅ 2026-10-05/06 — currency history + outlook SHIPPED (ui `eadc0d7`, `5bfea50`, `202008d`, `d684068`, `a52e333`; all pushed)

All three repos level with origin, no dev servers running. Remote D1: migration 0015 applied, `cx_daily`
backfilled 2024-12-07 onward (12 leagues), cron rolls each closed day. Live: `/market/history` chart page;
the "what held value" outlook on `/market`. Full account + traps in [currency-analytics-rollup](currency-analytics-rollup.md).
The stuck 09-25 UI deploy (tree 0.5.5 + posters) landed with these after a Workers Builds Retry.
**Open next, none started:** per-row links from the flips board / category tables to the history chart
(Update 2026-12-11: SHIPPED 2026-10-14, ui `78e7d64`, see that section above);
past-league tails after a successor launch (matters from ~day 90); history picker limited to current-league
currencies; uniques outlook DECLINED by the user for now (would need an unbiased all-uniques backfill).

## ✅ 2026-09-25 — four ships, all PUSHED (ext `a309fc7`, ui `7a2d2a6`, assets untouched)

1. Timeless tooltip: conquer line now ABOVE "Historic" (ui `f722aea`; pools can be `leading`).
2. Augment socket rules + Runic Meridians filter (ext `abe3f4c`, ui `2f1e65d`/`cd3b9e9`).
3. Catalysts: which mods each enhances, links to `/modifiers/<view>?tag=` (ext `a309fc7`, ui `7972c31`/`a5af4a7`).
4. ⭐ LIVE BUG FIXED: the first click/tap on any link in a detail body was lost (ui `7a2d2a6`). See
   [detail-body-hydration-seed](detail-body-hydration-seed.md).
Also: worker review #4 (stale valuations) probed NOT live, see [worker-review](worker-review.md). The `find(IsCurrent)` item I
re-listed was already done 2026-09-05, don't re-list it.
✅ **ALL SHIPPED 2026-09-25 ~19:35 UTC:** assets deployed (178 files) then pushed (`ebb5006`), ext `eb404ad`, ui
`d210772`. ⭐ **NEW GUARD: `sync:ui` now fails when data names art the assets repo lacks** (`dat-export/art-check.ts`,
`npm run check:art`; 1809 paths today; replayed on pre-fix assets it flags exactly the 172). ⚠️ The assets deploy
EBUSYs while the :4201 asset server runs (npx's wrangler cache is locked): stop it, deploy, restart it.
✅ Old `textures/.../gemhoverimage/` + `textures/.../incursion2/` copies DELETED + deployed (assets `254bfef`).
⚠️ **UI deploy of ui `66a087a`+`d210772` (pushed 19:32 UTC) NEVER LANDED** — latest worker deployment is still 16:40
(the news fix); local build + `wrangler deploy --dry-run` are clean. Build logs are invisible (token lacks Workers
CI: Read). User to check the Workers Builds dashboard; fallback `deploy:app` only on their word.
⚠️ **RE-PROBED 2026-10-05: STILL NOT LIVE.** `deployments list` newest = 09-25 16:40; live `/passives/notables/
arsonist-2` = 200 reporting 0.5.2, `/pyromancer` = 404. Gem posters are FINE live (the live UI already requested
the `2dart/...` path, which is now 200), so the 254bfef deletion caused no outage.
✅ CAUSE (user pasted the log): Workers Builds failed at "installing tools or dependencies" right after a cache
restore, before `npm ci` ran; the diff since the last good build was 4 data files. CF-side flake. User hit
Retry 2026-10-05 and it was running; they'll report a failure. If it recurs: clear the build cache, then retry.
✅ Superseded: the 2026-10-05 push of ui `eadc0d7` (currency daily rollup) deployed everything; arsonist-2 now 301s live.
⭐ **Library review 2026-09-25 (details):**
1. ✅ **FIXED, COMMITTED NOT PUSHED** (assets `ebb5006`, ext `003e016`, ui `d210772`; assets FIRST): temple +
   Chaos art re-extracted via art-set (it already writes at the data path), gem posters moved to
   `2dart/uiimages/ingame/smarthover/gemhoverimage` in extract-hover-images; audit now 100%. The old `textures/`
   poster + temple copies are left in place (the live UI's gem-hover prefix still names the posters) — delete
   them after the UI ships. ⚠️ `extract:hover` re-encodes the 28 chrome files with different bytes (sharp
   0.35.4?); I restored them, re-check before committing a future run. Original finding:
   **LIVE: 95 gem posters + all 75 temple images 404 since 0.5.5.** GGG switched art columns (`SkillGems.UI_Image`,
   the temple icon/banner columns) from DDS paths to UIImages SPRITE NAMES at 0.5.5, so the resolved path lost its
   `textures/interface/2d/` prefix, but the webps still sit ONLY under that prefix (extract-hover-images writes
   there; temple art was never re-extracted). poe2-toolkit's ggpk 1.1.0 / gem-extractor 2.0.0 changelog found
   the same switch. Audit script: every art-like value in ui data-src vs `<assets>/<path>.webp` (scratchpad
   `art-audit.mjs`); everything else passes. Ultimatum `wager` + `randomchaotictouch` icons also absent (older gap).
2. ✅ **Passive tree updated to 0.5.5, COMMITTED NOT PUSHED** (ext `ecd27ab`, assets `562eca5`, ui `66a087a`; ship
   assets FIRST). Real change is small: 8 nodes; 248 of the 256 raw diffs were the `[HitDamage|Hit]`->`[Hit]` link
   rename. Differ fixed (order-insensitive stats, blank connectors skipped, +3 tests). ⚠️ A node RENAME changes a
   notable's slug: `arsonist-2`->`pyromancer`, `devestating-devices`->`devastating-devices`, now 301s in
   `public/_redirects` (verified on worker:dev). Check slugs with a before/after diff on every tree vendor.
3. pathofexile-dat 15.2.0 still latest; poe-dat-viewer commits since are viewer-UI only. Nothing to take.
News dedup SHIPPED (ui `43b1a49`, Shorts dropped); D1 row `jnejJUwNZt8` DELETED by the user (verified gone).
⚠️ D1 WRITES are blocked by the auto-mode classifier (not the token), and the VS Code panel has no `!` shell
mode: hand the user the command for their own terminal, or they add a `permissions.allow` rule.

✅ **D1 "growth" CLOSED 2026-09-25: there is none.** 3,444 MB today vs 3,447 MB on 09-09 and 3,423 MB right after
the 09-08 rebuild: FLAT for 17 days. The 394 MB was a transient between 0013's DROP and the rebuild refilling
90 days x 6 leagues; the 2026-09-09 findings below already said so, and I had queued this as "unexamined"
without reading them. Growth risk is league COUNT, not time. User re-shelved the 3 size options ("leave it
shelved for now"). Don't re-queue this unless `size_after` actually moves.
Survey items still open: 6 maps/endgame, 7 reference numbers (+QuestStaticRewards check), core-league pages
(Shrines/Strongboxes/Azmeri spirits), build-planner inputs.
Update 2026-12-11: QuestStaticRewards SHIPPED as /quests/bonuses (ext `2151bda`); most of 6 shipped (map flavour
ext `5dca02f`, league chances + special maps ext `4b5e13d`). Reference numbers, core-league pages and planner inputs
are still unbuilt.

## ✅ 2026-09-24 — timeless jewels + tablet text + reproducible re-extraction SHIPPED AND PUSHED

**ext `ac9707d..b8acedc`** (4 commits: overlay JSON fix · reproducibility tooling · timeless + 26 snapshot additions ·
tablet csd) · **ui `a60da12..86166c0`** (2 commits: timeless feature · tablet data sync) · **assets untouched** (no CDN
deploy). All three level with origin; both pre-push gates passed; deploy not watched. Pre-ship: real build 7249 pages,
verify-build clean, sitemap URL set IDENTICAL to live (7252/7252). Detail + methods: [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md).
Still open from that survey: items 2-7 (augment socket flags, catalysts, maps/endgame, reference numbers, core-league
mechanics, build-planner inputs); the "Historic above the conquer line" tooltip order.
Update 2026-12-11: socket flags, catalysts and the tooltip order SHIPPED 2026-09-25 (section above); for the rest see
the 2026-09-25 update line.

## ✅ 2026-09-23 — the four small review fixes SHIPPED AND PUSHED (ui `818d0de..e7c0cf9`, 4 commits)

Pushed; Workers Builds deploys it (not watched). ext + assets untouched, all three level with origin.
Commits: `15973a8` worker batchInChunks · `039cc4f` load-error labels · `11d9a3e` route-param helper ·
`e7c0cf9` tag filter + set toggle. Three files held two fixes and were staged as intermediate versions
(`git hash-object -w` + `update-index --cacheinfo`). ⚠️ Trap hit: `git mv` STAGES the rename, so the
first commit swept it in; unstaged with `git reset HEAD~1 -- <paths>` + amend before pushing.


`npm run check` green (60 app + 96 worker + 54 script) and a real build: 7249 pages, verify-build clean.
Spot-checked 17 prerendered pages: each per-slug page's ng-state inlines ITS OWN slice
(act/2 → `campaign/quests/2.json`, temple room → its room json, …), so hydration is intact.
1. **The unreachable error label is FIXED:** `util/error-message.ts` is now `loadError(label, e)`: the
   user sees the friendly label, the raw error goes to `console.error`. UX call made by me, not the user.
2. **Review #3's PREMISE WAS WRONG:** it proposed `toSignal`, which `campaign.service.ts` documents as the
   /quests hydration bug. Built instead: `util/route-param.ts` (`routeParam` + `onRouteParam`, synchronous
   paramMap subscriptions) across 18 pages. Don't re-propose `toSignal` for route params.
3. **#7 tri-state tag filter:** `util/tag-filter.ts` (`cycleTagState`, `tagMatcher`, `tagChipClass`,
   `toggled`) + spec. items/mods keep their OWN older chip palette on purpose (unifying is a visual call).
4. **Worker #10:** `batchInChunks` in db.ts replaces all four chunk loops.
5. A self-review of the diff then found and fixed: two raw-message sites my `errorMessage` grep missed
   (passives-tree-page, ascendancy-detail used `e instanceof Error ? e.message : …`); `toggled` moved to
   `util/set.ts`; `error-message.ts` renamed `load-error.ts`; `route-param.spec.ts` pins the synchronous
   invariant. ⚠️ Lesson: grep for the SHAPE of a bug (`.message`), not just the helper's name.
   `npm run check` does NOT typecheck app files no spec reaches; only `ng build` does.

## ✅ Repo state 2026-09-18 — 0.5.5c SHIPPED AND PUSHED

**ext `f8f8125..ac9707d`** (4 commits) · **ui `e35c677..818d0de`** (1 commit) · **assets untouched**.
All three level with origin, trees clean. Pushed ext then ui; the ui push deploys via Workers Builds
(not watched, per convention). Both pre-push gates fired and passed.
Gates green: extraction `check` + **120 tests**; ui `check` (54 script tests) and a REAL build —
**7249 prerendered pages, verify-build clean, sitemap 7251 URLs**.

**Build identity: CDN `4.5.5.3`, Steam buildid `25379396`**, local `_.index.bin` sha256-identical to the
CDN (`680a7dc1…ffc6d27f`, 115,073,230 B) and different from 4.5.5.2. Recorded in `manifests.json`.

**The patch is a near no-op on game data, as the user predicted.** `catalog-diff` reports
0.5.5b → 0.5.5c as **no changes**; 26 of 29 regenerated files differ only in provenance; **artPath
2494 → 2494, zero adds or drops → NO asset extraction and NO CDN deploy** (assets-first ordering did
not apply, same as 0.5.5b). No item class added/removed → copy-catalog's slug lists byte-identical →
**no route work**. Schema needed nothing: upstream unchanged at 1550 tables, 0 missing columns,
clip-to-width clipped nothing on all 167 tables, `schema-overrides.json` still empty.

The **two** real deltas, each tied to a named patch-note bullet:
1. `ultimatum.json` — `UpgradeModsExtraReward2` ("Wager of Chaos" tier 2)
   `map_ultimatum_minimum_offered_rewards_+` **1 → 2**. GGG: *"Fixed a bug where the 2nd tier of the
   Trial of Chaos modifier Wager of Chaos was only giving +1 minimum rewards instead of +2."*
2. `quests.json` — "Legacy of the Precursors" gained **two leading steps** ("Travel to Kingsmarch",
   "Speak to the Hooded One") + the `G4_town` areaId. Kingsmarch is the EXISTING Act 4 town, not new
   content.

⭐⭐ **THE NEW ORACLE, cheapest "is this patch meaningful" check I have — use it every patch.**
`data/table-catalog.json` covers the **whole bundle (1286 tables)**, not just the 167 `config.json`
extracts, so diffing its per-table ROW COUNTS against HEAD sees content our resolvers never read.
Here only **12 tables** moved, and 10 were microtransaction/cosmetic (`MtxTypes`,
`TieredMicrotransactions`, `BuffVisuals*`, `BuffVisualOrbs*`, `MiscAnimated`, `ItemVisualEffect`,
`ItemisedVisualEffect`); the other two were `NPCTalk` +2 and `QuestStates` +10 = the quest change.
That single diff classified the whole patch before any resolver ran.

⚠️⚠️ **TWO TRAPS HIT THIS SESSION — both were MINE, not the game's:**

1. **`repoe-fork` is NOT the authority on whether a new build exists.** Its newest commit still said
   `4.5.5.2` when `4.5.5.3` was already live. The skill's Step 1 leads with repoe-fork, and following
   it alone would have concluded there was no patch. **Probe the CDN directly** — HEAD
   `https://patch-poe2.poecdn.com/<build>/Bundles2/_.index.bin` over candidate strings (200 = live).
   And the GGG patch-notes forum listing is the label oracle (needs the project User-Agent; a bare
   fetch gets **403**).
2. **`npm run notes -- --pages 2` SILENTLY TRUNCATED the feed to 56 threads and destroyed 48
   `/notes/*` pages.** `patch-notes.json` is rebuilt from whatever the listing walk finds, so capping
   pages DELETES history — it does not merely skip fetching it (the raw archive survived, so a
   re-run at the default `--pages 30` restored all 259 releases with **0 refetches**). **Never pass
   `--pages` on a routine patch run.**
   ⭐ **And the METHOD that caught it, which is the durable lesson: diff the newly built
   `sitemap.xml` against the LIVE site's `sitemap.xml`.** The build itself was green — 7200 routes,
   verify-build clean — and only the comparison against production showed −48/+1. A route COUNT
   alone would not have said which pages, and "the build passed" proved nothing. After the fix the
   delta was exactly **+1 `/notes/0.5.5c`, nothing lost**. Do this on every patch build.

⚖️ Also confirmed this run: the unique-crawl **staleness check said no re-crawl needed** (dat added
and removed zero uniques across both transitions), so the trade crawl was correctly skipped.
⚠️ A false alarm worth not repeating: I read `patch-notes.json` expecting `bullets`/`items` and
concluded the parser had broken on a new GGG layout — the schema uses **`entries`** (`text`/`depth`).
Check the shape before declaring a parser regression.

## ✅ Repo state 2026-09-13 — the review's TIER 1 + the sitemap fix SHIPPED AND PUSHED

**ui `156b35a`** (4 commits on `e5d669e`) · **assets `3354944`** (1 commit) · ext `f8f8125` untouched.
All three level with origin, trees clean. Pushed assets then ui; the ui push deploys via Workers Builds
(not watched, per convention). The pre-push `check` gate fired and passed. Assets was a comment-only change,
so **no CDN deploy was needed and the assets-first ordering rule did not apply**.
Gates green: `npm run check` (50 app + 96 worker + 54 script) and a real build, **7247 routes**, verify-build clean.

Built, all from [codebase-review-2026-09-13](codebase-review-2026-09-13.md):
- **`git gc --prune=now`** on ui + extraction. **ui 114 MB → 9.61 MiB, extraction 606 MB → 52.72 MiB**, one pack
  each, 0 loose. Purely local, remote untouched, no SHA changes. Do this again when `count-objects` drifts.
- `262e476` the dead **ProblemDetails** pipeline deleted (3 files + the `app.config.ts` interceptor entry).
- `231ecd7` a11y: **`scope="col"`** on the SortableHeader host (7 tables), **Space key** on keyword-line's
  `role=button` spans via a shared `activate()` that preventDefaults. ⚠️ **One change BEYOND the filed finding,
  flagged to the user:** the sortable `<th>` also carried `focus-visible:outline-none`, suppressing the global
  gold ring on a `tabindex="0"` element — removed, same defect class as the keyword-line one.
- `33cdc5f` **worker #11**: `getValidServiceToken` + its two db.ts helpers + `clientCredentials`/`CX_SCOPE` +
  `POLLER_ID_EXPORT`, ~100 lines. Plus **migration 0014**, ✅ **APPLIED REMOTE** and verified against
  `sqlite_master` (11.59 ms, no 7429): `service_tokens` and `idx_valuations_category` gone,
  `idx_valuations_snapshot` + `idx_sessions_expiry` intact. DB 3457 MB.
- assets `3354944` the `.gitignore` comment naming `exiledata-api/dat-export`.
- `156b35a` **sitemap `lastmod` now comes from the DATA, not the build clock**: the newest
  `extractedAt`/`generatedAt` across `data-src/*.json` (30 of 37 carry one). Verified by re-running the script
  against a real build: 7250 URLs stamped **2026-09-11** (the 0.5.5b extraction) on a site built 09-13.
  ⚖️ Site-wide, NOT per-section, deliberately: dating each URL from its own slice needs a route-to-source map,
  and `gen-sitemap.mjs` already carries the scar of a hand-kept route list that drifted (it advertised
  `/valuation` long after the rename to `/market`). Known cost: 7 hand-authored sources carry no provenance,
  so a change to only those does not move the date. Both guards hard-error rather than publish a plausible
  wrong date (no date found; a future date). **The per-page option, if it is ever wanted, is a committed
  route→{hash,date} manifest with chunk hashes stripped before hashing — the blocker is that CI cannot commit
  the refreshed manifest.**

⚖️ **`idx_sessions_expiry` was deliberately NOT dropped** though #11 listed it: the login flow it serves is live
code that is merely dormant, and an index on an empty table costs nothing. Recorded in 0014's own comment.

⭐ **The cost item in that batch is `idx_valuations_category`** — 3 columns rewritten on every row of every
hourly valuations upsert while serving zero reads, because nothing filters or orders by `category` and
`idx_valuations_snapshot` (0006) already covers the one `(realm, league)` query end to end.

## ✅ 2026-09-13 (later) — review findings #1 and #2 SHIPPED AND PUSHED

**ui `e35c677`** (2 commits on `156b35a`), pushed, level with origin; deployed by Workers Builds (not watched).
ext `f8f8125` and assets `3354944` untouched, so no CDN deploy and no ordering question.
`npm run check` green (56 app + 96 worker + 54 script), real build **7247 routes**, verify-build clean.
**Net −553 lines across 28 files.**

- `3fc15db` **`loadOnce`** beside `readTransferData` in `interceptors/data-transfer.ts`. Called as a FIELD
  INITIALISER, so the latch is a closure variable and ~25 `private xStarted = false` fields vanish. 35 loaders
  across 17 files migrated, incl. the three verbatim `loadSlice` generics (atlas/expedition/trials).
  ⭐ The real win is that the synchronous-hydration invariant SIX services restated in prose now has one
  implementation and a test (`load-once.spec.ts`, 6 tests): inlined data applies with `http.expectNone`.
- `e35c677` **`ViewStateService.restoreFor(prefix, id?)` + `bind(prefix, id, snapshot)`**; all 8 list pages
  dropped their `Router` injection (each injected it ONLY to ask `getCurrentNavigation()?.trigger`).

⚖️ **Deliberately NOT converted** (say why if re-proposed): the ~12 per-slug loaders (`loadMonster`,
`loadVersion`, `loadRoom`…) key a Map cache and guard a superseded response, a different problem than loading
once; and **`GuideService.load`, whose `started` latch is READ BY `loadLazy`** as a second loader's guard, so
moving the latch inside the helper would change behaviour or need a redundant flag.

⚠️ **A LATENT BUG THE CONSOLIDATION EXPOSED, preserved not fixed — the next obvious small task:** every
`HttpErrorResponse` carries a `message`, so `errorMessage(e) ?? 'Failed to load X'` ALWAYS takes the message
and **the friendly label has never once reached a user**; a failed page shows Angular's raw
`Http failure response for /data/…: 500 Server Error`. True in all ~40 original copies. Pinned with a test
that documents it. Fixing it reworded every error in the app, so it needs its own change and a UX call.
Update 2026-12-11: FIXED 2026-09-23 (ui `039cc4f`, `util/load-error.ts`), see that section above.

⭐ **Verified beyond the gates, worth repeating for any hydration-touching refactor:** 12 prerendered pages
spot-checked for real data-derived content (breach/sekhemas/chaos/expedition/vendor-recipes/stonefist/ritual/
delirium/atlas-maps/temple/notes/uniques), then `breach/index.html`'s `ng-state` script parsed to confirm
**`data:/data/breach/index.json` is still inlined (29.8 KB)**. That proves the whole chain: server read →
stashed → rendered → client applies synchronously. `verify-build`'s file count fell 12798 → 12797, which is
one lazy JS chunk fewer after deleting 553 lines; `htmlCount` held at 7248, which is the count that matters.

**Still unbuilt from the review, cheapest first:** the route-param→signal boilerplate (12 detail pages), the
tri-state tag filter, worker #10's three `CHUNK = 50` loops; then worker #4 and #12; then the 11 cheap
pure-module tests and #8.
Update 2026-12-11: route params (`util/route-param.ts`, ui `11d9a3e`, not `toSignal`), the tag filter (`e7c0cf9`) and
worker #10 (`15973a8`) SHIPPED 2026-09-23; worker #4 probed NOT live 2026-09-24; #12 FIXED (ui `b2075f2`). Still open:
the cheap pure-module tests and worker #8.

## ✅ Repo state 2026-09-11 — 0.5.5b SHIPPED AND PUSHED

**ext `f8f8125`** (`c2fc251..f8f8125`) · **ui `e5d669e`** (`3c5f872..e5d669e`) · **assets `a6288c3`**
(untouched). All three level with origin. Pushed ext then ui; the ui push deploys via Workers Builds
(not watched, per convention). Both pre-push gates fired and passed.

Gates green before pushing: extraction typecheck/lint/format + 120 tests; ui `npm run check`
(50 app + 96 worker + 54 script) and a REAL build — **7247 routes prerendered** (one more than 0.5.5,
the `/notes/0.5.5b` page), verify-build clean.

⚠️ **Assets needed NO CDN deploy** (no artPath moved: 2494 in, 2494 out, zero adds or drops), so the
usual assets-first ordering rule did not apply — push order was simply ext then ui.

**The patch itself is a no-op on game data** — `catalog-diff` reports 0.5.5 → 0.5.5b as *no changes*, and
25 of 31 regenerated files differ only in provenance. The six real ones: GGG renamed the `HitDamage`
glossary keyword id to `Hit` (a link id — no rendered text changed, and `Hit` IS in
keyword-popups.json so no tooltip lost its target), two support gems reworded, the Arbiter Fortress line
rewritten, and one Temple of Kopec quest step that matches a patch-notes bullet verbatim. No item class
was added or removed → **no route work**.

⭐⭐ **TWO REAL DEFECTS FELL OUT, both fixed and committed — read [liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md) before
touching any resolver constant:**

1. **The community dat-schema CAUGHT UP at 0.5.5b** (`schema:pull` 1535 → 1550 tables; `schema:check` 0
   missing columns; clip-to-width clips nothing on all 167 tables). That **retired the UltimatumModifiers
   override** — `expectRowWidth` hard-errored exactly as designed — and the retirement was VERIFIED, not
   assumed, by value-joining the new extraction against the 0.5.5 snapshot (122/122 rows, 100% on all 10
   columns). That join also independently confirmed the MapStats/MapStatValues alignment the 0.5.5
   override could only argue structurally. `schema-overrides.json`'s `overrides` array is now EMPTY, with
   both retirements recorded under a new `retired` key.
2. ⚠️ **The same catch-up silently INVERTED resolve.ts's hard-coded Emerald↔Sapphire compensation**, which
   would have shipped Time-Lost jewel grants backwards. Now DERIVED per run from the synergy-mod oracle.
   Nothing hard-coded can be right here: re-resolving an archived snapshot reads tables extracted under
   the OLD convention, so a constant is wrong for one side of every patch diff.
3. Also fixed, a pre-existing break from 2026-09-08 that nobody had hit: **`sync:ui` refused to run**
   because copy-catalog's newer `readShared()` helper was invisible to `catalog-inputs.ts`'s scan.
   monsters.json being REQUIRED is the only reason it failed loudly rather than dropping skilltree.json
   and catalog-changes.json from the mirror silently. Regression test added.

⭐ **Method worth repeating:** after a patch re-resolve, CLASSIFY the diff (strip `provenance`, compare
against HEAD, report "provenance only" vs real) instead of eyeballing it. That is what surfaced defect
#2 — four bases whose grants had SWAPPED rather than changed.

📌 Build identity: local Steam install buildid **25244054**, `Bundles2/_.index.bin` sha256-identical to CDN
**4.5.5.2** and different from 4.5.5.1.6. ⚠️ The GGG forum dates the 0.5.5b notes Sep 10 while the build
deployed Sep 11 UTC — **identify a build by the index hash, never by date.** Recorded in `manifests.json`.

## ✅ SHIPPED 2026-09-09 — the hosting sweep: 45% of all traffic was a redirect

**ui `77ac86e`..`3c5f872`** (2 commits), pre-push `check` green, deployed by Workers Builds. ext + assets
untouched, so no CDN deploy and no ordering question.
- `cbbb9cb` **`html_handling = "drop-trailing-slash"`** in wrangler.toml's `[assets]`. The default is
  `auto-trailing-slash` and Angular prerenders `skills` → `skills/index.html`, so `/skills` answered
  **307 → `/skills/`** while sitemap.xml publishes all ~7,250 URLs WITHOUT a slash and `page-title.service`
  builds the canonical tag from `router.url` (also no slash). **Measured on the zone: 307s were 461,480 of
  1,022,859 requests over 30 days = 45% of ALL traffic**, ~one redirect per HTML page view. Verified under
  `worker:dev` before push; the `_redirects` CSR shells and `run_worker_first` still work.
- `3c5f872` **favicon.ico** (16/32/48), generated in `scripts/brand-assets.mjs` by hand-writing the ICONDIR
  around sharp's PNGs. Was ~100 edge 404s/week from real browsers plus Googlebot/DuckDuckBot.

⭐ **A second analytics token now exists**, because account-owned tokens CANNOT hold zone analytics — see
[cloudflare-observability](cloudflare-observability.md) for the whole mechanism and the free-plan retention caps.

⭐⭐ **I REPEATED THE no-shrink D1 CLAIM THIS FILE ALREADY CORRECTS.** I told the user "D1 exposes no VACUUM,
so deletes free pages but do not shrink the file, so do rebuilds not DELETEs." **That is the exact claim the
2026-09-08 section below retracts** (`3839 → 1713 → 394 MB`; a whole-table DROP DID return the space). I even
inferred ~850 MB of phantom free pages from the gap between my row-size estimate and the reported size —
but the DB measured 3423 MB right after the rebuild and 3447 MB now, so that gap is my ESTIMATE being low,
not free pages. **Read this file's own corrections before restating a platform limit.**

### The 2026-09-09 findings the user SHELVED (recorded so they are not lost, not for re-pitching unprompted)

1. **D1 is 3447 MB / 10 GB.** `currency_snapshots` 7,891,608 rows (~1296 MB) + `idx_cx_pair_time` (~934 MB)
   is 65% of it, and the table is at its designed steady state (90.1 days wall, `CX_RETAIN_DAYS = 90`, only
   23k rows past the cutoff). Growth risk is LEAGUE COUNT, not time. Per-league: **Runes of Aldur 5,910,384
   (~1670 MB) + HC RoA 950,558 for a league that ENDED 2026-09-04** and that the site never renders (no
   league selector exists in `features/valuation`), because poe2scout still flags it `IsCurrent`.
   Options, in order: drop `item_prices` (~310 MB, one writer at `db.ts:677`, **zero readers**, migration
   0012 already stripped its `raw` + index); per-league retention (~1.9 GB, needs a policy call, safe
   because R2 is the record); intern have/want/league/realm to integer ids (~1.4 GB, keeps everything,
   ~172 B/row → ~77 B, but it is a 7.9M-row rewrite).
2. **`CxRederiveWorkflow` blew the 30s CPU limit** (2026-09-08 02:53, cpu p99 32.00s; first instance
   errored, the retry completed, no data lost). Root cause: **`cpu_ms` is documented as "maximum CPU time
   allowed per INVOCATION"**, and steps share an invocation until hibernation — the identical trap the file's
   own header already documents for SUBREQUESTS and fixed. `PACE = '10 seconds'` was meant to force
   hibernation; the Workflows docs say that transition "may not occur if the wait duration is very short".
   Fix is one line, `[limits] cpu_ms = 300000` (max 5 min); `subrequests` is configurable there too.
   ⏸️ User said "just leave it" 2026-09-09. Latent, not active: only a FULL rebuild reaches it.
3. **Token gaps still open:** Workers CI: Read (build failures invisible) and Billing: Read (spend
   invisible), both checkboxes in the existing account token.
4. Closed, do NOT re-investigate: the `/api` 504s (edge-side log lines with no client TLS; the worker
   returns 200 to every legitimate request and the served data is provably fresh), the bot-invented
   content 404s, `/valuation` 404ing (correct, renamed to `/market`), and `www` (user fixed it live).

## ✅ copy-catalog #4-#13 SHIPPED 2026-09-08 ~14:57 UTC — ui `eb6bd7b`, all three repos level with origin

`a1e4640`..`eb6bd7b` (7 commits) = copy-catalog findings #4-#13 and nothing else. Pre-push `check`
green (50 app + 83 worker + 54 script tests); deployed by Workers Builds. Five emitted files changed
(two real display-bug fixes — Requiem's ammo name, and the whitespace-eating magnitude rewrite that had
shipped on Vis Mortis and Keeper of the Arc) and the other 5398 are byte-identical. No asset ordering
question and no migration was involved. See [copy-catalog-review](copy-catalog-review.md).

## Repo state (2026-09-08 00:xx UTC) — BOTH production actions DONE AND PUSHED

**ui `d3e57de`** · ext `c2fc251` · **assets `a6288c3`** — all three level with origin, trees clean. Two ui
deploys went out via Workers Builds: 00:36 UTC (the league fix) and 01:13 UTC (the subrequest fix below).

✅ **The item_prices prune RAN** (`--remote --confirm --chunk=86400`): 1,648,272 → **1,591,602 rows**, all
56,670 midnight rows dropped (0 uncovered by price_daily), `raw` gone.
✅ **0013 APPLIED**, ui pushed, **`currency-rederive` triggered** — rebuild confirmed running on production
and every live `/api/currency/*` endpoint verified against the rebuilt rows (see below).

⭐⭐ **THE SIZE CLAIM I HAD REPEATED FOR TWO SESSIONS WAS WRONG. D1 DID RECLAIM — massively.**
`3839 MB → 1713 MB` (prune) `→ 394 MB` (0013's DROP TABLE). I had told the user twice, and written in
[worker-review](worker-review.md) / [local-dev-and-deploy](local-dev-and-deploy.md) / the script's own header, to *"EXPECT THE REPORTED SIZE NOT TO
FALL"* — measured from a LOCAL miniflare file where 71% of pages sat on the freelist. **Production D1 is not
that file.** A whole-table DROP returns the space. Don't repeat the no-shrink claim about remote D1; the
`VACUUM`/`PRAGMA freelist_count` SQLITE_AUTH facts are still true, the CONCLUSION drawn from them was not.

⚠️⚠️ **BOTH heavy DDL steps returned `7429 D1 DB storage operation exceeded timeout which caused object to
be reset` — AND BOTH HAD FULLY COMMITTED.** The response is lost, not the work. **So on a 7429 from a big
`DROP TABLE`, VERIFY `sqlite_master` + row counts BEFORE retrying — never re-run blind.** A blind re-run of
0013 would have dropped the freshly rebuilt data (its `DROP TABLE IF EXISTS` is not safe twice). Consequences
handled: wrangler HAD recorded 0013 in `d1_migrations` (a hand INSERT hit a UNIQUE violation, which is how I
found out), but the prune script had NOT recorded 0012 and its `!hasRaw && dailyRows===0` early exit made
that unrepairable by re-running — **fixed in `3e7b075`** (bookkeeping now runs on both paths).
`db:migrate:status -- --remote` now reports 13/13, 0 pending.

✅ **FULLY VERIFIED ON PRODUCTION (02:00 UTC tick, the first clean harvest on the new schema):**
`poller_state.cxapi` advanced to 1788829200 at 02:00:25, `board_cache.flips` re-precomputed at the same
hour for the primary league, 6 leagues stored. (`board_cache.pairs` stays stale at the previous hour — by
design, worker #6 removed that precompute.) ⚠️ The 01:00 tick had left NO trace and that was a false alarm:
the cursor only advances after an hour is actually processed, and the feed publishes an hour after it
closes, so "nothing new to fetch" is indistinguishable from "didn't run" — don't read a still cursor as a
failure.

✅ **THE REBUILD COMPLETED** (workflow `56a9f7e6…` ✅ Completed, 02:17→04:09 UTC ≈ 1 h 52 m):
**7,867,124 rows over 2,162 hours** — the full 90-day window — from 2026-06-10 01:00 to 2026-09-08 03:00,
all labelled. Database **3423 MB** (started the evening at 3839 MB, so a month more history across SIX
leagues than before, in less space than the single unlabelled league used).
⚠️ **A plain `COUNT(*)` over that table now takes 92 s** (7.87M rows scanned). That is the concrete
argument for the rollup, and it confirms the standing note that `/currency/:currency/history?window=all`
is the most expensive read in the worker — whatever rollup lands should give it a bounded source.

⭐ **The per-league totals are themselves the correctness proof.** After ~1 h of rebuilding: **Runes of
Aldur 1,573,142 rows from 2026-08-08** (a full month of hourly history for the league that previously had
ZERO rows) · Standard 214,070 · **Forbidden Rites 158,318 rows starting 2026-09-04 22:00 — exactly when
that league launched** · HC RoA 145,810 · HC FR 23,262 · Hardcore 284 (a nearly-dead permanent market,
correctly tiny). A rebuild that invented rows would not reproduce a league's launch timestamp from the
archive's own per-market labels. Live endpoints also verified: `/currency/leagues` (primary Forbidden
Rites, 12 leagues), `/currency/pairs?league=Runes of Aldur` (330 currencies), and a real per-league
Divine→Exalted history series (502.6 → 484.5 over 24 h).

⭐ **The league fix, verified locally before commit** (full account in [currency-analytics-rollup](currency-analytics-rollup.md)):
a real 6-hour harvest stored **29,330 rows across 5 leagues** (Forbidden Rites 16,872 · Runes of Aldur 7,300
· HC FR 2,874 · Standard 2,174 · HC RoA 110) where the old code stored one league or zero; then the R2
replay reproduced **identical per-league counts**, which is the strongest available proof the archive
rebuild equals the live derivation. poe2scout confirmed **four leagues flagged `IsCurrent`** and exactly one
`is_primary`. ~4,888 rows/hour vs ~2,535 before.

### ⭐ THE PENDING LIST as of 2026-09-08 (nothing is mid-flight; no production action is owed)

1. **The currency analytics ROLLUP** — the feature the league fix was blocking, and the user's original
   goal (*"suggestions on what moves to make in the currency market based on historic data"*). Now
   unblocked: D1 holds labelled per-league hourly rows and R2 holds everything. Open design choices, none
   decided: D1 rollup vs Parquet-in-R2, hourly vs daily grain, which leagues. See
   [currency-analytics-rollup](currency-analytics-rollup.md) → "What is actually missing".
   Update 2026-12-11: SHIPPED 2026-10-05/06 (`cx_daily`, ui `eadc0d7` + the outlook), see that section above.
2. **Worker #4** — delisted/stale valuation rows never leave the snapshot (`upsertValuations` only
   upserts). PLAUSIBLE, not confirmed; the visible residue was 1,092 Runes of Aldur rows frozen at
   2026-09-04 sitting next to live Forbidden Rites ones. Update 2026-12-11: probed 2026-09-24, NOT live
   ([worker-review](worker-review.md) #4).
3. **Worker #8** — no test touches a route, a SQL string, or either Workflow. Partly addressed for the
   currency path this session (`cxRederive.test.ts` covers the rebuild incl. a batch-sizing regression),
   so re-scope before starting rather than taking the filed wording.
4. ✅ **copy-catalog #4-#13 are DONE AND SHIPPED 2026-09-08** — ui `a1e4640`..`eb6bd7b`, 7 commits.
   ALL 13 findings are now built; don't re-propose any of them. Two live display bugs fell out that the review had judged
   harmless or hadn't seen (Requiem's ammo name; `invertNegativeMagnitudes` eating the space before a
   mid-line magnitude, which had shipped on Vis Mortis and Keeper of the Arc) — so **5 emitted files
   changed and the other 5398 are byte-identical**. Full detail + the three review claims that were wrong
   in [copy-catalog-review](copy-catalog-review.md).
5. ✅ **poe2scout timeouts/downtime are HANDLED 2026-09-08** — ui `77ac86e`, committed, **NOT pushed**
   (Update 2026-12-11: pushed; it is on origin/main and the 2026-09-09 push range `77ac86e..3c5f872` starts at it).
   Every upstream GET has a 10 s deadline, transport failures retry, and the hourly cx harvest falls back
   to `cx_leagues` + the `(PL…)` private-code filter instead of losing the hour. ⚠️ The relaxed filter is
   deliberate — see [league-rollover](league-rollover.md) §1b before touching it. +13 worker tests (83 → 96).
6. **Small/parked:** a `derive:all` script for the six-step offline tail (Update 2026-12-11: BUILT as
   `npm run crawl:post`, ext `01d331c`); `worker/src` camelCase vs the
   app's kebab-case; [extraction-code-audit](extraction-code-audit.md) residual refactors (value uncertain — ask). Also possible
   but not built: a cx status surface (the harvest logs `leagueSource`, but nothing exposes "poe2scout has
   been down for N hours" the way `/valuation/status` does for the valuation side).

⚠️ Re-derive any of these from `git log` + the feature memories before pitching — this file's own history
records three separate times a "NEXT ON DECK" list here turned out to be already-shipped work.

⚖️ **Worker #7 is DECIDED, not pending: migrations stay MANUAL.** Don't re-propose automating them; the
answer is `npm run db:migrate:status [-- --remote]` + the direction-dependent ordering rule. See
[worker-review](worker-review.md) #7.
`7f330bc` is pushed and **verified live in the data**: item_prices rows through `sampled_at 1788732029`
carry `raw`, everything from `1788735629` on has it NULL (11,400 rows), and midnight/daily rows are frozen
at 56,670 (newest 2026-09-04). So the blob growth has STOPPED; observed slope already ~halved.

⏳ **NOT DONE — needs the user's word:** `node worker/scripts/prune-item-prices.mjs --remote --confirm`
(dry run is clean: 1,631,161 rows, 56,670 midnight all covered by price_daily, db 3803 MB). It reclaims the
71 days of ALREADY-accumulated blobs. ✅ **DONE 2026-09-07** — and the size DID fall (3839 → 1713 MB),
contradicting the "expect no shrink" warning this line used to carry; see the correction at the top and in
[local-dev-and-deploy](local-dev-and-deploy.md).

## Repo state (2026-09-05) — the code-review tier's TOP SIX are SHIPPED AND PUSHED (ui `be7db0b`)

All three level with origin: **ui `be7db0b`** · ext `c2fc251` · assets `95f1f95`. Pushed 2026-09-05 with
the pre-push `npm run check` green; the ui push deploys via Workers Builds (not watched, per convention).
- `9b5084f` worker #1/#2/#3 (league pick · realm validation · harvest concurrency lock) → [worker-review](worker-review.md)
- `be7db0b` copy-catalog #2/#1/#3 (22 gem videos · the 33 bare catches · 1.2 s off the run) → [copy-catalog-review](copy-catalog-review.md)
Both DONE sections carry the live-run findings, which is where the value is; **all six were re-verified
against the code first and every one was real** — unusual for this backlog, and worth noting the reviews
that produced them demanded a file:line anchor plus a statement of how each was checked.
**Next in the tier: the cost items** — worker #5 (`item_prices` write-only, no retention on any table) and
#6 (`/currency/pairs` precomputed hourly for no reader), then copy-catalog #4 onward. Both worker items are
D1-metered writes, so they cost money every hour they stay.
Update 2026-12-11: all done 2026-09-06..08 (worker #5 ui `7f330bc` + the remote prune, #6 ui `d2195ef`,
copy-catalog #4-#13 ui `a1e4640..eb6bd7b`).

⚠️ **This file records DECISIONS and TRAPS, not status.** Status rots — three separate times a "NEXT ON
DECK" list here turned out to be entirely dead work (a homepage redesign already shipped, a Uniques Phase 2
shipped a month earlier, a Skills pass closed the session before). **Re-derive candidates from `git log` +
the feature memories before pitching one.**

## Repo state (2026-09-05 LATEST) — the unique-crawl tier SHIPPED AND PUSHED (ui 2d1fbf0 · ext c2fc251 · assets 95f1f95)

All three level with origin. The ui push deployed via Workers Builds. Assets was docs-only, so no CDN deploy
was needed. 15 commits went out together: the dev-loop review that had been held, plus the whole unique-crawl
tier below.

### ✅ DONE 2026-09-05 (was NEXT TASK): the unique trade crawl improvements + the FIRST TARGETED CRAWL (0.5.5 bucket now exists)
PUSHED 2026-09-05: ext `fd15c80` code + `d4da1b1` data, then `7f6d63b` diff-history fixes + `5c47551` the 0.5.5
bucket + `c3a90d2` re-derived data; ui `506b86b` + `b1a3228` data-src syncs.
Build items 1, 2, 3, 4 and 7 all shipped, plus `archive --since/--plan`. **Full account in
[unique-crawl-pipeline](unique-crawl-pipeline.md)'s 2026-09-05 BUILT section and `UNIQUE-CRAWL-DESIGN.md`.** Headlines: full crawl
1.9 h → ~45 min (per-policy limiters read from live headers); 0.5.4d→0.5.5 targeted set = **25 uniques not
469**; failures now exit 1. ⚠️ **And a live data bug fell out of it: `item.mutated` is a cultivation-CAPABILITY
flag, not a "was cultivated" flag, so the derive's filter was wrong in both directions and Hateforge shipped
2 of its 5 mods.** Fixed and re-derived.
**Sunsplinter is DONE too** (ext `c2fc251`, ui `2ec1b85`+`2d1fbf0`): two dat-derived permutation pools, plus a
GENERAL guard — `classify` now reports `shattered` stats (present on ~every listing yet dropped from `fixed`), the
one loss class that used to print nothing. Adonia's Ego is the only DEFERRED unique still open, and the guard
proves it is NOT that bug. **Still NOT done:** (6) one `derive:all` script for the six-step offline tail
(Update 2026-12-11: BUILT as `npm run crawl:post`, ext `01d331c`).
**The 0.5.5 crawl IS DONE** (user asked for it 2026-09-05 despite my league-age caveat; ext `5c47551` bucket).
25 crawled + 444 carried in ~4 min, exit 0. My caveat was weaker than I first stated it: a TARGETED crawl
barely exposes itself to league age, since the carried snapshots are untouched and 18 of 25 targets had zero
listings anyway. ⚠️ It found **two more traps** (the diff file destroying patch history; a sampling fix
diffing as a game change) — both fixed, both in [unique-crawl-pipeline](unique-crawl-pipeline.md). A LATER re-crawl once the league
matures is still worth it for sample depth; run `archive --since --plan` first, as always.

### (superseded) NEXT TASK (agreed 2026-09-05): the unique trade crawl. ASSESSMENT DONE, nothing implemented yet
User's words: *"our unique scanning processing … can take a long time, so we'd like to reduce the number of queries if
possible. I think there are other gaps we might find as well."* The crawl is `resolve-unique-mods.ts archive` in
`exiledata-extraction/dat-export/` (network, trade2 API, `POE_COOKIE`/`POE_LEAGUE` from `.env`, refreshed by the user
2026-09-05 for Forbidden Rites). **The measured findings live in [unique-crawl-pipeline](unique-crawl-pipeline.md) (2026-09-05 section), read
them before touching the code.** Headline: the crawl is THROTTLE-bound (1040 requests at a self-imposed 45/300 s ≈ 1.9 h),
and the throttle pools search + fetch although GGG rate-limits them SEPARATELY, so one limiter per policy alone gives
~40 min. The recommended build list, in order: (1) per-policy limiters driven by the `x-rate-limit-*` headers, (2) search
with `mutated:false`, (3) `archive` collects + retries + lists failures and exits 1, `--refetch-empty`, refresh stat
templates every run, (4) narrow the deepen-to-20 trigger to pool categories, (5) the Sunsplinter rolled-as-fixed
classify fix (offline; the site shows 1 of 7 mods), (6) one `derive:all` script for the six-step offline tail, (7) doc +
`staleness` message: value retunes ARE in the dat. **Decision still owed by the user:** a targeted `archive --since <bucket>`
(dat Uniques delta ∪ carriers of changed `Unique*` affixes ∪ patch-note-named uniques, ~4 searches for 0.5.5) means
carried-forward snapshots in a bucket; round 2 showed nothing downstream reads `listedTotal`/`sampled`, so the cost is
archive-internal only.
Two backlog notes here were WRONG and are corrected in the pipeline memory: `extended` is 0.6 MB, not the bulk (the
pretty-print is); and mod-VALUE retunes ARE visible in the dat (changelog Affixes section, which unique-retunes.ts already
reads). Still true: `staleness` not in any hard gate; `/uniques/changes` unbuilt. Do NOT crawl 0.5.5 yet: staleness says no
delta, the six affix changes are wording only, and the league is 3 days old (thin samples).
The dev-loop items 1 to 4 that were assessed but not done (Workers Builds command with `npm run check`, a post-deploy
smoke script, git-based assets deploy, a serve config against the live CDN) are parked, not dropped.

### ⭐ TODO candidates from the 2026-09-05 code reviews (assessed, verified, NOT built): [copy-catalog-review](copy-catalog-review.md) + [worker-review](worker-review.md)
Update 2026-12-11: every item listed below has since been BUILT (worker #1-#3 ui `9b5084f`, #5 `7f330bc`, #6
`d2195ef`, #7 decided manual; all 13 copy-catalog findings). What is still open lives in [worker-review](worker-review.md).
Both lists are ranked inside their files with file:line anchors. The ones that protect production or fix a live loss:
- **copy-catalog:** 22 gem tutorial videos never shown (`heroVideoFor` matches skillName only; ammo + skeletal minion
  names differ); 33 bare `catch {}` that turn a malformed input into "file absent" (the `unique-mods.json` one logs
  nothing and would drop 438 uniques); 5-line `Promise.all` on writes saves ~1.3 s of the 4.8 s run; zero tests on its
  pure helpers.
- **worker:** `currencyExchange.ts:214` still uses `find(IsCurrent) ?? leagues[0]`, the pattern the 0.5.5 incident
  replaced with `pickCurrentLeague`; `?realm=` reaches a D1 write unvalidated and defeats the edge cache; the valuation
  Workflow has no per-hour lock; `item_prices` is write-only and nothing has retention; migrations ride outside the deploy;
  `/currency/pairs` precomputed hourly for no reader and `/currency/:currency` returns null refValues.
Order after the crawl work: worker #1, #2, #3 (small, production-facing) → copy-catalog #2, #1, #3 → the cost items.
✅ **RE-VERIFIED 2026-09-05 (post-crawl), so this tier does NOT need re-costing before starting** — the usual
"half the backlog is wrong on inspection" trap does not apply here, these three were checked against the code:
`worker/src/currencyExchange.ts:214` still reads `leagues.find((l) => l.IsCurrent) ?? leagues[0] ?? null`, while
`worker/src/poe2scout.ts:339` already holds the `pickCurrentLeague` replacement AND a comment recording why
(four leagues were flagged IsCurrent at the 0.5.5 launch) — so this is a known-live bug with its own fix sitting
unused next to it; `worker/src/index.ts` has FIVE unvalidated `c.req.query('realm')` sites (471, 493, 510, 535,
571); `scripts/copy-catalog.mjs:2279` calls `heroVideoFor(b.gem?.skillName)`, matching on skillName only.
⚠️ Note the worker path is `worker/src/currencyExchange.ts`, NOT `worker/src/routes/` — there is no routes/ dir.

### ✅ DONE 2026-09-05 (was NEXT TASK): dev / build / deploy review. COMMITTED, NOT PUSHED (ui aad63f1 + ba72181 · ext 5465f6b · assets 894470c + 95f1f95)
Item 5 (one canonical copy) done as the second pair of commits: both CLAUDE.md files keep the binding rule plus a
pointer; DEVELOPMENT.md holds the live-vs-restart table and the port trivia.
Framing was "static site generation vs the dev server not running the latest code". Every finding was VERIFIED
against the running server, and two of the three staleness rules in memory turned out to be WRONG:
- **The one real bug:** `server-data.interceptor.ts` cached parsed /data bodies for the process lifetime, so under
  ng serve a re-staged catalog rendered OLD data for as long as the server ran while the raw /data file was fresh.
  FIXED (revalidate on mtime + size). The 2026-09-04 note "ng serve snapshots public/ at startup" was wrong:
  public/** is served from disk per request, new files included.
- **"Routes array needs a FULL ng serve restart / NG04002" (CLAUDE.md since 2026-07-14) did NOT reproduce:** a new
  route rendered server-side in 4 s; the pushed reload + a client-side popstate nav matched it (playwright, real
  Chrome). RETIRED from both CLAUDE.md, DEVELOPMENT.md and memory.
- **HMR turned OFF** (`serve.options.hmr: false`): template HMR was the source of every stale-template-vs-new-class
  phantom (07-22, 08-01). Every save is a full reload (~4 s); verified in the server log ("Page reload sent", no
  "Component update sent").
- `dev:status` now prints **RESTART NEEDED** (a startup-only input changed after start: angular.json, package*.json,
  tsconfig*, app.config*, app.routes.server.ts, main*, server.ts) and **public/data STALE** (data-src newer than the
  stage). Extraction's `sync:ui` re-stages public/data itself (`--no-stage` to skip). `watch` writes dist/watch.
- **Real `npm run build` after the interceptor change: 7246 routes prerendered, verify-build clean** (the change runs in the prerender too).
- Considered and DROPPED (don't re-propose): a skip-if-fresh stamp for copy-catalog (it takes 4.5 s); an
  auto-restarting ng serve wrapper (the status flag is enough); `ng build` in pre-push (deliberately absent,
  a failed Workers Build leaves the running deployment in place).
⚠️ **Push order when asked:** assets (docs only, no CDN deploy needed), ext, then ui (a ui push IS the live deploy).

ui `95aca31` = the endgame split (#5). Backlog #4 was a false premise (see Next candidates). **The numbered backlog is
now EMPTY**; what remains are the [extraction-code-audit](extraction-code-audit.md) residual refactors (temple rich-text parser +
duplicated `clientString()`, resolve.ts gem lift, resolve-unique-mods split, `_Ndp` rounding) — value uncertain, ask.

All three level with origin. ext `b85c821` schema re-pin + table catalog; `8ef3b0d` provenance records the EXTRACTED
build (see [extraction-code-audit](extraction-code-audit.md) for the live-manifest trap) + re-extract at Steam 25137103 (167/167 identical);
`e82d1bb` sync:ui scans copy-catalog. ui `b4433d2` data-src re-stamped + gold.json dropped (never read). **Next:
backlog #4 (/uniques list keyword tooltips) and #5 (features/endgame split)** — verify framing first.

### (superseded) Repo state 2026-09-05 night — 0.5.5 residuals shipped (ui 59d7a51 · ext f78705e)

All three repos level with origin. ui got two commits (23e9ac9 the /chaos/modifiers rarity payout, 59d7a51 the
data-src sync, byte-identical to extraction data/); ext got a 4th commit f78705e (patch notes: 0.5.5 Hotfix 5).
Build label SETTLED: the forum shows five "0.5.5 Hotfix N" threads on Sep 4 and no lettered release, so Steam
build 25135147 IS plain 0.5.5 and versionLabel stays. Real build verified: 7246 routes, payout line prerenders in
game wording (115 spans), moved atlas anchor live. Next tier (agreed): sync-ui-data FILES derivation, schema:pull,
then backlog #4/#5.

### (superseded) Repo state 2026-09-05 evening — extraction committed (3 commits); ui half was dirty

**extraction `191658c`** (local, 3 ahead of origin `99b92c7`) · **ui `cc38fc9` + a DIRTY tree** · **assets `ea0ba16`**.

The three extraction commits, split by file (two mixed files were staged as intermediate versions):
- `3fdb484` — the morning's Ultimatum MapStats recovery (schema-overrides/-patch, config MapStats columns,
  resolve-ultimatum mapStats, re-taken 0.5.5 snapshot).
- `42f7615` — the dat-export refactor from [extraction-code-audit](extraction-code-audit.md) (59 scripts, art-set.ts, resolve-all.ts,
  tables.test.ts, util.test.ts, skill doc, DATA-TABLES.md). ⚠️ **The Queen of the Forest fix
  (resolve-ritual `runeforgeTier` preference) landed INSIDE this commit**, not in `3fdb484` — I attributed
  that file's whole diff to the refactor when splitting. Content is right; attribution is off by one commit.
- `191658c` — data/ regenerated by `npm run resolve:offline` (first run of resolve-all) + `npm run snapshot`.
  Only provenance changed for base-items/affixes; ultimatum gained mapStats; cultivation/stonefist were still
  stamped 0.5.4f (the old chain never ran them); 4 atlas slugs moved to the `-s-` form.

⚠️ **Provenance now says Steam build 25135147 under versionLabel "0.5.5".** The install updated overnight
(was 25132598) and Client.txt shows the game last launched at 0.5.4e, so nothing local can say whether
25135147 is plain 0.5.5 or a lettered hotfix. **Check the patch-notes forum before pushing**; a wrong label
means a 4th extraction commit (bump `versionLabel`, `resolve:offline`, `snapshot`).

### ✅ DONE 2026-09-05 night — was NEXT TASK: ship the UI half of the 0.5.5 residuals
The ui tree is dirty with the morning's work: `data-src/ritual.json`, `data-src/ultimatum.json`,
`scripts/copy-catalog.mjs`, `features/endgame/chaos-modifiers-page.{html,ts}`, `features/endgame/trials.models.ts`
(the `/chaos/modifiers` rarity-payout line). Steps: (1) settle the build label above; (2) `npm run sync:ui`
in extraction so data-src picks up the regenerated data (atlas slugs, cultivation, stonefist, provenance);
(3) `node /c/dev/exiledata-ui/scripts/copy-catalog.mjs`; (4) real build (`npm --prefix /c/dev/exiledata-ui
run build`) and look at `/chaos/modifiers` + one atlas anchor; (5) commit both repos, push only when asked
([hold-pushes-until-asked](hold-pushes-until-asked.md)). Assets untouched (no artPath changed).

After that, from [extraction-code-audit](extraction-code-audit.md) residuals: `sync-ui-data.ts`'s FILES list is hand-synced with
copy-catalog.mjs (derive one from the other); then backlog #4/#5 below. `npm run schema:pull` is due
(vendored schema stale for Mods/WorldAreas; enums verified matching).
Update 2026-12-11: both done 2026-09-05 night (ext `b85c821`..`e82d1bb`, [extraction-code-audit](extraction-code-audit.md)).

## Repo state (2026-09-04) — 0.5.5 FORBIDDEN RITES SHIPPED AND PUSHED (first league rollover)

**ui `cc38fc9`** · **extraction `99b92c7`** · **assets `ea0ba16`**. All three level with origin, all
gates green, deploy verified live on exiledata.com. Assets deployed to the CDN first, then ui pushed
(Workers Builds). Full account in [league-rollover](league-rollover.md); the schema half in [dat-schema-drift](dat-schema-drift.md).

⚠️ **Shipped in two waves — the second was a user-reported defect.** The league work landed at
ui `24c8fee` / ext `f0b2a69`; then the user found `/notes/0.5.5` showing **"nice!"** as the entire patch
notes, which turned out to hit EVERY league launch back to 0.2.0 (a second GGG post layout the body
parser didn't know). Fixed and re-shipped at the SHAs above. See [patch-notes-feature](patch-notes-feature.md) — and the
process lesson, which is that I had seen and written down that exact symptom hours earlier and worked
around it instead of chasing it.

The blocker was **not** the league — it was that the community dat-schema is BEHIND at every content
patch and 7 of our 168 tables had changed layout. There is now a version-gated override mechanism
(`schema-overrides.json` + `schema:patch` + `schema:verify`, wrapped as `extract:tables:patched`).

## Repo state (2026-09-05 morning) — both 0.5.5 residuals CLOSED (extraction half COMMITTED that evening, see above)

Extraction half now in `3fdb484` (+ the QotF fix in `42f7615`); the **ui** half (data-src ×2, copy-catalog,
chaos-modifiers page ×2, trials.models) is still dirty and is the NEXT TASK. (Update 2026-12-11: shipped that night,
ui `23e9ac9` + `59d7a51`.)

### ✅ UltimatumModifiers MapStats/MapStatValues — RECOVERED, and never misaligned

Restored to config, and **the previous session's reasoning for dropping them was wrong twice over**:
they sit at their schema offsets (unmoved), and 0.5.5 POPULATED them — 118 of 122 rows. The proof is
structural, not a value-join: on row 0 the three tail arrays chain contiguously through the variable
section (`MapStats@183` count 1 ptr 402 → `MapStatValues@199` count 1 ptr 418 = 402+1×16 → `MapMods@215`
count 0 ptr 422 = 418+1×4). A wrong offset does not produce three arrays that tile the section exactly.
Independent oracle: the 13 stat ids match the modifier NAMES row-for-row (Wager of Mystery ↔
`offered_modifiers_hidden` + `offered_rewards_lucky`). And 0.5.4f was **not** "empty on every row" —
`MonsterBuffRareMonsterMods` carried the same two ids there, which alone would have aligned it.

⭐ **The lesson: "empty last patch, non-empty now" is a GAME CHANGE, not evidence of misalignment.**
Dropping a column because its values look surprising discards real data silently.

Shipped from it: the item-rarity payout now renders on `/chaos/modifiers` as an emerald reward line in
the game's own wording (115 spans, via stat-translations) — the risk/reward half of every Trial
decision, never previously in our data. Detail in [dat-schema-drift](dat-schema-drift.md).

### ⚠️ `schema-patch` could NOT detect upstream catching up — fixed

Upstream dat-schema has now shipped the 0.5.5 `Mods` column (same 16B, same offset 238), and
`schema:patch` **still applied our override and double-inserted it** (693B → 709B). The anchor check is
structurally blind to this: `insertAfter`'s `expectOffset` measures where the ANCHOR ends, and the
anchor sits BEFORE the insertion point, so it reads identically either way. Every override now carries a
required **`expectRowWidth`** and schema-patch.ts hard-errors on a mismatch. The `Mods` override is
DELETED; only the UltimatumModifiers one remains. ✅ Verified equivalent: re-extracting all 168 tables
gave **167 byte-identical**, only UltimatumModifiers differing. (`WorldAreas` also stopped clipping —
upstream's 736B row now matches the file, which is exactly what clip-to-width had been achieving.)

### ✅ Queen of the Forest — FIXED, and it was never user-visible

All 10 unique bounties now show plain base types. ⚠️ **But the framing below was wrong:
`reward.itemClass` is not rendered on ANY page** — three `itemClass` uses exist in `src/**/*.html` and
none is a ritual bounty. So it was data-only, not "one label on one page". **I costed its visibility
from this file's own note instead of grepping the templates; a field being in the data is not evidence
that a page shows it.** No other resolver is affected (cultivation/stonefist key a different source;
copy-catalog's `uniqueRouteByName` collapses tiers per view before keying).

**Root cause (confirmed, not guessed):** `unique-items.json` holds TWO records named "Queen of the
Forest" — the ordinary one (`baseType: "Smuggler Coat"`) and its runeforged variant
(`runeforgeTier: "runemastered"`, `baseType: "Runemastered Smuggler Coat"`, with `runeforgedFrom`
pointing back at the ordinary one). `resolve-ritual.ts` builds `uniqueByName` **first-wins**
(`if (u.name && !uniqueByName.has(u.name))`) and the variant sorts first.

**Fix (APPLIED 2026-09-05):** prefer the record with no `runeforgeTier` when populating `uniqueByName`
— replace an existing entry when `existing.runeforgeTier && !u.runeforgeTier`.

## Repo state (2026-08-26, earlier-still) — the .csd duplicate-stat-block fix SHIPPED AND PUSHED

**ui `b831bc9`** · **extraction `5ccaa48`** · **assets `66ca22f`** (still untouched). All three level with
origin. Two commits: extraction `5ccaa48` (`csd-dedupe.ts` + 8 tests + regenerated data), ui `b831bc9`
(the data-src sync). Gates green before each push (77 extraction tests, up from 69; ui pre-push
`npm run check`); build verified at 7217 routes with **zero superseded wordings across all 7218 pages**.
Full findings in [csd-duplicate-stat-blocks](csd-duplicate-stat-blocks.md) — including the ⭐ symptom (one mod showing two wordings
for sibling lines = OUR pipeline) and a **deferred patch-diff consequence at the next snapshot**.

⚠️ **Found on the way, NOT fixed, worth a look:** re-running the full `resolve` chain also produced three
unrelated changes I reverted rather than ship blind — a refreshed live-trade snapshot in
`unique-items.json` (`extractedAt` 08-13 -> 08-26), today's zero-span affix fix finally reaching
`delirium.json` (a real improvement, just unrelated), and **`ritual.json` relabelling Queen of the
Forest's base as "Runemastered Smuggler Coat"**. That last looks WRONG: the field holds base types
(Mageblood -> "Utility Belt"), so a rune-forged tier is leaking into the reward's `itemClass`. It
reproduces on any `resolve:ritual` run, so `data/ritual.json` on disk is older than the resolver code.
**→ CONFIRMED AND NOW SHIPPED 2026-09-04 — root cause + fix in the newest repo-state section above.**

## Repo state (2026-08-26, earlier) — Way of the Stonefist SHIPPED AND PUSHED

**ui `95203a0`** · **extraction `87d4a8a`** · **assets `66ca22f`** (untouched — no art changed). All
three level with origin. Same session, after the cultivation work below. Three commits: extraction
`87d4a8a` the resolver + authored source; ui `27def4f` the data-src vendor, `95203a0` the two surfaces.
Real build verified BEFORE pushing: **7217 prerendered routes**, verify-build clean, both repos' full
gates green (extraction 69 tests; ui pre-push `npm run check`).

Shipped surfaces: `/stonefist` browse page + a section on the 37 unique glove detail pages.
**Detail, the id-convention findings, and the near-miss bug are in [stonefist-mod-transforms](stonefist-mod-transforms.md).**
⭐ The one lesson worth carrying: **a guard that RE-DERIVES what you bound catches errors the output
can't show you** — my first binding displayed perfectly while referring to the wrong mod ids.

Parked deliberately (user's call): the missing desecrated glove affix, and the 383-row ordinary glove
transform table (validated, unbuilt).

## Repo state (2026-08-26) — Vaal Cultivation + 2 renderer fixes SHIPPED AND PUSHED

**ui `e5824d8`** · **extraction `c8e3035`** · **assets `66ca22f`** (untouched — no art changed, so
nothing to extract or deploy). All three level with origin. The ui push deploys via Workers Builds;
the extraction push deploys nothing. Both repos' full gates green before each push (extraction 69
tests + typecheck/lint/format; ui pre-push `npm run check` = 116 tests). Real build verified first:
**7216 prerendered routes**, verify-build clean.

Five commits. Extraction: `6ee79b0` the two stat-render fixes, `bb46573` the cultivation resolver,
`c8e3035` the derive reading `item.mutated`. UI: `c3db186` the data-src refresh, `e5824d8` the
detail-page section.

**What shipped, and where the detail lives:**
- **Vaal Cultivation for 48 uniques** (191 pool members) → [unique-pools-and-cultivation](unique-pools-and-cultivation.md) has the
  architecture, the dat findings, and the authoring traps. The enumeration question the user asked me
  to double-check turned out to have a real answer in the dat.
- **Two mod-text renderer bugs** → [affix-zero-spanning-range-bug](affix-zero-spanning-range-bug.md). The zero-spanning one was latent;
  the bare-`{}` one was LIVE on `mods/quiver.json` and `mods/amulet.json`.
- **A new open lead** → [stonefist-mod-transforms](stonefist-mod-transforms.md), found because the user recognised the mechanic
  from a mod-id prefix I had misread.

⚠️ **The session's through-line: five of my own claims were wrong and had to be corrected mid-flight** —
"the crawl is a per-patch obligation" (user corrected), "no enumeration signal exists" (there is one),
"the 31 unmatched dump lines are wrapping artifacts" (they were our own renderer bug), "live pages show
the wrong direction" (that bug was never served), and "only Facebreaker has a dedicated 28-mod subset"
(Facebreaker is Stocky Mitts; those 28 are Stonefist transforms). **Every one was caught by checking
rather than by reasoning further.** Verify before asserting, and re-verify before repeating.

## Repo state (2026-08-12) — 0.5.4f SHIPPED AND PUSHED

**ui `399bae9`** · **extraction `88482d5`** · **assets `c2cc335`** (untouched — no artPath changed, so
there was nothing to extract or deploy). All three level with origin. Two ui deploys went out via
Workers Builds: `142488e..09b111a` (the 0.5.4f catalog) and `09b111a..399bae9` (the StateNote sweep +
dead-token cleanup). Pre-push gates green every time (extraction 66 tests, ui 116).

**The 0.5.4f patch update (CDN build 4.5.4.9) is a NO-OP on game data**, exactly as the user predicted:
`0.5.4e → 0.5.4f: no changes` in every diffed section, base items 0/0/0 with an identical artPath set,
and the GGG notes are bug fixes only. What actually changed: patch notes (57 versions / 245 threads),
the changelog gaining the transition, and provenance blocks. Routine per-patch details now in the
`catalog-extraction` skill; the traps worth remembering:

1. ⚠️ **The `backfill:chain --stale` left in flight at the last compaction HAD completed** — its output
   was sitting uncommitted, and it also **deleted 62 resolved files from 0.5.4d/0.5.4e** via the
   `catalog-snapshot` rmSync trap. Repaired and committed as `2323c9d`. ✅ **`backfill:chain`'s guard is
   NOT broken — I checked the source and it detects the deletions, prints them and exits 1, with a
   `--restore` flag that git-checkouts them.** The interrupted session simply ended before anyone acted
   on it. **So: run it as `npm run backfill:chain -- --stale --restore`** — CONFIRMED working on the
   2026-08-13 run: it deleted 104 tracked files and restored all 104 (`✓ restored all 104 from git`),
   leaving 0 deletions. ⚠️ **`--restore` does NOT fix `_meta.json`** — the `resolved` arrays are still
   rewritten to the 6 files the driver produces, so rebuild them from disk afterwards (0.5.4d 6→32,
   0.5.4e 6→42, 0.5.4f 6→48). ⚠️ Also: **the chain still exits 1 and one build can fail transiently** —
   0.4.0 died on `[TypeError: fetch failed] SocketError` fetching the schema, and succeeded on a plain
   `npm run backfill -- 0.4.0` retry. **Retry a single failed build before diagnosing it.**
   Result: **driftExposed 0 on all 22 transitions**; the long-armed changelog regression in
   [patch-diff-feature](patch-diff-feature.md) is CLOSED, and `npm run changelog` is safe to run again.
2. ⚠️ **`npm run schema:check` was broken in CDN mode and its 41 "fatal" findings were ALL false** — it
   derived `validFor` from `cfg.steam`, which is absent in `patch` mode, so it compared against the PoE1
   variants of the ~250 dual-listed tables. Fixed in `9ab7bf7`. **Against the PoE2 variants the same
   config reports 0 missing columns.** Another instance of the standing lesson: I nearly reported a
   schema break that did not exist. Check the tool before believing the alarm.
3. **`resolve:uniques` output ordering is nondeterministic** (it reads the live trade2 API), so
   `unique-items.json` shows a ~50-line reorder every patch with 0 semantic changes. Diff it
   semantically, don't read the line count as data churn.
4. **`data/ascendancies.json` was a stale artifact** — the resolver had been em-dash-swept but its
   output never regenerated. Now hyphenated, consistent with all 21 snapshots. It is NOT synced to the
   UI (it feeds `catalog-diff` only; the UI's ascendancy history comes from `catalog-changes.json`).

## Repo state (2026-08-09)

**ui `142488e`** (PUSHED 2026-08-09, **deploy VERIFIED live**) · **extraction `d3fc2bc`** (committed
2026-08-09, **NOT pushed**) · **assets `c2cc335`** (unchanged since 2026-08-05, nothing to deploy). The
ui push deploys via Workers Builds; an extraction push deploys nothing.

⚠️ **`d3fc2bc` closed a real gap: the extraction half of Delirium was uncommitted while its UI half was
already LIVE**, so `resolve-delirium.ts` existed only as an untracked file and the vendored
`data-src/delirium.json` had no regeneratable source. **When a feature ships in ui, check the extraction
repo is committed too** — `git status` there, not just in ui.

⏳ **In flight at the 2026-08-09 compaction: `npm run backfill:chain -- --stale`** (started after
`d3fc2bc` so its rewrites stay separable). ⚠️ It is NOT download-free as this file used to claim: it
drives DepotDownloader/Steam per version, though cached manifests mean ~0 bytes transferred. It reported
`114/166 configured tables present` for 0.1.1, which is the config-growth problem stated numerically.
⚠️ **Do not edit `dat-export/config.json` while it runs** — `catalog-reresolve` reads the CURRENT config,
so a mid-run edit can corrupt the chain. The BlightCrafting config change below is gated on it finishing.

Two commits went out together: `216edd1` the theme retone ([theme-ground-and-chrome](theme-ground-and-chrome.md)) and `142488e`
the Delirium feature that had been sitting uncommitted in the tree since 2026-08-08. The user chose to
ship both after being shown the split. **6231 prerendered routes.**

⚠️ **The pre-push hook is a REAL gate and it fired**: `npm run check` = format, worker typecheck, lint,
116 tests, all green before the push landed. Do not describe this repo as ungated on the shipping path
(the MEMORY.md index line used to, and was wrong) — see [ci-gaps-and-deploy-gates](ci-gaps-and-deploy-gates.md).

Smoke-verified live after the deploy: `/`, `/delirium`, `/delirium/simulacrum`, `/delirium/emotions`,
`/ritual`, `/uniques/equipment`, `/og-image.png`, `/favicon.svg`, `/apple-touch-icon.png`, `/api/patch`,
plus a 404 control (the retired-worker clobber signature is root-404s-while-/api-works, so the control
is the point).

✅ **DISARMED 2026-08-12 — `npm run changelog` is safe; driftExposed is 0 on all 22 transitions.**
Kept for the mechanism, which recurs whenever `config.json` gains a table. Original note:
⚠️ ~~**ARMED REGRESSION, read before running `npm run changelog`:**~~ the Ritual tables added to
`dat-export/config.json` break `catalog-reresolve` for every older snapshot, so a `changelog` run marks
all 21 transitions `driftExposed` (measured 0 → 21 on 2026-08-06; restored via
`git checkout -- data/catalog-changes.json`). The committed data is correct. Fix properly with
`npm run backfill:chain -- --stale` (~16 min, 0 downloads) first. Detail: [ritual-feature](ritual-feature.md).

### Previously (2026-08-05)

All three level with origin at the end of 2026-08-05: **ui `df5ec7b`** · **extraction `b13bf54`** ·
**assets `c2cc335`**. Assets DEPLOYED to Pages twice that day and verified on the CDN each time.
⚠️ **Assets must be DEPLOYED, not just pushed** — that repo ships via `npm run deploy`, not git.
⚠️ `/c/dev/exiledata-worker` keeps ONE deliberately-unpushed commit (the disarm) — see
[retired-worker-disarmed](retired-worker-disarmed.md).

⚠️ **`git push` to GitHub failed twice then succeeded on the third try** (2026-08-05). DNS resolved but
TCP to `140.82.114.4:443` timed out; other hosts connected fine over IPv6 and general IPv4 egress was OK,
so it was GitHub-specific and transient. **Retry before diagnosing.**

## ⭐ Next candidates

⚠️ **The backlog is genuinely thin** — re-derive from `git log` + the feature memories, and check
DO-NOT-RE-PROPOSE first. Ranked as of 2026-08-09:

1. ~~**Amulet instil recipes**~~ — **BUILT 2026-08-13**, but NOT as the standalone recipe list this
   entry kept proposing. The user's call: *"making a list isn't what we want"* — instead the recipe
   goes **on each notable's own detail page**. Shipped shape: `/passives/notables` is base-tree only
   (208 ascendancy notables dropped, they live on `/classes/:ascendancy`), every row links to a new
   `/passives/notables/:slug` detail page (984 of them, prerendered), each carrying its ordered
   3-emotion recipe, and all 984 notables are now in site search. **The join is exact: 875 recipes,
   0 unresolved, exactly ONE recipe per notable; 874 of 984 base notables instillable, 110 not.**
   ⏸️ **ONE piece PARKED by the user: Zarokh's Gift** (a named jewel-socket carrying the game's only
   all-top-tier recipe, currently the sole recipe with no page and no search entry). I recommended
   widening the predicate; the user said *"we'll pause on that one"*. **Parked, not killed — ask before
   re-pitching.** Details + the traps in [amulet-instilling-recipes](amulet-instilling-recipes.md).
2. ~~**The `StateNote` shape sweep**~~ — **DONE 2026-08-12** (ui `efca529`): 72 lines across 37 files,
   35 components wired, via a dry-run-reviewed codemod. ⚠️ **The ERROR sweep is COMPLETE** (only
   `browse-shell`'s search dropdown remains, a commented deliberate holdout). **Bare loading/empty
   lines DO remain** in files that had no error line to anchor on — skills-list, supports-list,
   filter-page, browse-frame, guide/buffs, the home widgets, item/gem/augment detail. **~half of those
   are in-table/in-section states where StateNote is WRONG** (it is page-sized, same reason as the
   holdout), so this is a judgement pass, not another codemod. Two visible effects shipped: errors
   render as the bordered box, and all 37 gained `role="alert"` they never had.
3. ~~**A chain re-backfill** to disarm the changelog regression~~ — **DONE 2026-08-12** (`2323c9d`),
   driftExposed 0 on all 22 transitions. See the 2026-08-12 repo-state section.
4. ~~**`/uniques` LIST-page keyword tooltips**~~ — **FALSE PREMISE, verified 2026-09-05:** `uniques.json` rows
   already carry `otherSegments` on every mod line, `collectLinkIds(uniqueMods)` feeds them, and the list page
   renders the SAME `app-item-tooltip` as the detail page, which renders segments. Nothing to build.
5. ~~**`features/endgame/` holds SEVEN unrelated mechanics**~~ — **DONE 2026-09-05** (ui `95aca31`): one subfolder
   per mechanic (atlas, breach, delirium, expedition, ritual, temple, trials = sekhemas + chaos). Pure move,
   218 imports + 32 route imports; ONE cross-mechanic import exists (chaos-modifiers → temple `tierLabel`).
6. Small: ~~`--color-rare` / `--color-magic` dead tokens~~ **DELETED 2026-08-12** (ui `399bae9`) — not
   wired, because nothing colours a name by rarity; `--color-unique` is the only one with real uses
   (item-tooltip flavour text). Also cleared the 3 unused `KeywordLine` imports the build was flagging
   NG8113 on, and the empty `features/exchange/` dir (which git could never show, since it does not
   track empty directories — that is why it survived the fold into `valuation/`).
   Still open: `worker/src` camelCase vs the app's kebab-case; `SKILLTREE-DESIGN.md` documents a ui/
   renderer from the extraction repo.

## Shipped + PUSHED 2026-08-09 — the colour/theme refresh (ui `216edd1`)

The user's framing: *"many of these poe2 sites have the same kind of look."* Full writeup, every value
and every trap: **[theme-ground-and-chrome](theme-ground-and-chrome.md)**.

⭐ **The technique worth reusing: `@theme` can OVERRIDE Tailwind's own tokens.** Redefining
`--color-neutral-*` retoned all **1045** usages from ~15 lines with zero template churn and a one-block
revert. Keep Tailwind's lightness to three decimals and move only hue/chroma, so every contrast
relationship already tuned survives.

⚠️ **Two process lessons, both mine:**
1. **I recommended warm ash and warned that cold obsidian would fight the warm ornament art. The user
   picked cold obsidian and it was BETTER** — chrome and in-game surfaces now separate by temperature,
   which fixed the seam I had diagnosed rather than aggravating it. **Build the preview and look; my
   reasoning about a palette lost to five minutes of the real thing.**
2. **The user rejected hex tables outright** (*"a text description isn't very useful to me"*) and then
   rejected an Artifact (*"never make artifacts, ever"* — [no-artifacts](no-artifacts.md)). What worked was a temp page
   in `public/` mocking the REAL shell. ⚠️ It also **broke the build**: `verify-build.mjs` rejects any
   prerendered page containing `localhost`. Park such a page in the scratchpad before committing.
3. **My scoping was low again** — the rail class string was hand-copied in **eleven** files, not the
   five I costed. Third time an estimate from notes came in short.

## Shipped 2026-08-08, PUSHED 2026-08-09 — `/delirium` + `/delirium/simulacrum` + `/delirium/emotions`

Three pages, 6227 → **6230** prerendered routes. Full writeup and every dat trap: [delirium-feature](delirium-feature.md).

⚠️ **The routes are NESTED, not flat.** An earlier shorthand here read "/delirium + /simulacrum +
/emotions" and I smoke-tested those flat URLs against production, got two 404s and briefly reported a
regression that did not exist. **Read `app.routes.ts` for a path; never infer one from prose.** (Note
this is a real exception to [flat-feature-routes](flat-feature-routes.md): Delirium's sub-pages sit under `/delirium/`.)

⚠️ **Two things to carry forward:** the **config-growth regression is now MORE armed** (6 more tables +
a new resolver — run `npm run backfill:chain -- --stale` before any `changelog`), and **the mechanic's
prose was in `KeywordPopups`, not in any `Affliction*` table** — the third mechanic in a row whose
content sat outside its own tables. **Grep KeywordPopups before the tables when scoping a mechanic page.**
The **amulet instil recipes stay unbuilt** by the user's call — see [amulet-instilling-recipes](amulet-instilling-recipes.md), and
note `BlightCraftingUIInfo` says the 3 emotions go in "a specific order", so the recipe is ORDERED.

**Live:**
- **Reviewing more mechanics with the user** (in progress at the 2026-08-06 compaction): they are
  walking me through how mechanics actually play, as they did for Ritual with a community guide. Expect
  the same pattern — the dat gives entities and numbers, the guide gives the player-facing procedure,
  and the two disagree in places where I would otherwise guess.
- ~~**Delirium**~~ — **BUILT 2026-08-08**, see the section above. **Abyss** remains, and remains thin:
  its 197 desecrated mods are already on `/modifiers` and the user ruled re-listing them outside items
  has no value. [endgame-mechanic-survey](endgame-mechanic-survey.md)'s correction section has what's left of it.
- `catalogMap.ts` ↔ `generated/catalog-map.ts` is a one-character-apart near-collision. Low value.
  (The rest of this list moved up into ⭐ Next candidates, ranked.)

## Shipped + PUSHED 2026-08-06 — `/ritual` + `/ritual/rites`, and a sitewide em dash sweep

Two pages, 6213 → 6227 prerendered routes. Full writeup + the dat traps: [ritual-feature](ritual-feature.md).
Plus a no-em-dash sweep across the site: [no-em-dashes](no-em-dashes.md).

⚠️ **Three lessons, all mine:**
1. **The SURVEY method was wrong, not the feature.** Ritual was recorded as "thin" because the
   2026-07-30 survey counted `Ritual*` TABLES, and this mechanic's whole reward system is 73 rows of
   `Mods`. **Survey across tables + affixes + base-items + monsters, never tables alone.**
2. **I asserted a config change was safe and it wasn't** (see the armed-regression note above). The
   reasoning sounded specific and was still wrong; [patch-diff-feature](patch-diff-feature.md) had already documented the
   real rule.
3. **Hand-written lists and guessed orders both shipped wrong** — a boss roster missing The King in the
   Mists, and the Rite chain in reverse. Derive rosters from the data; order steps from the text.

⚠️ **A user-supplied community guide corrected the mechanic twice** where the dat was silent or I had
guessed. When the user offers a guide, read it BEFORE writing prose about how a mechanic works.

**Recently closed (kept for the findings, not the status):**

1. ✅ ~~**Passive-tree node art is LOW-RES**~~ — **SHIPPED 2026-08-05** (ext `b13bf54`, assets `c2cc335`
   + Pages deploy verified live, ui `df5ec7b`). GGG’s web export halves every icon AND frame it ships, so
   the tree upscaled at every zoom; it now draws from our own bundle-packed sheet. **Full writeup, the
   `--steam` requirement and the CDN-shard mystery: [skilltree-feature](skilltree-feature.md)** (see also [atlas-tree-feature](atlas-tree-feature.md),
   the sprite bible).
   ⚠️ **Two process lessons from it, both mine:** I declared the art missing from the CDN after probing
   the WRONG HOST (PoE2 is `patch-poe2.poecdn.com`) — the user was right to push back, so **read the URL
   builder before claiming a URL is missing**; and my cost estimate was wrong twice (676 icons → really
   568; ~3.5–4 MB → really 2.6 MB). **Scope with a real run, not from notes.**
2. ~~**Atlas-tree polish**~~ — **DONE 2026-08-05**, but only half of it as written: choice frames and the
   header dedupe shipped; the "higher-res backdrops" turned out to be a DIFFERENT THEME (killed) and
   "connectors are the character tree's" was simply false (they're vector strokes) — shipped per-tree
   connector COLOUR instead. Full writeup + the three traps in [atlas-tree-feature](atlas-tree-feature.md).
3. **`/uniques` LIST-page keyword tooltips** — detail pages + cards have them; the browser renders
   `uniques.json`'s plain `mods` strings (line-clamp-2) with no segments. Deferred as low value by
   [unique-crawl-pipeline](unique-crawl-pipeline.md); would need segments emitted into `uniques.json`.
   Update 2026-12-11: FALSE PREMISE, verified 2026-09-05 (⭐ Next candidates #4 above): the list already has them.
(Was #4, now DONE 2026-08-04: the Expedition overview moved into `resolve-expedition.ts`. The interesting
part is why temple's overview shape legitimately DIFFERS from the other two → [expedition-runeforging-data](expedition-runeforging-data.md).)

## Shipped 2026-08-05 — the UI consistency + hygiene pass (ui `5fc5cd5`…`9aae829`)

Full detail in [ui-shared-primitives](ui-shared-primitives.md). Headline: the framework idiom needed **nothing** (Angular 22
zoneless, 98/100 OnPush, zero legacy decorators, a11y lint-enforced); what had drifted was everything the
shared layer didn't cover. New `ui/` primitives (PageHeader, FilterBar, StateNote, sort-state +
`th[appSort]`), one card treatment (`panel` absorbed `mech-card` and 16 longhand copies), `chip` owns its
layout (killing 9 verbatim TS constants), `browse-shell`→`ui/`, MiniSearch out of the eager chunk,
JSON-LD on ~3.4k pages, worker cache/CORS dedupe + stricter tsconfig, and a build guard on the
client-route list. ⚠️ **Old utility names are gone** — see the banner in [endgame-page-consistency](endgame-page-consistency.md).

**Small leftovers, none blocking:** `tagBtn` still duplicated verbatim between skills-list and
supports-list; `browse-frame` has a couple of inline state paragraphs the StateNote sweep didn't match;
`thBase` still declared per-file (values now agree).

## Shipped 2026-08-05 (later) — naming / comments / discoverability pass (ui `b373711`…`c877bb3`)

A follow-up review of naming, comments and discoverability. Comment QUALITY was already the repo's
strength (styles.css, sort-state.ts, tree-view/NOTICE.md are the models); the defects were elsewhere.
Three fixed and pushed:

1. **`npm run deploy` ran the RETIRED Pages path** while the live fallback is `deploy:app` — the most
   guessable deploy name pointing at the dead one, in the repo that has already had a deploy outage.
   Now `deploy:pages-legacy` + a RETIRED header. ⚠️ Also found **`worker/scripts/deploy.mjs` is
   ORPHANED** — no `worker/package.json` exists, so its own "run via npm run deploy" comment resolved
   to the root Pages script; it is a bare `wrangler deploy` with **no build step**, so running it would
   ship whatever stale `dist/` was lying around with none of deploy-app's guard. Header added, NOT
   deleted — deleting is still on the table if asked.
2. ⚠️ **THE LESSON: `@utility field` shipped with ONE consumer and 15 hand-written copies still live**,
   and `StateNote` with 6 inline rose error lines — while both utilities' comments described the
   cleanup in the PAST TENSE. **A past-tense comment about a half-done sweep is worse than no comment,
   because it stops anyone from checking.** Now genuinely swept (field 1→13), with the two deliberate
   holdouts commented AT THE SITE: the supports-list Family select (must match text-xs chips; stacking
   `text-xs` on `field` is the same emission-order coin flip documented on `panel` — needs a size
   variant, not a gamble) and the browse-shell search dropdown (StateNote is page-sized, blows out a
   popover).
3. **FRONTEND.md's shared-primitives section predated `ui/` entirely** — CLAUDE.md sends you there to
   learn the primitives and it listed only `section-head`/`panel`/`seg-*`, so following the pointer
   taught you to hand-write a page header. Rewritten; `browse-shell` corrected to `ui/`; route counts
   fixed (**6,213**, was "~866" in FRONTEND and "~4500" in README).

**Verified in the built artifact, not the source** — /skills serves `class="field w-full max-w-sm"`,
/market/currency serves the shared state-note loading markup.

⚠️ **Hit the backtick-in-an-HTML-comment trap a THIRD time** (it is documented in `section-shell.ts`
and in [ui-shared-primitives](ui-shared-primitives.md) and I still did it). Tell: *"Incorrect number of arguments to
@Component decorator"*. Never put a backtick in a comment inside an inline Angular template.

### Also SHIPPED (ui `2d88a0e`, `4f521e2`) — the rename half

- **`PsgTreePage` → `TreeShell`** (`tree-shell.ts`). Was suffixed `-page` though the routed components
  are atlas-/genesis-tree-page; was named for the `.psg` INPUT FORMAT; `*-shell` was already the house
  word (section-shell, browse-shell). ⚠️ **Left in `features/skill-tree/` — my "wrong folder" claim was
  weak**: skill-tree/ owns the whole rendering stack (tree-view/, /passives/tree), so it IS the
  renderer's home and endgame/ legitimately consumes it. Also nearly "fixed" its *"opens in its own
  tab"* comment as stale — checked `section-nav.ts` first and it's CORRECT (`newTab: true` on both);
  only /passives/tree moved to same-tab.
- **`query` → `search`** for the filter signal, FilterBar's model included, + `visible` → `filtered`.
  ⚠️ `valuation-section-page` already injected SearchService as `search` → service renamed
  `searchIndex`; a blanket regex there would also have eaten `focus-visible` in a class string.

⭐ **THE LESSON — of six naming findings from a sub-agent audit, only ONE was real drift.** And that
one existed *because* `FilterBar`'s model input was named `query`: every page that adopted the bar
renamed its signal to match, every page that didn't kept `search`. **A shared primitive's input names
propagate into every caller and become the convention whether you meant them to or not — choose them
that way.** The other five were pattern-matched on shape without checking domain meaning, and three of
its recommended renames would have made the code WORSE. Weigh audit output accordingly; verify each
finding against what the code means before acting.

### ❌ Naming splits that are NOT drift — documented in FRONTEND.md, do not "unify"

- **`load*` / `fetch*` / `cached*` / `ensure*`** — four real contracts: sets a signal / RETURNS the
  value and touches no signal (a hover tip mustn't disturb page state) / reads with no request /
  idempotent no-op-if-present.
- **`pending`+`failed` (25) vs `loading`+`error` (3)** — the 3 are exactly the browser-only
  runtime-fetch surfaces (valuation-section, flips-board, search.service, all `isPlatformBrowser`);
  the 25 derive from a TransferState-hydrated slice already present at first paint.
- **`*Item` means a GAME ITEM**, not "list entry" — `BreachItem`, `RecipeItem`, `ValuationItem` were
  all proposed for `*Row` and all three would have been wrong (`ValuationItem` is a hand-synced mirror
  of the worker's API shape; `RecipeItem` is an item ON a `Recipe`, which is itself the row). `*Entry`
  = a changelog/notes delta. `*Row` = a rendered table row.
- **`ascendId`** is tree-core's own `BuildAllocation` field and its value is the ascendancy NAME.

### DONE 2026-08-05 (ui `118189b`) — docs discoverability + the folder question

- **`docs/` was an unreachable island** — 6 design docs cross-linking each other with ZERO inbound
  links from README/FRONTEND/CLAUDE. Now linked from both entry points, with `PRODUCT.md` as the index.
  `PRODUCT.md` still opened with "two co-equal products" (browser + filter generator), which described
  the June plan, not a site that is now ~25 features; it carries a banner naming exactly what is
  superseded (the framing, all implementation notes, the build-order section) and what still holds.
  **A design record gets a banner, not a rewrite.**
- **`features/exchange/` folded into `features/valuation/`** — it owned no route and had one consumer.
- ⚠️ **I did NOT rename `features/changes/`, having proposed it — and the reversal is the lesson.**
  The name honestly describes its contents (catalog changes + per-entity history). The only confusing
  part is that it owns no route, `/changes` having been retired 2026-08-04. **That is a fact to state,
  not a rename to do** — now said in its service header and in FRONTEND.md. Same for
  `features/skill-tree/`: it is named for the rendering stack it owns, which is exactly why
  `/atlas/tree` + `/breach/tree` live in `endgame/` but render from there. **Before renaming for
  "consistency", check whether the name describes the CONTENTS; a folder is not a route.**
- **FRONTEND.md now carries the URL → folder table**, which is what actually fixes "finding a page's
  code needs a grep" — the renames never would have.

## Shipped 2026-08-04 (this session) — detail lives in the feature memories

- **CSR-shell SEO hole closed**, 6180 → 6214 routes (ui `19e2e5c`) → [nav-seo-crawlability](nav-seo-crawlability.md) has the whole
  writeup including the prerender-HANGS-on-an-API-call trap.
- **Unique mod retunes**, 279 uniques / 494 retunes joined from the archived dat, notes-undetected 116 → 46
  (ext `50bede0`, ui `4cfce47`, `76cf9aa`) → [unique-retunes-feature](unique-retunes-feature.md).
- **Patch notes + data changes merged into one `Patches` section**, `/changes` retired (ui `520e5d3`) →
  [patch-notes-feature](patch-notes-feature.md).
- **`driftExposed` now surfaces in the UI** (uncommitted at time of writing; 3 files in ui; committed as ui `fb90392`) — the flag rides
  the changes INDEX into a caveat line on the affected transition, rendered outside the collapse so a
  transition whose counts can't be trusted says so while collapsed. 0 flagged today; verified by flagging
  one in the served index and checking SSR HTML, then restoring. → [patch-diff-feature](patch-diff-feature.md).
- **`/passives/tree` opens in the same tab** with its own back link, and `MAX_SCALE` 4 → 0.65 (ui `0c24062`).
  ✅ The "is that cap safe for the atlas/breach trees?" question is ANSWERED — yes, don't re-litigate:
  tree-core sizes nodes per node TYPE in WORLD units (54/80/120), NOT per tree, so 0.65 gives the same
  ~35/52/78 **CSS** px node everywhere; the atlas tree's higher-PIXEL_RATIO sprites are sharper, not bigger.
  ⚠️ Screenshot pixel figures on a DPR-2 display read DOUBLE. Fitted scale is only 0.07–0.24 (1440p→4K) so
  the cap never clamps an opening view; residual is ~2.8× zoom headroom for Genesis on 4K (~3.8× atlas,
  5.5–7.6× at 1080p). If that ever feels tight, make the cap a per-tree input, don't raise it globally.

## Earlier sessions worth not re-deriving

- **The patch-diff chain work is COMPLETE** — `driftExposed = 0` on all 21 transitions, archive
  config-independent and topped up (~1.09 GB / 570 bundles). [patch-diff-feature](patch-diff-feature.md).
- **Nav IA restructure** (six groups: Items · Skills · Character · Mechanics · Reference · Tools) and the
  Skills+Passives standardisation onto `SectionShell` are both DONE. `section-nav.ts` is the rail WITHIN a
  section, `site-nav.ts` is the nav ACROSS sections — a destination needs an entry in one or it's
  unreachable. [nav-restructure](nav-restructure.md), [endgame-page-consistency](endgame-page-consistency.md).
- **Masteries are NOT a PoE2 mechanic** even though the export classifies 368 nodes as one — never
  re-derive node kinds from `index.json`'s `kinds` map.
- **"Verified live" must trace the whole chain**: shipped slice → requested URL → served asset. Checking the
  CDN has a file missed 15 dead icons for a day. [local-dev-and-deploy](local-dev-and-deploy.md).

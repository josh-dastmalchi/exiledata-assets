---
description: "The per-session ⚠️ lessons that used to live in MEMORY.md's START HERE block (2026-08-05 to 2026-09-25), verbatim. Read when starting a session or when one of the index one-liners needs its story."
type: feedback
updated: 2026-11-14
---

# Session lessons

Moved out of the index on 2026-09-05 so MEMORY.md stays under its read limit. Each block is the original wording.

## Session 2026-11-14 — data catalog, Unique Culture header symbols
- ⚠️ I built a visual treatment from an ART NAME (Runic header = Kalguuran) and it was wrong; the user checked
  Olroth's Resolve. A plausible texture name is not evidence of where the game uses it: ask, or get a
  screenshot, before building it.
- ⚠️ I sized the header symbols by eye (0.7 of the bar) and they were far too big. When the user supplies a
  GGG render, MEASURE it (crop + enlarge with sharp, then a side-by-side against ours) before picking numbers.
- The art for "culture" was named after PoE1's influence symbols (VaalItemIcon, VeiledItemSymbol), so a search
  by culture name found nothing. The user's screenshot of the thing led straight to it.
- Labels I write from names and sample rows are guesses; the docs mark them so. Two were contradicted by the
  samples themselves within minutes (ExpeditionFactions, CraftingSpreeType), so read the sample row first.

## Session 2026-10-30 — 0.5.5e Hotfix 1, 1.0 reveals from the game files
- ⚠️ The user wanted pre-release content as REAL data in the normal pages and indexes, not announcement pages or
  a nav link. Ask "can we show what the files already hold?" before building a reveal page.
- ⚠️ I claimed Act 5 quests were already live; they were hidden by HIDDEN_ACTS. Check the gate before saying shown.
- ⚠️ I wrote that GGG hadn't specified sword types; the user said both are confirmed. Don't add hedges about
  announcements I haven't read.
- A derived fragment (tree-additions) earned trust by reproducing all 23 released ascendancies byte-for-byte
  first; the proof caught a flipped offset sign. Prove a derivation against known answers before shipping it.
- "Pending changes" in VS Code included every repo under C:/dev; git status per repo settled it.

## Session 2026-10-14 — 0.5.5e patch, phantom changelog, map flavour, market history links

- ⚠️ **A whole patch landed unnoticed for 8 days** (Steam auto-updated to 0.5.5e on 10-06; 0.5.5d was never
  extracted at all). Found only because a flavour-text extraction re-read every table from the newer build.
  Before ANY extraction, compare `appmanifest_2694490.acf` buildid with manifests.json's newest entry.
- ⚠️ **Adding a table to config.json made all 26 snapshots un-re-resolvable** (the changelog fell back to
  archived output everywhere). Known trap, hit anyway: run `backfill:chain -- --stale --add-only` in the SAME
  change that adds the table, or keep the table out until then.
- ⚠️ **`backfill <v> --allow-rewrite` is the wrong tool for refreshing ONE derived file**: it rebuilt the
  snapshot from scratch, deleting 47 out-of-band resolved files and regenerating monsters.json without
  templates. Restored from git. Fix one file with a scoped regenerate + an additive-only guard.
- ⚠️ **A corrected snapshot kept its stale cached re-resolve** because the cache key covered code only (fixed
  in catalog-changelog.ts). Any cache keyed on code must also key on the DATA it reads.
- ⚠️ **"Re-resolve both sides with current code" is not drift-free when an archived INPUT predates a fix**:
  every snapshot's stat-translations.json lacked the tablet csd, so 23 tablet mods diffed as changed. Refreshing
  only the newest snapshot just moved the phantom one transition back; the fix had to cover the whole era.
- ⚠️ **Clicking through found a live UX bug no test could**: the history chart defaulted to Exalted, where
  Mirror/Hinekora have NO market, so it said "no direct market" for the most-looked-up currencies since 10-05.
  Verify a link by FOLLOWING it with real data. Method: playwright `page.route('http://localhost:8787/api/**')`
  fulfilled from `https://exiledata.com/api/...` (read-only GETs) gives the dev build production data.
- ⚠️ I listed "instilling recipes, unbuilt" from a stale MEMORY.md index line; the file itself said shipped
  in August. Read the memory FILE, not its one-line hook, before listing work.

## Session 2026-10-05/06 — currency history + the evidence-only outlook (detail in [currency-analytics-rollup](currency-analytics-rollup.md))

- ⚠️ **I bounded the data by what WE stored, TWICE in one hour.** Said league history was "~2 leagues since
  June"; the user said "I thought we had API access to all the leagues since 0.1" and GGG's feed serves every
  hour since 2024-12-06. Then planned an R2 backfill that `currency-backfill` had ALREADY done in July (its
  `poller_state` cursor said so). Probe the SOURCE, then read `poller_state`, before claiming a limit.
- ⚠️ **The user rejected featuring their own trading habit** as a rule, even backtested: suggestions are
  computed from evidence only and must flag divergence from history ([suggestions-evidence-only](suggestions-evidence-only.md)).
- ⚠️ **"Day 1" is not a constant across leagues**: three launched ~23:00 UTC with a ONE-hour first UTC day.
  Any league-day comparison must anchor on a real trading day (`leagueAnchor`, ≥12 h). Found only in a
  self-review; ask "do my units mean the same thing in every sample?" before comparing samples.
- ⚠️ **Exalted deflates hard every league** (Divine 17-62 Ex on day 1 → 165-665 by day 30), so any
  "cheap vs its own history" signal in Exalted terms is just measuring Exalted. Use a basket yardstick.
- ⚠️ Visual bugs only screenshots/measurement found: a band-fitted y-scale flattened Standard's line (single
  thin hours at 10-30x the day's price); an SVG with a pixel `width` attribute never shrank on resize
  (`contain: inline-size`); a `<details>`/custom-element grid item propped a phone page open, while
  `scrollWidth - innerWidth` read 0 because the page clips overflow. Measure element rects, and RESIZE a
  loaded page rather than only loading at each width.
- Viewing undeployed API work against real data: a scratchpad proxy on :8787 forwarding to production's
  public /api and answering the new route with the worker's own pure module (Node 24 strips TS types, so a
  dependency-free `outlook.ts` imports directly). Local D1 has no history.
- Workers Builds can fail BEFORE `npm ci` ("error occurred while installing tools") as a CF-side flake;
  Retry fixed it. Clear the build cache if it recurs.

## Session 2026-09-25 — timeless tooltip, augment socket rules, catalysts, lost-first-tap fix

⚠️ **I re-listed a DONE item as open.** "Worker #4 = `find(IsCurrent)`" was worker finding #1, shipped 2026-09-05.
I conflated two numbering schemes (worker-review vs the pending-work NEXT line). Open the source memory and read
the item's status before listing it, not the one-line index.

⭐ **Probe production before costing a finding (held again).** Worker #4 (stale valuations) is CONFIRMED as code
shape but NOT live: one read-only D1 GROUP BY showed every current-league row at the latest as_of.

⭐ **A user's proposed fix is a hypothesis: test it and show the trace.** "Fetch on touch" looked right and failed
3/4: a replayed click hydrates its @defer block at once, ignoring `hydrate when`. The trace (tap 207 ms, hydrated
261 ms, duplicate request 301 ms) made the case, and the better fix (a TransferState seed) followed from it.
[detail-body-hydration-seed](detail-body-hydration-seed.md).

⚠️ **Playwright traps that looked like app bugs:** a client-side navigation never fires `load` (poll the URL);
the always-rendered nav duplicates body links (scope locators to the body + `:visible`); `node -e` in bash eats
`$eval` (write a script file).

⚠️ **The user REMEMBERED the retracted D1 "space isn't freed" claim** (2026-09-25) — the one I told them twice
before measuring. A wrong claim of mine outlives its retraction in the user's head; correct it plainly when it
resurfaces. Remote D1 DOES reclaim (3839 -> 1713 -> 394 MB, measured).

## Session 2026-09-23/24 — untapped-data survey, timeless jewels, tablet text, reproducible re-extraction (detail in [untapped-data-survey-2026-09-23](untapped-data-survey-2026-09-23.md))

⭐ **Check what the SITE emits, not what the data holds.** The survey's best find (17 blank tablet mods) came from
counting mods with no `lines` in `public/data/mods/*.json`, not from reading resolver output. A stat id with no
translation leaves NO error anywhere; only the emitted page shows it.

⚠️ **I framed a break by the wrong build.** I said "0.4.0 through 0.5.4f fail" and the user asked whether the schema
changed at 0.5.4f. It didn't: 0.5.5 (the LEAGUE release) changed the layout, 0.5.4f is just the last build before it.
Name the build where the GAME changed, and check the schema's git history before explaining.

⚠️⚠️ **`backfill:chain` (full mode) deletes tracked `patches/` files AND re-extracts every table with today's schema.**
It hit twice this session; the guard caught it (exit 1) both times. Never commit a full chain run's output
unexamined. For config growth use `--add-only` (built this session); `git checkout -- patches/` + `git clean` is
safe when every change there is your own run's output.

⚠️ **Don't edit a script while a background chain is re-spawning it** — each build runs a fresh `node <script>`, so
a mid-run edit changes code under the remaining builds. Write new modules (not imported yet) meanwhile, edit after.

⭐ **Keeping commits clean when one file carries two features:** `git hash-object -w` the intermediate version BEFORE
starting the second change (for data files, save a copy of the pre-change output), then `git update-index
--cacheinfo` it for the first commit. Worked for 3 files here; lint-staged handled the partial staging fine.

⭐ **Revert provenance-only churn before committing a re-resolve**: snapshot `data/` first, then restore every file
whose content minus provenance is unchanged. The commit then shows only real changes (2 files, not 27).

⚠️ **cwd-relative scripts:** `resolve-pool-sources.ts` (`./recon-snapshots`) and `resolve-unique-mods.ts` break when
run as `node C:/.../x.ts` from another cwd (silently dropped 3 recon pools once). Run through
`npm --prefix .../dat-export run <script>`.

## Session 2026-09-18 — the 0.5.5c patch (detail in [pending-work](pending-work.md))

⚠️⚠️ **MY OWN FLAG DESTROYED DATA, AND ONLY A COMPARISON AGAINST PRODUCTION CAUGHT IT.** I ran
`npm run notes -- --pages 2` to save time. `patch-notes.json` is REBUILT from whatever the listing walk finds,
so the cap did not skip work — it **deleted 48 `/notes/*` pages**. Every gate stayed green: 7200 routes
prerendered, verify-build clean, all tests passing. **A green build is not evidence that nothing was lost.**
What caught it: diffing the freshly built `sitemap.xml` against the LIVE site's `sitemap.xml`, which named the
48 missing URLs and the 1 added one. Do that on every patch build; the expected delta is tiny and explicit
(here, after the fix, exactly `+1 /notes/0.5.5c`). A re-run at the default restored all 259 releases with 0
refetches, because the raw archive had survived.

⚠️ **`repoe-fork` is not the authority on whether a new build exists** — it had not logged `4.5.5.3` while the
build was already live and already installed locally. The skill's Step 1 leads with it, so following the doc
alone would have concluded "no patch". Probe the CDN directly (HEAD the `_.index.bin` over candidate build
strings) and take the player-facing label from the GGG forum listing (which needs the project User-Agent — a
bare fetch is 403).

⭐⭐ **The cheapest patch-classification oracle I have found: diff `data/table-catalog.json`'s ROW COUNTS.**
It covers all 1286 bundle tables, not the 167 we extract, so it sees content no resolver reads. On 0.5.5c only
12 tables moved and 10 were cosmetic/microtransaction — the patch was classified before a single resolver ran,
and the two real deltas it pointed at both matched a named patch-note bullet verbatim.

⚠️ **Check a file's SHAPE before declaring a parser regression.** I read `patch-notes.json` looking for
`bullets`/`items`, found none, and briefly concluded the body parser had broken on a new GGG layout (a real
past defect). The schema uses `entries` with `text`/`depth`; the parser was fine.

## Session 2026-09-13 — the whole-codebase review (detail in [codebase-review-2026-09-13](codebase-review-2026-09-13.md))

⚠️ **Read the do-not-re-propose list BEFORE surveying, not after.** Three prior reviews (worker, copy-catalog,
dat-export) had already covered 40% of the code; knowing that up front is what let the pass spend its one
subagent on the never-reviewed Angular app instead of re-finding settled items.

⚠️ **A subagent 8 minutes into a 30k-line read is not stuck.** The user asked; ListAgents showed it running; a
SendMessage asking for "what you have verified so far, plus a not-yet-examined list" is the right nudge and it
returned a complete report within a minute. Don't kill and respawn.

⭐ **The anchored-brief pattern held again:** every one of the top five agent findings I spot-checked (grep or
read) was real. The brief that makes this work: file:line, HOW verified, CONFIRMED/PLAUSIBLE, "report nothing
you have not checked against the code", plus an explicit list of settled items not to propose.

## Session 2026-09-11 — the 0.5.5b patch (detail in [liquid-emotion-schema-quirks](liquid-emotion-schema-quirks.md), [dat-schema-drift](dat-schema-drift.md))

⚠️⚠️ **THE ONE TO INTERNALISE: a hard-coded constant that COMPENSATES for an upstream bug inverts your data
the day upstream fixes the bug — silently.** `resolve.ts` carried a fixed Emerald↔Sapphire swap for a
dat-schema mislabel. Upstream fixed the names at 0.5.5b, so the compensation ran on already-correct data
and the Time-Lost jewel grants came out backwards. **No gate could see it: only a NAME moved, so every
row-width, offset and row-count check stayed green**, and `schema:verify` only inspects tables that have
an override. I caught it only because I diffed the regenerated data semantically against HEAD and asked
why four distilled-currency bases had SWAPPED their grants rather than changed them.
**The fix was to DERIVE the mapping from an in-data oracle every run, not to re-pin the constant** — a
constant is necessarily wrong for one side of any patch diff, since re-resolving an archived snapshot
reads tables extracted under the older convention. Generalise: when compensating for an upstream defect,
encode the EVIDENCE, not the conclusion.

⭐ **`expectRowWidth` paid for itself.** The same schema catch-up hard-errored the UltimatumModifiers
override, which is exactly the loud signal it was built for — and the retirement was then VERIFIED rather
than assumed, by value-joining the new extraction against the 0.5.5 snapshot (122/122 rows, 10/10 columns).
That join also settled a question the original override could only argue structurally. **Retiring an
override is a chance to confirm the override was right, so take it.**

⚠️ **"Provenance only" is the right first question after a patch re-resolve.** 25 of 31 regenerated files
differed only in the version stamp; scripting that classification turned an unreadable 31-file diff into
six real changes, and every one of the six was then explainable (a GGG keyword rename, two gem rewordings,
one quest step that matched a patch-notes bullet verbatim). **Do not eyeball a patch diff — classify it.**

⚠️ **A guard firing is not a bug in the guard.** `sync:ui` refused to run because copy-catalog's newer
`readShared()` helper was invisible to its input scanner. That was a REAL pre-existing break shipped weeks
earlier (2026-09-08) that nobody had hit because nobody had run sync:ui since; monsters.json being
REQUIRED is the only reason it failed loudly instead of dropping skilltree.json and catalog-changes.json
from the mirror silently.

⚠️ **The forum date and the build date disagreed by a day** (0.5.5b notes dated Sep 10, build deployed
Sep 11 UTC). Identify a build by hashing `Bundles2/_.index.bin` against the CDN, never by date.


## Sessions 2026-09-05 to 09-08 — the code-review tier, then the league fix ROLLED OUT to production
(detail in [worker-review](worker-review.md), [copy-catalog-review](copy-catalog-review.md), [currency-analytics-rollup](currency-analytics-rollup.md), [local-dev-and-deploy](local-dev-and-deploy.md))

⭐ **The shape of the 09-08 rollout, worth remembering as a pattern:** three destructive production steps
run in a forced order (prune → migrate → push → rebuild), each one verified against production between
steps rather than at the end. **Two of the three "failed" with errors that had actually succeeded, and one
succeeded into a state my own code comment had mispredicted.** Verifying after every step is what kept
that from compounding — the alternative (run all three, then look) would have left a blind retry as the
obvious next move, and that retry would have destroyed the rebuilt data.

⚠️⚠️ **THE ONE TO INTERNALISE: the user's domain question found a defect no code review had.** I had just
spent two sessions on the worker and D1 and reported them healthy; they asked *"I believe there are two
current leagues — are we actually getting data from both?"* and the answer was no, at schema level:
`currency_snapshots` **has no `league` column at all**, so 3.7M rows are an unlabelled splice of two
economies, AND a historical hour gets filtered by whatever league is current when the harvest RUNS, so a
post-flip catch-up drops rows silently (`rows: 0`). **Ask the domain expert what the data should CONTAIN;
reviews only check what the code DOES.** ([dont-declare-data-absent](dont-declare-data-absent.md) is the same muscle.)

⚠️ **Measuring reframed the task, twice.** Worker #5 was filed "item_prices is write-only, drop it"; the
live numbers said keep the hourly series (unrecoverable — poe2scout publishes DAILY) and drop the two
things inside it that earn nothing (a 1.67 GB blob = 42% of the DB, and 56,670 rows verified 100%
duplicated by price_daily). Worker #6 was filed "returns wrong data"; production actually served **78 KB
of nulls** on one key and 404 on the other. **Probe production before costing a finding.**

⚠️ **A dry run against production found a race that local testing could not.** The prune script passed
end-to-end locally, then the remote dry run made me notice the hourly Cron writes into the table being
rebuilt — so the count check would never pass on a live DB. Fixed with a catch-up loop + swapping in ONE
statement batch. **Dry-run against the real thing even when local is green.**

⭐⭐ **"Deleting data does NOT shrink a D1 database" — I measured this, wrote it into four places, told the
user twice, and it was WRONG about production.** The measurement was real: `auto_vacuum` DISABLED, 71% of
pages on the freelist, file byte-identical, SQLite header read by hand because D1 blocks `VACUUM` and
`PRAGMA freelist_count`. But it was taken on the **LOCAL miniflare file** and generalised to remote D1
without checking. When the prune finally ran on production it went **3839 → 1713 MB**, and 0013's
`DROP TABLE` took it to **394 MB**.
**The lesson is not about D1.** It is that a careful local measurement, dug out by hand and genuinely
surprising, feels like knowledge and travels like knowledge — and it still says nothing about a managed
service whose internals I cannot see. **Local storage internals are not evidence about production
storage.** The tell I ignored: I had ALREADY established that D1 blocks the very PRAGMAs that would
explain its behaviour, which is exactly the signal that its behaviour is not SQLite's defaults.
Detail: [local-dev-and-deploy](local-dev-and-deploy.md), [worker-review](worker-review.md) #5.

⭐⭐ **I wrote a confident platform claim into a code comment, and it cost a failed production run.** The
rebuild Workflow's comment said 4 hours/step kept a step *"well inside the per-invocation subrequest
budget"* — which quietly assumed each Workflow STEP gets its own budget. It does not: the cap is per
Worker **invocation**, and consecutive steps share one until the instance hibernates. The rebuild died 156
of 2,160 hours in with **`Too many API requests by single Worker invocation`**. **The tell was in my own
sentence** — it named "per-invocation" and then reasoned per-step, so the words contradicted themselves
and I never re-read them. Fix: cost-per-unit-of-work, not per step — `db.batch()` is ONE subrequest, so
500 statements/batch instead of 50 took a rebuilt hour from ~98 subrequests to ~10 (ui `d3e57de`), plus a
longer `step.sleep` so the instance actually hibernates. **When a comment asserts a platform limit, either
cite where it was verified or write it as an assumption.** Batch sizing is now covered by a regression
test, because it turned out to be a correctness property, not tuning.

⚠️⚠️ **`7429 D1 DB storage operation exceeded timeout which caused object to be reset` means the work
COMMITTED and the RESPONSE was lost.** Hit on both heavy DDL steps (the prune's swap batch and 0013's
`DROP TABLE`) — each looked like a hard failure and each had fully applied. **On 7429, verify
`sqlite_master` + row counts BEFORE retrying.** A blind retry of 0013 would have dropped the data the
first attempt had just rebuilt. Corollary found the same night: a resumable script must be idempotent
about its **bookkeeping** too — the prune's "nothing to do" early exit skipped recording its migration, so
re-running could never repair what the crash left half-done.

⚠️ **An ETag must cover every param the body varies on.** I nearly shipped `hourETag(latest)` on a route
whose body depends on window+counter — a conditional request for `24h` would have been answered **304
against `7d`**. Caught by asking "what else changes this body?", verified as a 200-not-304.

⚠️ **When a destructive production action is blocked, build the tool and hand over the trigger.** The
classifier refused my ad-hoc remote DELETE (correctly). The right response was not a workaround: it was a
committed, dry-run-by-default, chunked script with safety checks, tested locally, with the user running the
`--confirm`. Better artifact than the thing I was originally going to do.

## Session 2026-09-05 (late) — the unique crawl speedup, and the three bugs it fell over (detail in [unique-crawl-pipeline](unique-crawl-pipeline.md))

⚠️ **Running a thing for real finds what building it cannot.** The code was written, tested and committed;
then the FIRST actual targeted crawl exposed two more defects in minutes. (a) The crawl diff file was
overwritten per run, so producing the new transition DESTROYED the previous one — and a crawl bucket can
only be taken during its own patch, so that loss is permanent. (b) A sampling fix diffed as a game change:
two uniques "gained" two mods each and would have been published as invented 0.5.5 patch notes. **Neither
was visible in review; both were obvious the moment real data flowed through.**

⚠️ **Correct data is not a correct page.** Sunsplinter's JSON was right and the rendered page was still
wrong — HTML collapsed the newlines inside multi-line pool members, so each alternative read as one
three-clause sentence. Caught only by opening the page. A latent defect on two other pools as well.

⚠️ **A note in the backlog can be wrong in BOTH its diagnosis and its fix.** Sunsplinter was filed as
"needs regenerated `fixed`" (re-crawling can never fix it) with a proposed repair (merge the rolls into a
range) that would have stated an item the game does not have. It is a permutation unique, which the dat
says outright. **Check what the game data actually says before implementing a remembered fix.**

⚠️⚠️ **A filter that silently does nothing looks exactly like a filter that works.** I added a search-side
`mutated:false` to stop archiving Vaal-cultivated listings, then checked whether it actually bound instead
of assuming — and the answer was absurd: the filtered search still returned items reporting
`mutated: true`. **That contradiction WAS the bug.** `item.mutated` turns out to flag a cultivation-CAPABLE
unique, not a cultivated listing (the real signal is a per-mod `flags.mutated`), so the derive had been
filtering on it wrongly in BOTH directions for two patches and Hateforge was publishing 2 of its 5 mods on
the live site. Same shape as the 2026-09-04 `"nice!"` lesson, and this time chasing it paid immediately.

⚠️ **Verify a new capability by RUNNING it against the real thing, cheaply and reversibly.** The limiters'
rules matched the recorded live headers only because I spent one `diag` probe; the targeted archive was
proven by a `--limit=3` run that built a real bucket (crawl + carry-forward + manifest + the exit-1 gate)
and was then deleted. Neither would have been caught by reading the code.

⚠️ **Half the value of a "speedup" task was the correctness work hiding inside it.** The brief was "reduce
the number of queries"; the durable wins were a live data bug, failures that used to exit 0, and a stat
template cache with no expiry that would have rendered a new bucket in the previous patch's wording.

## Session 2026-09-04 — the first LEAGUE ROLLOVER (0.5.5 Forbidden Rites; detail in [league-rollover](league-rollover.md), [dat-schema-drift](dat-schema-drift.md), [pending-work](pending-work.md))

⚠️ **The blocker was never the league — it was that the community dat-schema is BEHIND at every content patch.** `schema:check` is structurally blind to it (it checks column NAMES, not row LAYOUT). There is now a version-gated override path (`extract:tables:patched`); its gate is a cross-build join, because a misplaced-but-right-SIZED column tiles the row and every width assert stays silent.

⚠️⚠️ **The one to internalise: I saw the bug, wrote it down mid-session, and routed around it.** Parsing the 0.5.5 thread by hand returned `"nice!"`; I noted "picked up a reply, not the OP", scraped it manually for my own reading, and never fixed the parser — so the site shipped a forum comment as the 0.5.5 patch notes, and the user found it. It turned out to affect EVERY league launch back to 0.2.0 (see [patch-notes-feature](patch-notes-feature.md)). **When a tool returns something absurd, that IS the bug. Chase it or write it into the backlog — never work around it silently.**

⚠️ Other lessons from it: **a "transient" that reproduces twice is not transient** — I retried a failed push instead of reading vitest's own header line, which said `c:/dev/…` (see [windows-drive-casing-vitest](windows-drive-casing-vitest.md), now covering `git -C`); **verify a gap's framing before costing it** (the Sacred Bloom hole was one item, not a missing feature — the Wildwood was already on /atlas); and **a league is NOT a major version**, which silently broke the homepage anchor ([home-since-major-rollup](home-since-major-rollup.md)).

## Session 2026-09-05 — the two 0.5.5 residuals, and BOTH were mis-framed in the backlog (detail in [dat-schema-drift](dat-schema-drift.md), [sanctum-sekhemas-data](sanctum-sekhemas-data.md), [pending-work](pending-work.md))

⚠️⚠️ **The one to internalise: a column whose values look like garbage is usually the GAME changing, not a bad offset.** `UltimatumModifiers.MapStats` had been empty for patches, so when 0.5.5 populated it the previous pass read non-emptiness as misalignment and DELETED both columns from config — throwing away the per-modifier item-rarity payout, the entire risk/reward of Trial of Chaos. They had never moved. **Prove alignment structurally** (the three tail arrays' pointers tile the variable section exactly) **and semantically** (the stat ids matched the modifier NAMES row-for-row), never by "do these values look plausible".

⚠️ **Same night: a stamp read from the LIVE environment is not provenance.** `steamBuildId` came from the Steam manifest at resolve time; Steam auto-updated overnight and a re-resolve claimed a build the tables never came from. Record provenance at extraction, in the artifact, and prefer it thereafter. Also: a hand-kept mirror list (sync:ui FILES) had drifted for months — derive it from the consumer.

⚠️ **Backlog #4 was a false premise too** (2026-09-05: /uniques already had keyword tooltips; the list page renders the detail page's tooltip). That is the fourth dead "next" item this month. `features/endgame/` is now split per mechanic (ui `95aca31`).

⚠️ Other lessons from it: **a guard placed BEFORE the thing it guards cannot see it** — `schema:patch`'s anchor check sat before the insertion point, so upstream shipping the same column was invisible and it double-inserted (now gated on `expectRowWidth`); and **a field being in the data is not evidence a page shows it** — I costed the Queen of the Forest bug as "one label on one page" from a memory's own note, when `reward.itemClass` is rendered nowhere. Grep the templates.

## Session 2026-09-05 (late) — the dev-loop review (detail in [exiledata-ui-dev-server](exiledata-ui-dev-server.md), [pending-work](pending-work.md))

⚠️ **Two of the three staleness rules in memory were WRONG when tested against the running server** ("ng serve snapshots public/", "routes need a full restart"); the real bug was a process-lifetime parse cache in the SSR interceptor, fixed in 20 lines. The experiments took minutes; each wrong note had cost hours and restarts. **Test a claim about tooling behaviour by running it before building process around it**, and when a page is stale, fetch the raw file AND the rendered page: which one is fresh tells you where the cache is.

## Session 2026-09-05 (later) — the unique-crawl assessment (detail in [unique-crawl-pipeline](unique-crawl-pipeline.md))

⚠️ **Measure before optimising the thing the user named.** The ask was "reduce the number of queries"; the measurement showed the 2 h run was a pooled throttle (search and fetch share one hardcoded budget although GGG limits them separately), so 3x comes from the limiter with zero fewer queries. Two backlog notes were wrong on inspection again (`extended` is 0.6 MB of a 22.8 MB bucket; value retunes ARE in the dat's Affixes changelog).

## Session 2026-09-05 (discovery day) — three assessments, nothing built (detail in [unique-crawl-pipeline](unique-crawl-pipeline.md), [copy-catalog-review](copy-catalog-review.md), [worker-review](worker-review.md))

⚠️ **The derive side hid a data bug no one had reported:** Sunsplinter shows 1 of 7 mods because trade reports six stats with the roll as `min==max` and the classifier keys on id + range. Found by scanning the archive for "fixed-present stat, differing ranges", not by looking at the page. **Scan the corpus for the shape a bug would leave, rather than waiting for a user to notice one item.**

⚠️ **Delegated wide reads worked when the brief demanded verification per finding.** Two subagents (one file of 5000 lines, one 4100-line worker) returned 26 findings; my spot-checks of the top three in each confirmed all six. What made it work: each finding had to carry a file:line anchor, a statement of HOW it was verified, and a CONFIRMED/PLAUSIBLE label, and the brief said "do not report anything you have not checked against the code". Still spot-check before recording, since audits have been wrong on inspection before.

⚠️ **A fixed pattern recurs in the copy that was not updated.** The 0.5.5 league-pick fix landed in `poe2scout.ts` with tests, while `currencyExchange.ts:214` and a script kept the old `find(IsCurrent)`. When fixing a pattern, grep for every instance of the OLD shape in the same repo before closing the item.

## Session 2026-08-05 — a long UI-quality run (detail in [ui-shared-primitives](ui-shared-primitives.md), [atlas-tree-feature](atlas-tree-feature.md), [pending-work](pending-work.md))

⚠️ **The through-line: over half of what a backlog or audit *asserted* was wrong on inspection.** Of 6 naming findings only ONE was real (3 renames would have made it worse); of 4 atlas-tree items 2 had a false premise; I withdrew my own `features/changes/` rename. **Verify a parked item's framing before costing it; prefer stating a fact over renaming for consistency.**

⚠️ Other lessons from it: primitives shipped **partly adopted with past-tense comments** — sweep callers in the same change; a shared primitive's **input names become the convention**; `npm run deploy` was the RETIRED Pages path; **CDN propagation lag mimics cache skew** (retry with a cache-buster before diagnosing); and **measure brotli, not raw** (a 288 KB manifest was 12 KB).

## Standing operational lessons

⚠️ **Dev-server hygiene:** if I stop the assets server on :4201, **RESTART IT**. Dev `assetsUrl` is `localhost:4201`, so a stopped assets server breaks every art/manifest fetch and reaches the user as "the passive tree won't load". Don't cycle their servers unless a test needs it.

⚠️ **"Verified live" must trace shipped slice → requested URL → served asset.** Checking the CDN merely *has* a file missed 15 dead icons for a day. And **get the URL from `app.routes.ts`, never from prose** — on 2026-08-09 I smoke-tested three flat URLs inferred from a memory's shorthand, got two 404s and briefly reported a production regression that did not exist (the routes were nested).

⚠️ **Build the thing and look at it.** 2026-08-09: the user rejected hex swatches (*"a text description isn't very useful to me"*), and once a real preview existed they picked the option I had argued AGAINST, correctly. A temp page in `exiledata-ui/public/` beats any amount of my reasoning about visuals — see [no-artifacts](no-artifacts.md) for the shape, and note it breaks the build if left there.

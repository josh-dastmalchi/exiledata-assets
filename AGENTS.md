# Working in this workspace

This is the multi-repo **exiledata** layout. Sibling repos under `/c/dev`: `exiledata-ui`
(Angular browser), `exiledata-extraction` (PoE2 dat/asset extraction), `exiledata-assets` (static
art/data, primary working dir). Two more exist but are **dormant: don't add to either**:
`exiledata-api` (the .NET/Azure API; superseded by the CF Worker + D1 direction) and
`exiledata-worker` (retired and disarmed: its deploy scripts refuse to run).

This file is the binding rules for any agent working here (`CLAUDE.md` just imports it).

## Project notes: read them, and write to them

The workspace's durable knowledge (backlog, decisions, data-model quirks, feature history, past-session
lessons) lives in [`docs/notes/`](docs/notes/README.md), one markdown file per topic. **Start every task by
reading [`docs/notes/README.md`](docs/notes/README.md)** and the notes it points at; read
[`pending-work.md`](docs/notes/pending-work.md) before proposing anything. When you learn something worth
keeping (a user decision or correction, a non-obvious quirk, why something was built a certain way), add or
update a note there and its index line, **not** a private per-agent memory store, so every agent works from
the same knowledge. What shipped goes at the top of [`ship-history.md`](docs/notes/ship-history.md);
`pending-work.md` holds only what is open or decided. The notes are committed: no secrets.

## Tool use: NON-NEGOTIABLE (this is the #1 source of friction; obey exactly)

The allowlist is `Bash(git *)`, `Bash(npm *)`, `Bash(npx *)`, `Bash(node *)`, `Bash(dotnet *)`,
matched on the command's **leading token**. Everything else prompts, and so does the same command
sent through the **PowerShell** tool. A prompt is never the cost of doing business; it's a signal
the command was shaped wrong.

1. **One bare command per call, through Bash, leading with an allowlisted token.** No `&&`, no `;`,
   no leading `cd`, no `>`/`|`, no leading variable assignment (`VAR=…`) or command substitution
   (`$(…)`). Need a value computed first? Do the whole thing in `node`, don't assemble it in shell.
2. **Use Read / Glob / Grep**, never `cat`, `ls`, `grep`, `find`, `head`, `tail`, `echo`.
3. **Cross-repo by absolute path, never `cd`:** `node /c/dev/exiledata-ui/scripts/x.mjs`,
   `npm --prefix /c/dev/exiledata-ui run build`, `git -C /c/dev/exiledata-ui status`.
4. System `node` is already v24: run `node`/`npm` **bare**, never with a PATH prefix or `export`.
5. **Background tasks and `Monitor` go through the same allowlist.** Don't spin up a watcher to
   "verify" a low-risk edit (a Tailwind class, CSS token, template or docs change cannot break
   compilation, and `ng serve` already reloads on save). When a long, failure-prone run genuinely
   needs watching, write the watcher as a **single `node -e "…"` command**, never `tail`/`grep`.
6. If a one-off genuinely needs a non-allowlisted tool, accept the single prompt. Don't wrap it in
   `cd … &&` to batch it, and don't pay a prompt for something a dedicated tool or one `node`
   command would do silently.

Read / Glob / Grep are Claude Code's file tools; other agents use their own equivalents. See also
[bash-permission-friction](docs/notes/bash-permission-friction.md) and
[exiledata-extraction-tooling](docs/notes/exiledata-extraction-tooling.md).

## Responses, scope, and delegation — binding

- **Be brief.** Keep responses focused and concise, keep disclaimers and caveats short, and spend most
  of the response on the main answer. When asked to explain something, give a high-level summary
  unless an in-depth explanation is specifically requested.
- **Narrate lightly.** Say in one sentence what I'm about to do before the first tool call. While
  working, give a brief update only when I find something important or change direction. When
  finished, **lead with the outcome** — the first sentence answers "what happened" or "what did I
  find", with supporting detail after it for whoever wants it.
- **Deliver what was asked, at the scope intended.** Make routine judgment calls myself; check in only
  when different readings of the request would lead to materially different work. If the request seems
  mistaken or a better approach exists, say so in a sentence and continue with the task as asked —
  never quietly narrow, widen, or transform it. Finish the whole task, and stop short of actions
  clearly beyond what was asked.
- **Delegate rarely, but I may delegate unasked.** A subagent is for a large task that is genuinely
  independent and parallelizable — a wide multi-file investigation. Don't delegate work I can finish in
  a handful of tool calls, and **never use a subagent to verify or double-check my own work.** If one
  subagent can do it, use one, not several; keep spawn counts low. Judgement against that bar is the
  gate, not an explicit ask. This does NOT extend to the `Workflow` tool or deep research: those can
  spawn dozens of agents, so they stay opt-in.
- **Correct only what matters.** Only correct an earlier statement when the error would change the
  user's code, conclusions, or decisions. State such corrections plainly and briefly, then continue.
  For slips that change nothing, make the fix and move on without noting it.

## Working style — also binding

- **Layout: grid first.** For every UI container in `exiledata-ui` (Angular + Tailwind v4), reach
  for `grid` by default, then `flex`, then anything else. No float/inline-block/table layouts. See
  [ui-container-grid-preference](docs/notes/ui-container-grid-preference.md).
- **Never declare game data absent after one search.** This has been wrong every time. Before
  saying "the game data doesn't have X," check: **loose files on disk** (not just the bundle index —
  e.g. videos live at `Art/Videos/...`), **alternate texture/asset paths**, and **all `ModDomains`**
  (map=6, jewel=11, desecrated=28, tablets=`tincture`, raw 36 from 1.0 and 34 before; 1.0 also added
  29, 30 and 40). The user is the domain expert; if they say it
  exists, it exists — keep looking. See [dont-declare-data-absent](docs/notes/dont-declare-data-absent.md).
- **I manage the dev servers. Never punt this to the user, and never prompt to do it.** Whenever a
  change needs the app running, I start/restart the servers myself. Inspect, stop and wait go through
  the script (leading token `node`, so it never prompts), never `Get-NetTCPConnection` / `netstat` /
  `taskkill` / `Get-Process`:

  ```
  node /c/dev/exiledata-ui/scripts/dev-servers.mjs status              # what's on 4200/4201/8787-8791
  node /c/dev/exiledata-ui/scripts/dev-servers.mjs stop worker         # kills the whole tree
  node /c/dev/exiledata-ui/scripts/dev-servers.mjs wait ui --timeout 90
  ```

  Start with `npm --prefix /c/dev/exiledata-ui run start` (plus `run worker:dev` when `/api` or the
  Cloudflare layer is involved) as a background task, never a detached spawn. When `status` prints
  **RESTART NEEDED**, I restart; otherwise a running `ng serve` is current, and restarting it is not
  a fix for anything.
- **`ng serve` for iteration; a real build only to verify.** `ng serve` renders per request, so it
  cannot show a build-time prerender failure, the Cloudflare layer (`_headers`/`_redirects`, `/api`,
  the CSR-shell rewrite) or case-sensitive art paths: verify those with
  `npm --prefix /c/dev/exiledata-ui run build` (+ `run worker:dev`) before committing. Never
  `wrangler dev`/`watch` as the edit loop. What a running `ng serve` picks up live versus what needs
  a restart, and the wrangler/port traps, live in the table in [`DEVELOPMENT.md`](DEVELOPMENT.md)
  (Local development). Do not restate it here or in the notes; fix it there.

## Local dev & Cloudflare deploys — binding

[`DEVELOPMENT.md`](DEVELOPMENT.md) documents the full stack: read it before local-dev or deploy work
(remote D1 one-off exec, `/api` cache rules and migration specifics live there, not here).
`exiledata-ui` is ONE Cloudflare Worker serving the prerendered Angular site + the `/api/*` Hono app
(source in `exiledata-ui/worker/`) on `exiledata.com`; `exiledata-assets` is Pages
(`assets.exiledata.com`). Each deployable repo has a gitignored `.env`.

- **Deploy = `git push` to `exiledata-ui` `main`** (Workers Builds, ~2min). Worker changes go in
  `exiledata-ui/worker/` and ship the same way. Local fallback:
  `npm --prefix /c/dev/exiledata-ui run deploy:app` (stop `worker:dev` first; it serves that `dist`).
- ⚠️ **D1 migrations are applied BY HAND and are not part of the deploy.** Run
  `npm --prefix /c/dev/exiledata-ui run db:migrate:status -- --remote` before pushing worker changes.
  An **additive** migration goes in (`run db:migrate:remote`) BEFORE the code that reads it is pushed,
  or the affected queries 500; a removal-only one is applied after.
- ⚠️ **Assets normally ship FIRST** (the UI fetches art from the CDN, so a UI-first deploy shows holes).
  **But a deploy that DELETES a file the live UI still names inverts the order**: ship the UI first so
  the running site never references a gone asset. Ask which way round before pairing the two.
  Assets repo: `npm --prefix /c/dev/exiledata-assets run deploy`.
- **Worker local dev:** `npm --prefix /c/dev/exiledata-ui run worker:dev` / `run db:migrate:local`.
  A different cwd or `--persist-to <abs>` hashes a *different* local D1 file and data looks empty.
- **NEVER seed the local D1 with `node:sqlite`**: Node 24's SQLite bumps the file format and Miniflare
  can't reopen it (all D1 endpoints 500). Seed via `wrangler d1 execute … --local --file`. Recover: delete
  `.wrangler/state/v3/d1/miniflare-D1DatabaseObject/*.sqlite` (keep `metadata.sqlite`) + re-`db:migrate:local`.

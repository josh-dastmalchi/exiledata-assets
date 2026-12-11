---
description: "How to avoid permission prompts — use dedicated tools, keep Bash commands bare and simple"
type: feedback
updated: 2026-12-11
---

# Bash permission friction

**The binding rule now lives in [`exiledata-assets/AGENTS.md`](../../AGENTS.md) ("Tool use — NON-NEGOTIABLE") — treat it as an instruction, not a suggestion. This note is the rationale.** The user escalated this to the binding rules file (then CLAUDE.md, now AGENTS.md) after repeated relapses, because recalled memories arrive as background context I don't reliably act on.

The user's allowlist permits `Bash(npm *)`, `Bash(node *)`, `Bash(git *)`, `Bash(npx *)`, `Bash(dotnet *)` — but NOT `cat`, `ls`, `echo`, `grep`, `head`, `tail`, `find`, or compound commands with `cd`/`&&`/`;`/redirects. Every prompt comes from defeating that allowlist.

**Why:** the matcher checks the command prefix. `cat …`, `ls …`, and `n24=…; export PATH=…; npm …` don't match any allow rule, so they prompt.

**How to apply:**
- Read files with the Read tool, not `cat`. List/find with Glob, not `ls`. Search with Grep, not `grep`. These integrate with permissions and never prompt.
- Run `npm`/`node`/`git`/`npx` bare and single — no PATH prefix, no `export`, avoid chaining with `;`/`&&` when a single command will do. See [exiledata-extraction-tooling](exiledata-extraction-tooling.md) (system node is already v24).
- **Never lead with `cd` and never chain `&&`/`;` or add `>redirects`** — the matcher keys on the command's PREFIX, so `cd … && node …` matches no rule and prompts. To target another repo without `cd`: run scripts by ABSOLUTE PATH (`node /c/dev/exiledata-ui/scripts/copy-catalog.mjs`) and use `npm --prefix /c/dev/exiledata-ui run build`. Both keep `node`/`npm` as the prefix, so they hit the allowlist regardless of cwd. (This is the multi-repo exiledata layout — ui, extraction, assets, api are siblings under /c/dev.)
- **Dev-server process management goes through `node /c/dev/exiledata-ui/scripts/dev-servers.mjs`
  (`status` / `stop <ui|worker|assets|all>` / `wait <target> --timeout N`), never
  `Get-NetTCPConnection` / `netstat` / `taskkill` / `Get-Process`.** Added 2026-08-01 after the user
  called this out: *"you have to prompt whenever you manage these processes - can we fix that?"* Finding
  a listener and killing its tree is inherently non-allowlisted shell work, so the fix is to move it
  INSIDE a node script — node may spawn netstat/taskkill freely, because only the leading token is
  matched. The general lesson: when a recurring job can't be shaped to fit the allowlist, wrap it in a
  committed `node` script rather than paying the prompt each time. The script also encodes the port
  traps (IPv6 `[::1]:4200`, wrangler zombies serving a stale asset manifest, wrangler walking 8787→8789)
  — see [exiledata-ui-dev-server](exiledata-ui-dev-server.md) and [local-dev-and-deploy](local-dev-and-deploy.md).
- **`Monitor`/background-task friction is now a binding rule in AGENTS.md (points 5–6 of "Tool use").** Rationale: the Monitor tool and Bash `run_in_background` go through the same allowlist; a `tail|grep` watcher is compound → always prompts, and a pipe can't be allowlisted. Don't watch low-risk edits (a Tailwind/CSS/HTML change can't break compilation, and `ng serve` already reloads on save; HMR itself is off); when a watcher is truly needed, express it as one `node -e` command, not `tail`/`grep`. (Flagged 2026-07-12 after a `tabular-nums` one-liner triggered a monitor permission prompt; user's principle: a prompt signals the command was shaped wrong, not a cost of doing business.)

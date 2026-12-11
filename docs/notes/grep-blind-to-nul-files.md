---
description: "Grep/ripgrep SILENTLY SKIPS files containing a NUL byte, so \\\"no matches found\\\" is not proof of absence — it hid a dead routerLink through two repo-wide audits"
type: feedback
updated: 2026-12-11
---

# Grep is blind to NUL files

**`Grep` treats a file containing a NUL byte as BINARY and skips it silently.** The result is an ordinary
"No matches found" — no warning, no file list, nothing to notice. So in this workspace a negative Grep
result is NOT proof of absence.

**How it bit (2026-08-04, exiledata-ui):** after retiring the `/changes` route I grepped the whole `src/`
tree twice for links to it and got zero hits both times. The dead link was sitting in
`entity-history.ts:24` — `routerLink="/changes"` — on every unique/gem/item detail page's version badge.
It only surfaced because I opened the file for an unrelated reason.

**Why the NUL was there, and the fix:** deliberate, not corruption — a hunk-cache key joining two
arbitrary strings with a separator that cannot occur in either, written as a literal control byte inside a
template literal (`const key = <backtick>${a}<NUL>${b}<backtick>`). The intent is sound; only the encoding
was wrong. Writing the same character as a **backslash-u escape** keeps behaviour identical and makes the
file greppable again. Two files had it (`entity-history.ts`, `catalog-changes.ts`); both fixed.

⚠️ **I have produced these myself, twice.** An `Edit` turned template-literal separators into NUL bytes in
`resolve-unique-retunes.ts` (fixed by joining on an escaped unit-separator), and I then wrote NUL bytes
into THIS memory file while trying to document the problem. **Never type a control character into a file —
name it or escape it.** If a code block needs to show one, write `<NUL>` or the escape, never the byte.

**What to do:**
- When a Grep negative is load-bearing (auditing for dangling links/refs before deleting a route, symbol,
  or file), confirm with a NUL-safe pass: a `node` script that reads files and matches itself, or find the
  offenders first — `walk(dir).filter((f) => readFileSync(f).includes(0))`.
- Since 2026-10-14 both repos' `check` scripts fail on a NUL byte in tracked source: exiledata-ui
  `scripts/check-nul.mjs` (ui `aa540b1`, runs in `npm run check` and so in the pre-push hook) and
  `dat-export/check-nul.ts`. Generated data (`data-src/`, `public/`) is not scanned, so it can still hide one.
- Related, same family: trusting a regex over HTML attribute order (the retracted "Atlas rail is missing"
  finding), and a `>Uniques<` probe that matched the NAV rather than the page. **When a probe returns a
  surprising NEGATIVE, re-derive the probe before believing it.** See [pending-work](pending-work.md).

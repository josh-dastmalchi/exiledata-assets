---
description: "When the working tree holds unrelated in-flight work, stage commits BY FILE and check `git diff --cached --stat` before committing — a wholesale `git add <file>` swept atlas script entries into a dependency commit on 2026-07-31 after I had promised it wouldn't."
type: feedback
updated: 2026-07-31
---

# Stage by file, not wholesale

These repos routinely carry a large uncommitted feature while something small and unrelated needs to
ship (2026-07-31: dependency bumps landing on top of in-flight Atlas v1 across three repos). So
"commit everything" is almost never right, and I told the user I'd isolate the dep changes.

I then staged `dat-export/package.json` **as a whole file** — and it carried the Atlas `resolve:atlas` /
`extract:atlas-art` script entries and the `resolve`-chain edit into the dependency commit (`1ee6995`).
`npm run resolve` was broken at that commit, referencing resolver files that only arrived one commit
later. Harmless in the end (extraction has no CI or deploy) but the claim I'd made was false.

**Why:** a single file can contain two unrelated changes. Picking files precisely isolates *files*, not
*changes* — and I reasoned at the file level while promising at the change level.

**How to apply:**
- Before committing, run `git diff --cached --stat` **and actually read the per-file diff** of any file
  that could plausibly hold unrelated edits — `package.json`, config, barrel/index files, route tables.
  A stat line proves the file set, never the content.
- When one file genuinely holds both, either accept and *say so* in the commit message, or split it with
  a targeted edit — don't silently ship the mix.
- Verify **after** the commit hooks run, not just before: `lint-staged` runs `eslint --fix` + prettier on
  staged files, so the committed tree can differ from what I verified. Build the committed tree before
  pushing when the push deploys ([hold-pushes-until-asked](hold-pushes-until-asked.md)).

Related: [hold-pushes-until-asked](hold-pushes-until-asked.md), [pending-work](pending-work.md), [verify-my-own-wiring-first](verify-my-own-wiring-first.md).

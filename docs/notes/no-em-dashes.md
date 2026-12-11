---
description: "NEVER use an em dash — in site copy, in my responses, or in new code/comments. Game text is exempt: GGG's own words are quoted verbatim."
type: feedback
updated: 2026-08-06
---

# Never use an em dash

**Never use an em dash (—).** User, 2026-08-06: *"let's also get rid of all the em dashes - here and
throughout the site. never use an em dash."* Applies to site copy, to my chat responses, and to new code
and comments I write. Use a comma, a colon, parentheses, a full stop, or a spaced hyphen (the user's own
form: they wrote "em dashes - here and throughout").

**Why:** a stated writing preference. Not negotiable, and it is not a matter of typographic correctness.

**How to apply:**
- ⚠️ **GAME TEXT IS EXEMPT.** User: *"if the game data has em dashes, don't change that. I am only
  interested in changing our use of em dashes for prose."* GGG's keyword definitions, patch-note titles
  and unique flavour text ("rhoaback riders—death charging from the sands") are quoted verbatim and keep
  their punctuation. After the 2026-08-06 sweep, exactly 30 remain in the served data and all 30 are
  GGG's. **Any new one is a regression; those 30 are not.**
- **Check for STRUCTURAL uses before any sweep.** `unique-retunes-match.ts` has
  `.replace(/[–—]/g, '-')`, a text normaliser — rewriting the em dash inside that character class turns
  it into a broken range `[–-]`. That single line is why a blanket find-and-replace across the
  extraction repo is unsafe.
- **En dashes are NOT in scope.** Numeric ranges (`(5–8) to Strength`, `damageMin–damageMax`) use `–`
  and stay.
- **The right test is what reaches the SERVED data**, not what is in the source: scan
  `exiledata-ui/public/data/**` and classify each hit as ours or the game's. Console/log output and code
  comments are developer-facing, not "the site" — left alone in the 2026-08-06 sweep (838 in UI comments,
  ~200 in extraction console strings). Say so rather than pretend the repo is clean.

The 2026-08-06 sweep: 186 rewritten in `exiledata-ui/src` + `scripts` (rendered text only), and 1852 →
30 in the served data. Most of the data count was ONE generated separator, see [ritual-feature](ritual-feature.md).

---
description: "Market suggestions are computed from past-league evidence only, never from the user's own habits. When this league diverges from history, GATE the suggestion out; never show a warning (user, 2026-12-11)"
type: feedback
updated: 2027-01-01
---

# Suggestions: evidence only

Market/currency suggestions must be **computed purely from historical evidence** (the past softcore
challenge leagues in cx_daily). Never encode the user's own trading habit as a rule or a featured line, even
after backtesting it: the backtest of their habit is for the conversation, not for the product.

And when the current league's trend lines differ significantly from history (e.g. Forbidden Rites inflating
faster than any past league), the history is weaker evidence, so **hide that suggestion; never render a
divergence note or warning**. The outlook's per-currency backtest gate already does this. Same rule as
[no-site-disclaimers](no-site-disclaimers.md).

**Why:** the user, 2026-10-06, rejecting my "your rule as one line" pitch: "we shouldn't take what I've
previously done as the rule, we should only calculate from evidence. we should also note if the trend lines
differ significantly from history". The "note it" half was retired on 2026-12-11 (*"don't show warnings."*),
which is why divergence gates a suggestion out rather than labelling it.

**How to apply:** present outcomes as distributions over past leagues (median, worst, how many agreed,
n), never as advice; with n≈4 leagues, detect divergence by "outside the past leagues' range" rather than
inventing statistics. See [currency-analytics-rollup](currency-analytics-rollup.md).

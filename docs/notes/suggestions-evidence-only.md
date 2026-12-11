---
description: "Market suggestions are computed from past-league evidence only, never from the user's own habits. When this league diverges from history, GATE the suggestion out; never show a warning (user, 2026-12-11)"
type: feedback
updated: 2026-12-11
---

# Suggestions: evidence only

Market/currency suggestions must be **computed purely from historical evidence** (the past softcore
challenge leagues in cx_daily). Never encode the user's own trading habit as a rule or a featured line, even
after backtesting it: the backtest of their habit is for the conversation, not for the product.

And every suggestion surface must **say when the current league's trend lines differ significantly from
history** (e.g. Forbidden Rites inflating faster than any past league), because then the history is weaker
evidence.

**Why:** the user, 2026-10-06, rejecting my "your rule as one line" pitch: "we shouldn't take what I've
previously done as the rule, we should only calculate from evidence. we should also note if the trend lines
differ significantly from history".

**How to apply:** present outcomes as distributions over past leagues (median, worst, how many agreed,
n), never as advice; with n≈4 leagues, detect divergence by "outside the past leagues' range" rather than
inventing statistics. See [currency-analytics-rollup](currency-analytics-rollup.md).

**Update 2026-12-11: the "say when it differs" half is RETIRED.** User: *"don't show warnings."* When the current
league diverges from history, hide that suggestion (the outlook's per-currency backtest gate already does this);
never render a divergence note. Same rule as [no-site-disclaimers](no-site-disclaimers.md).

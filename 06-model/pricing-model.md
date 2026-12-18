# The Model · FinWise

> Module 6 · Validate a Pricing Model Before Committing. The pricing recommendation memo for FinWise.

## Stage + model

- **Stage:** Stage 1: Value Creation
- **Why this stage:** _(not filled in)_
- **Model:** Freemium
- **Pricing bet:** Is packaging matched to value?

_____

## Recommendation

After the reverse trial, move users who don't upgrade to a permanent free tier instead of locking them out. The free tier keeps the core value: connecting real data, viewing a personalized 30-day forecast (manual refresh), and unlimited view-only invites for accountants and finance teammates. The paywall moves to the recurring-value features: weekly auto-refreshed forecasts, what-if scenarios, forecast history, and editing or commenting for collaborators. This applies to new trial users only and follows the onboarding test. FinWise gives up some early upgrades from users who would have paid to keep basic forecasting, and it takes on free-tier support and data costs.

_____

## Model signal

- **Leading indicator it should move:** Onboarding Completion Rate (real data imported and first personalized forecast viewed within 24 hours) should move first, because the free tier only works if users reach real value before the trial ends. The next signals are the share of free users returning weekly and the number of accountant invites accepted, since those feed the collaboration loop that freemium is meant to scale.

_____

## Memo

**FinWise pricing recommendation: test a freemium packaging change**

**To:** FinWise leadership team
**From:** Sandip, Senior Product Manager
**Decision requested:** Approve a packaging test. This is not a launch.

**Problem**
FinWise has product-market fit at $10M ARR, but only 2% of trials convert to paid and 40% of paid users remain after one year. Growth leans on paid acquisition, which shows diminishing returns. More engagement has not meant more revenue: modeling usage rose from 10.8% to 58.1% (Nov 2023 to Sep 2024) while conversion stayed flat (2.05% to 2.08%).

**Where we are**
Stage 1, Value Creation. Value is not yet proven at the point of decision, so price-level changes are premature. The open question is whether packaging puts the free/paid line where users start needing more.

**Recommendation**
Adopt a freemium model. After the reverse trial, users who don't upgrade move to a permanent free tier instead of being locked out.

- **Free:** connect real data, view a personalized 30-day forecast (manual refresh), and unlimited view-only invites for accountants and finance teammates.
- **Paid:** weekly auto-refreshed forecasts, what-if scenarios, forecast history, and editing or commenting for collaborators.
- **Scope:** new trial users only, after the onboarding test reads out.
- **Trade-off:** we give up some early upgrades from users who would have paid to keep basic forecasting, and we take on free-tier support and data costs.

**Why this, why now**
- A free tier lets the collaboration loop (owner shares, accountant joins) spread the product without more acquisition spend.
- The paywall sits on recurring value, which matches the weekly review habit we want to build.
- No price increase, so no direct churn exposure from higher prices.

**Supporting data signal**
Onboarding Completion Rate (real data imported and first personalized forecast viewed within 24 hours) should move first, because the free tier only works if users reach real value before the trial ends. Next signals: the share of free users returning weekly and accountant invites accepted, which feed the collaboration loop.

**Risks and open items**
- The indicator is unvalidated: the closest proxy (import usage) did not move with conversion (correlation about -0.05), and there is no onboarding completion baseline.
- Current packaging and willingness-to-pay data are not available, so the free/paid split is a proposal.
- Success metrics change: free-to-paid conversion over a longer window, downgrades vs. cancellations, and cannibalization of would-be payers.

**Next step**
Approve the onboarding A/B test first. I will return with baselines, a power calculation, and guardrail thresholds before a packaging test.

_____

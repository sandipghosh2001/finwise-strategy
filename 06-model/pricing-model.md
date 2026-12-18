# The Model · FinWise

> Module 6 · Validate a Pricing Model Before Committing. The pricing recommendation memo for FinWise.

## Stage + model

- **Stage:** Stage 1: Value Creation
- **Why this stage:** FinWise's value isn't proven yet. Only 2% of trials convert, and 40% of paid users stay after one year (the figure from growth-bet.md). Feature adoption has risen sharply without moving conversion: Modeling usage went from 10.8% to 58.1% while conversion held at 1.9–2.1% for 13 months. Import usage (the best available proxy for onboarding) also showed no relationship with conversion (correlation about -0.05). Price changes would be premature because the data points to users not reaching a meaningful outcome, not to users who see the value and balk at the cost.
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
**Decision requested:** Approve a packaging test, sequenced after the onboarding test. This is not a launch and not a price change.

**Problem**
FinWise has product-market fit at $10M ARR, but only 2% of trials convert to paid and 40% of paid users stay after one year. Growth leans on paid acquisition. More engagement has not produced more revenue: Modeling usage rose from 10.8% to 58.1% while conversion held at 1.9–2.1% for 13 months. Import usage, our best proxy for onboarding, shows no relationship with conversion (correlation about -0.05).

**Where we are**
Stage 1, Value Creation. The data points to users not reaching a meaningful outcome, not to users who see the value and balk at the cost. Price-level changes would be premature. Packaging is a different question: it asks where the free/paid line sits relative to the moment users start needing more.

**Recommendation**
Adopt a freemium model. After the reverse trial, users who don't upgrade move to a permanent free tier instead of being locked out.

- **Free:** connect real data, view a personalized 30-day forecast (manual refresh), and unlimited view-only invites for accountants and finance teammates.
- **Paid:** weekly auto-refreshed forecasts, what-if scenarios, forecast history, and editing or commenting for collaborators.
- **Scope:** new trial users only, after the onboarding test.
- **Trade-off:** we give up some early upgrades from users who would have paid to keep basic forecasting, and we take on free-tier support and data costs.

**Why this, why now**
- Users who haven't reached value can't judge price. Keeping the core outcome free and charging for recurring value ties payment to the benefit users have already felt.
- Free view-only invites let the collaboration loop (owner shares, accountant joins) spread the product without more acquisition spend.
- No price increase, so no direct churn exposure from higher prices.

**Supporting data signal**
Onboarding Completion Rate (real data imported and first personalized forecast viewed within 24 hours) should move first, because the free tier only works if users reach real value before the trial ends. Next signals: the share of free users returning weekly and accountant invites accepted, which feed the collaboration loop.

**Risks and open items**
- The indicator is unvalidated. We have no onboarding completion baseline, and the proxy did not track conversion.
- The 40% retention figure comes from `growth-bet.md`. The monthly funnel table cannot confirm it.
- Current packaging and willingness-to-pay data are unavailable, so the free/paid split is a proposal.
- Success metrics change: free-to-paid conversion over a longer window, downgrades vs. cancellations, and cannibalization of would-be payers.

**Next step**
Approve the onboarding A/B test first. I will return with baselines, a power calculation, and guardrail thresholds before a packaging test.

_____

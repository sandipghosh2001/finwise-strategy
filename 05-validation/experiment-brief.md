# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** This method fits because the hypothesis changes one clear variable (guided, personalized onboarding vs. the current trial experience) and the primary outcome, trial-to-paid conversion, needs a clean causal read. User-level randomization works because trial users don't interact with each other, so there is no spillover, and a bandit isn't needed because there's no real business cost to an even split at about 2% baseline conversion.

_____

## Hypothesis + primary metric

If we Show a guided onboarding flow that connects the user's bank account (or statement upload) and generates their first personalized 30-day cash flow forecast. for New trial users, randomly assigned 50/50 at sign-up to the guided flow or the current onboarding experience., we expect to see Onboarding Completion Rate goes up in the guided arm vs. control, and trial-to-paid conversion follows (target 2% → 2.5–3%, as an experimental target, not a prediction)..

**Primary metric:** Onboarding Completion Rate

**Success threshold:** A lift in Onboarding Completion Rate of at least 10 percentage points over control, read at 8 weeks. Below that, it's a Modest Win and we iterate.

_____

## Guardrail + read date

- **Guardrail:** Onboarding abandonment (users who start the guided flow and exit before viewing a forecast) must not rise by more than 5 percentage points vs. control, and 30-day paid churn must not rise by more than 10% relative to control.
- **Read date:** 8 weeks after launch, no earlier. Enroll new trials for the full 8 weeks (whole weekly cycles), and don't peek at results before then.

_____

## Next moves

- **If it clears your threshold:** If it clears your threshold (Onboarding Completion Rate up at least 10 points vs. control at 8 weeks, with no guardrail breach) Roll out the guided onboarding to all new trials, then test whether the completion lift carries through to trial-to-paid conversion. Next test: the weekly return mechanic (streak plus Monday forecast email) on users who completed onboarding.
- **If it doesn't:** First check whether the flow itself caused problems: onboarding abandonment, drop-off at the bank-connect and confirm-inputs screens, and 30-day paid churn. Then iterate on the weakest step (for example, offer upload-first or auto-confirm detected items) and rerun, instead of adding features. If completion rises but conversion doesn't, move the next test to a different lever (such as pricing or the paywall) rather than more onboarding changes.

_____

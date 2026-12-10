# The Solution · FinWise

> Module 2 · Optimize Acquisition and Activation Flows. The onboarding solution and the Aha moment that makes value land.

## Aha moment

A new user imports their business financial data and generates and views their first personalized cash flow forecast within 24 hours, enabling them to understand whether their business has enough cash to cover upcoming expenses.

**The moment of realization:** “I now know whether my business has enough cash to meet its upcoming financial obligations.”

- **Key action:** Generate and view a personalized cash flow forecast using actual business financial data.
- **Immediate value:** Gain visibility into cash availability, upcoming expenses, and potential cash shortfalls.
- **Repeatable behavior:** Return weekly to review updated cash flow forecasts and make informed financial decisions.
- **Measurable activation event:** Percentage of new trial users who successfully import financial data and generate and view their first cash flow forecast within 24 hours.

This Aha moment directly supports my onboarding experiment and provides a natural opportunity for users to share financial insights with accountants, auditors, or finance team members, initiating the collaboration growth loop.

_____

## Onboarding prototype

**Screens:**

- **Screen 1 — Sign Up:** Start your free trial by creating an account.
- **Screen 2 — Connect Financial Data:** Connect your business bank account or upload a financial statement to enable personalized insights.
- **Screen 3 — Confirm Financial Inputs (only if required):** Confirm missing expected income and expenses to complete the forecast.
- **Screen 4 — Your Cash Flow Forecast (Aha Moment):** View your personalized 30-day cash flow forecast and discover whether your business has enough cash to cover upcoming expenses.

[Prototype link](https://claude.ai/artifact/MEPz7sJikb7yHoW1YVW7ET)

_____

## Why this activates

What the flow changes

The new flow goes from sign-up to a personalized 30-day cash forecast in four screens: Sign up, Connect data, Confirm inputs (only if required), and Forecast.
Every step on the path is either needed to build the forecast or is the forecast itself. Setup steps that don't feed it are removed.
The Aha moment is "I now know whether my business has enough cash to cover upcoming obligations." The user reaches it using their own data, not a demo.

Friction removed

Blank-slate effort: the user connects a bank account or uploads a statement. Income, bills, and payroll are detected automatically instead of entered by hand.
Setup before value: there are no profile, preference, or feature-tour steps ahead of the forecast.
Unnecessary questions: Screen 3 appears only when data gaps exist, and it asks for three confirmations at most. Each has a suggested default and a "Skip and use estimates" escape.
Delayed payoff: the import shows live progress, and the forecast arrives with a clear verdict (covered or at risk) and a named next action.

Why this should keep more trial users

Value arrives in the first session, which is the first-value milestone your hypothesis targets. Users see the product's benefit before the trial window starts to expire.
The output is decision-relevant: it shows the lowest balance, its date, and a "what if invoice #1042 is paid…" scenario. This builds trust in the product's accuracy and gives users a reason to return weekly.
The share-with-accountant action and the weekly update toggle sit right after the Aha moment. They begin the collaboration loop and the repeat behavior.

Link to the Module 1 bet

This flow is the treatment for the A/B test: personalized, guided onboarding that gets users to their first actionable cash flow insight within 24 hours.
It targets value realization, not feature adoption.
It improves the monetization efficiency of the existing funnel (the baseline of about 2% trial-to-paid) before any spend on acquisition, referrals, or pricing.

Measurement hooks (instrumented in the prototype)

Events: signup_completed, data_imported, inputs_confirmed, forecast_viewed, forecast_shared.
Activation = share of new trials that import data and view their first forecast within 24 hours.
Primary metric: trial-to-paid conversion, with a target of 2% → 2.5–3%. This is a hypothesis to test, not an observed result.
Guardrails: onboarding abandonment and 30-day paid churn.

Commitment: I will ship this flow as the single treatment arm and judge it only on the pre-registered metrics above.

Open items:

The 24-hour window, the 6–8 week test duration, and the sample size still need a power calculation.
The prototype's data is fictional, so it shows no real accuracy or conversion evidence.

_____


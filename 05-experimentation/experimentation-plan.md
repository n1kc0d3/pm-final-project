# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

A/B test of the One-Click Compliance Checklist (B1a) for RouteLogic Velocity delivery drivers. Drivers currently abandon the Log Compliance Checks step and fall back to texting the dispatcher or paper manifests. The test checks whether pre-filled, one-tap checks raise completion of that step before full rollout. Source material: [hypothesis and metrics](../03-analytics/hypothesis-and-metrics.md), [problem hook](../01-product-thinking/problem-hook.md), and the M4 PRD ([roadmap-prd-prototype](../04-roadmap/roadmap-prd-prototype.md)).

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | Based on driver interviews about the three-screen "Mark Delivered" flow and crashes, and on coordinator data showing the compliance step takes 14.6 minutes with 65% drop-off, I believe that pre-filling compliance checks from route data with one-tap confirmation will result in more delivery drivers completing the Log Compliance Checks step, as measured by a 10 percentage-point increase in completion rate (35% to 45%) within 30 days. I will protect Route Optimizer usage (71% baseline) and median time to complete the step (14.6 min), and make a go/no-go decision after 30 days. |
| Experiment design (A/B, etc.) | A/B, 50/50 split. **A (control):** current Log Compliance Checks step, including the three-screen "Mark Delivered" flow. **B (variant):** One-Click Compliance Checklist v1 (B1a): pre-fill from route data, one tap per check, autosave on each tap, and a flag action that opens the existing exception path. |
| Primary metric | Step completion rate. Baseline 35% (65% drop-off; coordinator data, driver baseline pending). Target: +10 pp (35% → 45%). |
| Guardrail metric | Route Optimizer usage. Baseline 71% overall (drivers 72%, coordinators 85%). Must not fall below 71%. |
| Second guardrail | Median time to complete Log Compliance Checks. Must not rise above the 14.6 min control median. |
| Decision rule (ship / iterate / kill) | **Ship** if completion rate in B is at least 10 pp above A, significant at α = 0.05 (two-sided, 80% power), Route Optimizer usage stays at or above 71%, and median time in B is no higher than 14.6 min after 30 days. **Iterate** if completion rate in B is significantly higher than A but by less than 10 pp, or if the direction is positive but not significant. If completion rate is significantly higher but median time rises above 14.6 min, iterate, not ship. **Kill** if completion rate in B is no higher than A, or if Route Optimizer usage falls below 71%. |

## A/B brief

### Parameters

| Parameter | Decision |
|---|---|
| Feature under test | One-Click Compliance Checklist v1 (B1a) |
| Persona | Delivery drivers |
| Expected outcome | Higher completion at the Log Compliance Checks step (lower drop-off) |
| Primary success metric | Step completion rate (currently 35%, the inverse of 65% drop-off) |
| Baseline rate | 35% completion (65% drop-off); coordinator data, driver baseline pending |
| Guardrail metric | Route Optimizer usage |
| Guardrail boundary | Must not fall below 71% overall |
| Second guardrail | Median time to complete Log Compliance Checks; must not rise above the 14.6 min control median |
| Minimum Detectable Effect | +10 pp in completion rate (35% → 45%); a smaller lift is "iterate" |
| Sample size per arm | 373 (two-proportion test, 65% → 55% drop-off, equivalent to 35% → 45% completion; two-sided, α = 0.05, 80% power) |
| Traffic split | 50/50 |
| Test duration | 30 days, matching the repo's go/no-go window |
| Significance threshold | α = 0.05 (two-sided), 80% power (conventional defaults; to confirm) |

### Control vs. Variant

- **Control (A):** The current Log Compliance Checks step, including the three-screen "Mark Delivered" flow. Drivers reach it from the route, and progress is lost if the app crashes (per the M4 PRD).
- **Variant (B):** One-Click Compliance Checklist v1 (B1a): checks pre-filled from route data, one tap to confirm each check, autosave on each tap, and a flag action that opens the existing exception path.
- **Held constant (isolation check):**
  - Route Optimizer, with no changes to the module
  - The rest of the funnel outside the compliance step
  - The app release, the same build for both arms
  - QW1 (the compliance shortcut from the route card), held out of both arms for the full test
  - App version, recommendation engine, notifications, and onboarding: **to confirm before launch**, since the repo doesn't document them

### Hypothesis

> Based on driver interviews about the three-screen "Mark Delivered" flow and crashes, and on coordinator data showing the compliance step takes 14.6 minutes with 65% drop-off, I believe that pre-filling compliance checks from route data with one-tap confirmation will result in more delivery drivers completing the Log Compliance Checks step, as measured by a 10 percentage-point increase in completion rate (35% to 45%) within 30 days. I will protect Route Optimizer usage (71% baseline) and median time to complete the step (14.6 min), and make a go/no-go decision after 30 days.

### Shipping criteria

> We will **ship** if completion rate in B is at least 10 pp above A, significant at α = 0.05 (two-sided, 80% power), Route Optimizer usage stays at or above 71%, and median time to complete in B is no higher than the 14.6 min control median after 30 days.
> We will **iterate** if completion rate in B is significantly higher than A but by less than 10 pp, or if the direction is positive but not significant. If completion rate is significantly higher but median time rises above 14.6 min, we will iterate, not ship.
> We will **kill** if completion rate in B is no higher than A, or if Route Optimizer usage falls below 71%.
> The read date is fixed at the end of day 30, and no results are reviewed before then.

### Open items before launch

1. **Driver baseline.** The 14.6 min and 65% figures are coordinator data. Pull the driver baseline for completion rate and time to complete in week one. If drivers show no meaningful gap at this step, the driver hypothesis is not supported and the decision rule pivots to coordinators.
2. **Timing.** The PRD has B1a live in all three pilot accounts by end of week 3, with weeks 1–2 for baseline collection. A 30-day window starting at go-live doesn't fit that timeline. Decide the test window before launch.
3. **Route Optimizer tolerance.** "No decline" will trigger on normal noise. Agree on a tolerance before launch.
4. **Isolation items.** Confirm app version, recommendation engine, notifications, and onboarding are identical across both arms.
5. **Autosave.** Autosave is part of B, so any crash-related change is mixed into the completion result. Either note this in the analysis or split autosave into a separate test.

## Findings & decision _(after running it)_

_Not yet run. Fill in after the read date. Do not review results before the read date._

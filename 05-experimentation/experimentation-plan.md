# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

A/B test of a redesigned Log Compliance Checks step for RouteLogic Velocity delivery drivers. The current step takes too long and drivers drop off or work around it (texting the dispatcher, paper manifests). The test checks whether the prototype flow shortens time to complete and reduces drop-off before full development. Source material: [hypothesis and metrics](../03-analytics/hypothesis-and-metrics.md), [problem hook](../01-product-thinking/problem-hook.md), and the Module 4 prototype ([prd-and-prototype](../04-roadmap/prd-and-prototype.md)).

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | I believe that a one-or-two-tap compliance check flow for delivery drivers will result in lower drop-off and faster completion at the Log Compliance Checks step, as measured by a 50% reduction in median time to complete that step within 30 days. We will protect Route Optimizer usage throughout the test. |
| Experiment design (A/B, etc.) | A/B, 50/50 split (proposed). **A (control):** current Log Compliance Checks step. **B (variant):** M4 prototype flow with live-updating entry and a hard gate on checks with no route data. Held constant: Route Optimizer, the rest of the funnel, and the app release, so the step is the only change. |
| Primary metric | Median time to complete Log Compliance Checks. Baseline 14.6 min (coordinator data). Target: −50%. Secondary: drop-off at the step, baseline 65%. |
| Guardrail metric | Route Optimizer usage. Baseline 71% overall (drivers 72%, coordinators 85%). Boundary: must not decline from baseline. |
| Second guardrail | Compliance step completion rate. Must not fall below 35% (the inverse of the 65% drop-off). |
| Decision rule (ship / kill / pivot) | **Ship** if median time to complete improves by ≥ 50% at the 30-day read and Route Optimizer usage holds at ≥ 71%. **Iterate** if direction is positive but lift is below the MDE. **Kill** if the primary metric shows no improvement or moves negatively. **Pivot** to coordinator focus if the first-week driver baseline shows no meaningful gap at this step. |

## A/B brief

### Parameters

| Parameter | Decision |
|---|---|
| Feature under test | Redesigned Log Compliance Checks step in the driver app (M4 prototype) |
| Persona | Delivery drivers |
| Expected outcome | Faster compliance logging and lower drop-off at that step |
| Primary success metric | Median time to complete Log Compliance Checks |
| Baseline rate | 14.6 min to complete; 65% drop-off at the step (coordinator data; driver baseline pending) |
| Guardrail metric | Route Optimizer usage |
| Guardrail boundary | No decline from 71% overall |
| Second guardrail | Compliance step completion rate, not below 35% |
| Minimum Detectable Effect | 50% reduction in median time to complete |
| Sample size per arm | **TBD.** Needs driver-level standard deviation of time to complete and the number of drivers reaching the step per day |
| Traffic split | 50/50 (proposed) |
| Test duration | 30 days; read date fixed at end of day 30 |
| Significance threshold | α = 0.05, 80% power (conventional defaults; to confirm) |

### Control vs. Variant

- **Control (A):** current Log Compliance Checks step.
- **Variant (B):** M4 prototype flow (one-or-two-tap entry, live-updating Confirm, hard gate on checks with no route data).
- **Held constant (isolation check):** Route Optimizer, the rest of the funnel, and the app release.

### Hypothesis

> I believe that a one-or-two-tap compliance check flow for delivery drivers will result in lower drop-off and faster completion at the Log Compliance Checks step, as measured by a 50% reduction in median time to complete that step within 30 days. We will protect Route Optimizer usage throughout the test.

### Shipping criteria

> We will **ship** if median time to complete improves by ≥ 50% at the 30-day read, and Route Optimizer usage does not fall below 71% after 30 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of day 30. No results reviewed before this date.

### Open items before launch

1. **Driver baseline.** The 14.6 min and 65% figures are coordinator data. Pull the driver baseline for time to complete and step drop-off in week one. If drivers show no meaningful gap, the driver hypothesis is not supported and the decision rule pivots to coordinators.
2. **Sample size.** Compute once driver variance and daily volume are known.
3. **Significance and split.** α, power, and the 50/50 split are defaults, not yet agreed.

## Findings & decision _(after running it)_

_Not yet run. Fill in after the 30-day read. Do not review results before the read date._

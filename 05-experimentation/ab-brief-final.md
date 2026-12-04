# A/B Experiment Brief, RouteLogic (B2B)

Copy each section into the matching field of the brief tool.

## Parameters

| Parameter | Decision |
|---|---|
| Feature under test | One-Click Compliance Checklist (B1a) |
| Persona | Delivery drivers |
| Expected outcome | Higher completion at the Log Compliance Checks step (lower drop-off) |
| Primary success metric | Step completion rate (currently 35%, the inverse of 65% drop-off) |
| Baseline rate | 35% completion (65% drop-off); coordinator data, driver baseline pending |
| Guardrail metric | Route Optimizer usage |
| Guardrail boundary | Must not fall below 71% overall |
| Second guardrail | Median time to complete Log Compliance Checks; must not rise above the 14.6 min control median |
| Minimum Detectable Effect | +10 pp in completion rate (35% → 45%); a smaller lift is "iterate" |
| Sample size per arm | 373 (two-proportion test, two-sided, α = 0.05, 80% power) |
| Traffic split | 50/50 |
| Test duration | 30 days, matching the repo's go/no-go window |
| Significance threshold | α = 0.05 (two-sided), 80% power (conventional defaults; confirm) |

## Control vs. Variant

- **Control (A):** The current Log Compliance Checks step, including the three-screen "Mark Delivered" flow. Progress is lost if the app crashes.
- **Variant (B):** One-Click Compliance Checklist v1 (B1a): checks pre-filled from route data, one tap to confirm each check, autosave on each tap, and a flag action that opens the existing exception path.
- **Held constant (isolation check):**
  - Route Optimizer, with no changes to the module
  - The rest of the funnel outside the compliance step
  - The app release, the same build for both arms
  - QW1 (the compliance shortcut from the route card), held out of both arms for the full test
  - App version, recommendation engine, notifications, and onboarding: to confirm before launch

## Hypothesis

> I believe that the One-Click Compliance Checklist (B1a) for delivery drivers will result in higher completion of the Log Compliance Checks step (from 35% to 45%), as measured by a +10 percentage-point change in step completion rate within 30 days. We will protect Route Optimizer usage throughout the test.

## Shipping criteria

> We will **ship** if completion rate in B is at least 10 pp above A, significant at α = 0.05 (two-sided, 80% power), Route Optimizer usage stays at or above 71%, and median time to complete in B is no higher than the 14.6 min control median after 30 days.
>
> We will **iterate** if completion rate in B is significantly higher than A but by less than 10 pp, or if the direction is positive but not significant. If completion rate is significantly higher but median time rises above 14.6 min, we will iterate, not ship.
>
> We will **kill** if completion rate in B is no higher than A, or if Route Optimizer usage falls below 71%.
>
> The read date is fixed at the end of day 30, and no results are reviewed before then.

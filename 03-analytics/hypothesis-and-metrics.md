# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on drivers' and coordinators' feedback about in-app friction — critical actions such as marking a delivery complete are buried behind too many taps and screens, and the app crashes mid-route and loses data, which drivers work around by texting the dispatcher, keeping paper manifests, and calling the office — and on coordinator data for the Compliance Checks step (14.6 min vs. a 3-min benchmark, the primary driver of the ~31 min/day of wasted time in the NPS data), I believe that improving the compliance and reporting experience for delivery drivers will result in lower drop-off at the Log Compliance Checks step and greater in-product feature use across the funnel, as measured by a 50% reduction in time to complete the compliance step. I will protect Route Optimizer usage and make a go/no-go decision after 30 days.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Drop-off at Log Compliance Checks, and time to complete that step | Leading indicator (primary) | Time to complete: −50% from 14.6 min baseline. Drop-off: 65% at the Log Compliance Checks step | Shows whether the friction point is closing before reporting, where drivers currently drop off |
| File Daily Report usage | North-star | 18% → 35% | Measures whether drivers switch from workarounds to in-product reporting, which is the behaviour change the hypothesis predicts |
| Route Optimizer usage | Guardrail | No decline from baseline: 71% overall (drivers 72%, coordinators 85%) | Protects the existing base; a drop would mean customers are leaving before the friction point |

**Decision window:** 30 days — go / no-go decision at the end of the window.

## Evidence caveat and decision rule

- The time-to-complete (14.6 min) and funnel (71% → 48%) figures are coordinator data. Driver-specific data is not yet available.
- Assumption: drivers face the same friction at the Log Compliance Checks step as coordinators.
- Decision rule: in the first week, pull the driver baseline for time-to-complete and step drop-off. If drivers show no meaningful gap at this step, the driver hypothesis is not supported and we pivot to a coordinator focus.

# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> I believe that the One-Click Compliance Checklist (B1a) for delivery drivers will result in higher completion of the Log Compliance Checks step, as measured by a +10 percentage-point change (35% to 45%) in step completion rate within 30 days. We will protect Route Optimizer usage throughout the test.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Step completion rate at Log Compliance Checks (inverse of 65% drop-off) | Leading indicator (primary) | +10 pp: 35% → 45% | Shows whether more drivers finish the step instead of abandoning it for texts or paper |
| Median time to complete Log Compliance Checks | Guardrail | Must not rise above 14.6 min (coordinator baseline) | Confirms the faster flow does not slow down drivers who finish |
| File Daily Report usage | North-star | 18% → 35% | Measures whether drivers switch from workarounds to in-product reporting, which is the behaviour change the hypothesis predicts |
| Route Optimizer usage | Guardrail | No decline from baseline: 71% overall (drivers 72%, coordinators 85%) | Protects the existing base; a drop would mean customers are leaving before the friction point |

**Decision window:** 30 days — go / no-go decision at the end of the window.

## Evidence caveat and decision rule

- The time-to-complete (14.6 min) and funnel (71% → 48%) figures are coordinator data. Driver-specific data is not yet available.
- Assumption: drivers face the same friction at the Log Compliance Checks step as coordinators.
- Decision rule: in the first week, pull the driver baseline for time-to-complete and step drop-off. If drivers show no meaningful gap at this step, the driver hypothesis is not supported and we pivot to a coordinator focus.

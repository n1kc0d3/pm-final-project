# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Feature:** One-Click Compliance Checklist (B1a)
**Goal:** Engagement
**Launch tier:** M, Targeted

### Goal & audience

**Goal:** Engagement is the goal because today only 35% of drivers complete the Log Compliance Checks step in the app. The rest drop off and resort to manual workarounds such as texting the dispatcher, using paper, or calling the office. We want drivers to finish the step in the product, which is the behaviour that replaces those workarounds and that we can measure as completion rate.

**Target audience:** Delivery drivers are the target audience, with coordinators as the secondary audience.

### Launch tier

**M, Targeted.** Drivers can't use a flow they don't know exists, and this test depends on them finding it, so discoverability should not be left to chance. Medium means a targeted in-product message to drivers in the B arm, explaining that the compliance step is now one step, plus a CS briefing for coordinators at the 3 pilot accounts. It doesn't include paid or broad outreach, which would reach people outside the test.

**Reach:** the 3 pilot accounts, with [driver count] drivers in total. **Revenue impact:** not measured by this test; the business case is retention, which the test can only indicate. If drivers don't find the one-step flow, adoption stays low and the workarounds continue, and a flat result would tell us about discoverability, not the design. The repo has a precedent: B7 (AI ETA display) reached 11% adoption, and we inferred a discoverability gap, though we haven't tested that.

### Channels

1. **Owned: In-app message at the compliance step** (driver, B arm)
2. **Owned: In-app "What's new" notice on the driver's first app open after go-live** (driver, B arm, once per driver)
3. **Owned: Release note or banner on the Coordinator Console** (coordinators, 3 pilot accounts)

The route-card entry point is removed from the plan, because QW1 is held out of both arms for the full test.

### Enablement & assets

**What CS needs to know and say**
- The compliance step is now one screen, with checks pre-filled from route data and one tap to confirm each.
- The step saves on every tap, so a crash no longer loses it.
- Flagged checks go through the existing exception path.
- Route Optimizer is unchanged.

**Assets to build**

| Asset | Channel | What it contains | Owner | Status |
|---|---|---|---|---|
| In-app message at the compliance step | 1 (driver, B arm) | One or two sentences: the step is now one screen, with a "Got it" dismiss. Shows on the first visit to the step, then not again. | Designer (copy); engineer (trigger and impression logging) | Copy not written |
| "What's new" notice | 2 (driver, B arm) | One or two sentences: the compliance step is now one screen, with a "Got it" dismiss. Shows once per driver on the first app open after go-live. | Designer (copy); engineer (trigger and impression logging) | Copy not written |
| Coordinator banner or release note | 3 (coordinators, 3 pilot accounts) | What changed, what to tell drivers who ask, and where flagged checks go. | CS lead (copy); engineer (placement, after confirming the mechanism exists) | Mechanism unconfirmed |
| Coordinator one-pager and FAQ | 3 (coordinators, 3 pilot accounts) | One page covering the change and the questions dispatchers are likely to get. | CS lead | Not written |
| Support macro for crash and flagged-check issues | Shared (support) | A consistent reply for every crash or flagged-check report from the B arm. | CS lead | Not written |
| Exposure dashboard | Shared (analytics) | Impressions, dismissals, and completion by arm, so the team can see reach during the test. | Engineer | Build time |

**Before go-live**
- Brief the CS team and the 3 pilot account coordinators on the change, the FAQ, and the macro.
- Confirm the coordinator banner mechanism exists. If it doesn't, the briefing and one-pager cover coordinators alone.

### Ownership, budget & timeline

| Activity | Owner | Extra cost or asset gap |
|---|---|---|
| Driver baseline pull and test-window decision | PM | None |
| Confirm isolation items | Engineering lead | None, if identical builds are confirmed |
| In-app message and "What's new" copy | Designer | Copy not yet written |
| In-app message and "What's new" build, trigger, exposure logging | Engineer | Build time; must fit the week-3 go-live |
| Coordinator banner or release note | CS lead; engineer (placement) | Confirm the mechanism exists; if not, rely on the briefing |
| Coordinator one-pager and FAQ | CS lead | Not written yet |
| Support macro for crash and flagged-check issues | CS lead | Not written yet |
| Exposure dashboard | Engineer | Build time |
| QW1 hold-out in analytics | Engineer | Confirm QW1 is excluded from both arms |
| Weekly safety check | PM | None |
| Day-30 read and go/no-go decision | PM | None |

**Budget:** No budget is recorded in the repo. All work uses the existing team (2 engineers, 1 designer, 1 CS lead) within the 4-week pilot. Paid spend is zero. If the banner, dashboard, or exposure logging exceeds pilot capacity, escalate that first.

| Phase | Weeks | Activities | Owners |
|---|---|---|---|
| **1. Beta** | 1–2 | Pull driver baseline. Confirm isolation items and test window. Write copy for the in-app message, "What's new" notice, and coordinator one-pager; copy done by end of week 1. Build and internally test the in-app message, "What's new" notice, and exposure logging. Confirm QW1 is held out. Brief the CS team and the 3 pilot account coordinators before go-live. | PM, designer, engineers, CS lead |
| **2. Launch** | 3 | B1a goes live in the 3 pilot accounts. In-app message shows on first visit to the compliance step (B arm). "What's new" notice shows on first app open after go-live (B arm). Support macro is live. | Engineers (release), CS lead (support), PM (go-live check) |
| **3. Post-launch** | 3 to read date | Weekly safety check (crashes, lost checks, Route Optimizer usage). Check exposure. Day-30 read and go/no-go decision. | PM (decision), CS lead (coordinator feedback), engineers (fixes) |

**Dependency:** A 30-day read from week 3 runs past the 4-week pilot. Either extend the pilot to about 5 weeks, or accept a shorter read with lower power. Decide this in Phase 1, before go-live.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Step completion rate (primary) | 35% (65% drop-off; coordinator data, driver baseline pending) | 45% (+10 pp), significant at α = 0.05 | 30 days from B1a go-live |
| Median time to complete the step (guardrail) | 14.6 min | No higher than 14.6 min | Same |
| Route Optimizer usage (guardrail) | 71% overall (drivers 72%) | At or above 71% | Same |
| Exposure rate (diagnostic) | Not applicable | Tracked, no target | Same |
| File Daily Report usage (north star, reported not decided) | 18% | 35% | Same |

**Metric notes**
- **Step completion rate** is the behaviour the goal names. If it doesn't move, the feature hasn't achieved the engagement goal.
- **Median time to complete** confirms the faster flow doesn't slow the drivers who do finish.
- **Exposure rate** (B drivers who saw the in-app message and reached the step) tells you whether drivers found the flow. Without it, a flat result can't be interpreted.

**Bad signal (read at day 30, not earlier):** High exposure with flat completion. If most B drivers have seen the in-app message and reached the step, but completion is no better than control, the flow isn't what's stopping them. That is a design or message-market mismatch. Completion is read at day 30 only, because earlier checks would break the no-peeking rule.

**Safety signals (act on any week):**
- Any confirmed lost-check or crash report in the B arm: pause the rollout and investigate.
- Route Optimizer usage in the pilot accounts below 71% for two consecutive weeks: pause and investigate.

**Likely post-launch decision: Iterate.** A +10 pp lift is ambitious for a 3-account pilot, and reaching 373 per arm with three accounts is hard, so an inconclusive result is a realistic outcome. The workarounds also have more than one cause: crashes on routes over about 40 stops (the FX1 item) and the offline cache can push drivers off the step regardless of the checklist. A partial lift is more likely than a clean win.

**Decision rules at day 30**
- **Ship:** completion rate in B is at least 10 pp above A, significant at α = 0.05, and both guardrails hold (Route Optimizer usage at or above 71%, median time at or below 14.6 min).
- **Iterate:** completion is significantly higher but by less than 10 pp, or the primary improves but median time exceeds 14.6 min. An inconclusive result also counts as iterate.
- **Pivot:** exposure is high but completion is flat, or lost-check and crash reports dominate the feedback. If crashes dominate, the likely direction is FX1 (the crash and offline fix).

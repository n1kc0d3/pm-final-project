# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

Scoring basis: **Value** (1–5) against the Drivers anchor and the Log Compliance Checks metric (M3). **Effort** (1–5) against 2 engineers, 1 designer, 1 CS lead over a 4-week pilot on 3 accounts. B1 is split into B1a (v1, Now) and B1 (full rollout, Next). Source of truth for the metric: [hypothesis-and-metrics.md](../03-analytics/hypothesis-and-metrics.md).

### Scoring

| ID | Feature | Value (1 to 5) | Effort (1 to 5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist, v1 (split from B1) | 5 | 3 | Major Project | 70 Core | Now | Attacks the 14.6-min Log Compliance Checks step directly; v1 is one screen with pre-filled items and autosave. |
| B1 | One-Click Compliance Checklist, full rollout | 5 | 4 | Major Project | 70 Core | Next | Same outcome as B1a, extended to all accounts once the pilot shows the time saving. |
| QW1 | Compliance step shortcut from the in-progress route card (new item, not in backlog) | 4 | 2 | Quick Win | 70 Core | Now | Cuts the taps needed to reach the compliance step, the "buried behind too many taps" moment of misery. Effort is an estimate, not yet confirmed by engineering. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 70 Core | Next | Lifts File Daily Report usage (north star 18% → 35%) by drafting from checklist data, so it depends on B1. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Saves ~6.8 min/day, about a fifth of the ~31 min/day of wasted time; scope depends on confirming how drivers run handoffs today. |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | 70 Core | Cut | Coordinators are the guardrail persona here, not the target; effort 5 does not fit a 4-week pilot. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Shows progress but removes no taps, and nothing in the repo shows it moves drop-off. |
| B6 | Driver Alert Notifications | 3 | 2 | Fill-In | 20 Adjacent | Later | Could replace the texts drivers send the dispatcher about route changes. Effort 2 assumes existing push infrastructure, which is unverified. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | 70 Core | Later | Little link to the anchors; 11% adoption points to a discoverability gap, not a missing feature. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Exec persona sits outside the Drivers anchor. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Useful for regulators, not for drivers at this step. |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 70 Core | Later | Coordinator onboarding; no effect on driver drop-off. |
| FX1 | Fix offline stop-list cache and crashes on routes over ~40 stops (new item, from research) | 4 | 3 | Major Project | 70 Core | Next | Offline mode fails to cache the stop list and Android 12/13 crashes past ~40 stops lose the remaining route; this drives the paper and screenshot workarounds. Effect on the compliance metric is indirect. Effort is an estimate, not yet sized by engineering. |
| EX1 | Offline-first route capture with sync and conflict handling (new item, from research) | 4 | 5 | Major Project | 10 Explore | Later | Drivers complete deliveries and checks without connectivity and sync later. Unproven: the research does not show whether a repaired cache is enough or whether full offline-first is needed. |

### Now

Capacity this cycle: 2 engineers, 1 designer, 1 CS lead, 4 weeks, 3 pilot accounts. One major project (first shippable version) plus one quick win.

- **B1a, One-Click Compliance Checklist v1 (Major Project).** Ships: one screen that pre-fills the compliance checks from the driver's route data, one tap per confirmed item, and autosave on every check so a crash does not lose the step. Scoped to Log Compliance Checks only. Done when: live in all 3 pilot accounts by end of week 3, with time-to-complete and step drop-off instrumented. Week 1 starts by pulling the driver baseline, as the decision rule in the metrics doc requires.
  - Autosave is added to scope because the moment of misery includes lost data; the backlog has no stability item of its own.
- **QW1, Compliance step shortcut (Quick Win, new item).** Ships: from the in-progress route card, a direct "Log compliance checks" action, so a driver reaches the step in one tap instead of navigating the route screens. Entry point only; checklist content is unchanged. Done when: live in all 3 pilot accounts by end of week 2, tagged separately in analytics so its effect can be told apart from B1a. Assumption: the current tap count to reach the step has not been measured; confirm it in week 1 before building.
- **Guardrail:** neither item changes Route Optimizer. Check its usage weekly against the 71% baseline; any drop goes to review before the go / no-go call.

### Next

- **B1, One-Click Compliance Checklist full rollout (Major Project).** Scope: extend the B1a checklist to all accounts once the pilot clears the time-to-complete target.
- **B2, Smart Daily Report Auto-Fill (Major Project).** Scope: AI drafts the daily report from checklist data; the driver reviews and submits in one tap. Starts only after B1a data shows drivers trust the pre-filled values.
- **B3, Shift Handoff Wizard (Major Project).** Scope: a guided handoff flow that replaces the texts and calls drivers use today. Confirm with drivers how handoffs run before scoping.
- **FX1, Offline cache and large-route crash fix (Major Project).** Scope: make the offline mode cache the full stop list, and reload remaining stops from cache after a crash on routes over ~40 stops. Starts with an engineering sizing, since the current Effort 3 is an estimate. Request source: [ai-synthesis.md](../02-discovery/ai-synthesis.md) (driver research, critical and high findings).

### Later

- **EX1, Offline-first route capture (explore bet).** Outcome: drivers complete deliveries and compliance checks without connectivity, with changes syncing later. Request source: offline and crash findings in [ai-synthesis.md](../02-discovery/ai-synthesis.md) and [competitive-and-journey.md](../02-discovery/competitive-and-journey.md) (driver research). Explore bet because the research does not show whether fixing the cache (FX1) is enough.
- **B5, Step Progress Indicator.** Outcome: drivers see how far through a multi-step flow they are. Request source: backlog only; no request on file.
- **B6, Driver Alert Notifications.** Outcome: drivers stop texting the dispatcher about route changes. Request source: the workaround finding in the [metrics doc](../03-analytics/hypothesis-and-metrics.md) (driver and coordinator feedback); the repo does not date or cite that feedback.
- **B7, Contextual AI ETA Display.** Outcome: ETA shows where drivers already look, lifting the current 11% adoption. Request source: backlog adoption figure only; no user request on file.
- **B9, Compliance Audit Trail Export.** Outcome: compliance officers pull records as PDF in one click. Request source: backlog only; no customer request on file.
- **B10, In-App Coordinator Training.** Outcome: new coordinators dispatch without support calls. Request source: backlog only; no customer request on file.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B4 | Mobile-First Coordinator Dashboard | Coordinators are the guardrail, not the target persona; effort 5 does not fit a 4-week pilot. |
| B8 | Fleet Analytics Manager View | Exec persona is outside the Drivers anchor; effort 4 is not justified by the anchors. |

### Now lane mix (70 / 20 / 10)

**Actual: 100 / 0 / 0.** Both Now items (B1a, QW1) are Core. The 20% Adjacent and 10% Explore slots are empty because nothing qualifies for Now: the only Value 4–5 items with an effort that fits are Core, and the one explore bet (EX1, Value 4) has Effort 5, so it cannot take the second slot. Filling those slots would mean taking a low-value item (Value 2–3) into the pilot, which the team is not doing.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_

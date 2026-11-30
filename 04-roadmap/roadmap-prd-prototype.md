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

**Title:** One-Click Compliance Checklist, v1 (B1a) · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The big picture

**Vision:** Drivers finish the Log Compliance Checks step in one screen, with the checks pre-filled from their route, and nothing is lost if the app crashes.

**Press release.** Drivers have been completing compliance checks through a flow that takes 14.6 minutes on average (coordinator data; the driver baseline is being measured in pilot weeks 1–2) and is buried behind too many taps and screens. When the app crashes mid-route, drivers lose the step and fall back to texting the dispatcher, keeping paper manifests, and calling the office. Starting with three pilot accounts, the Log Compliance Checks step opens with every check pre-filled from the driver's route data. Drivers confirm each check with one tap and complete the step with one more. Each confirmed check is saved on the device as it's tapped, so a crash does not erase the step.

We are measuring success by whether drivers finish the step in-product rather than dropping out of it. The step should take half the current time, and drop-off at this step should fall to the 65% target. Route Optimizer must not lose usage in the process: it sits at 71% overall (drivers 72%, coordinators 85%) and must not decline.

**Success metrics**
- **Primary:** time to complete Log Compliance Checks down 50% from the 14.6-min baseline (about 7.3 min), and drop-off at the step down to 65%. Driver baseline replaces the coordinator figure after pilot weeks 1–2.
- **Guardrail:** Route Optimizer usage stays at or above 71% overall, with no decline for drivers (72%).

### 2. The details

**User stories**

1. **As a** driver, **I want** the compliance checks already filled in from my route, **so that** I confirm them in taps instead of re-entering them.
   - Acceptance: on entering the step, every check that has route data is shown pre-filled, with no extra navigation.
   - Acceptance: a clean step (no exceptions) takes one tap per check plus one tap to complete.
2. **As a** driver, **I want** each check saved as I confirm it, **so that** a crash mid-route doesn't cost me the step.
   - Acceptance: a force-quit at any point keeps every check confirmed before it.
   - Acceptance: on reopen, the step resumes with confirmed checks still marked.
3. **As a** driver, **I want** to flag a check that's wrong and keep going, **so that** an exception doesn't block the step. *(Should have. Uses the existing exception flow; no new UI.)*
   - Acceptance: flagging a check opens the existing exception path in one tap.
   - Acceptance: the step completes once every check is confirmed or flagged.

**Screens to build (exactly three)**

1. **Entry point (Log Compliance Checks, from the route).** Step header with the route and stop count; a list of checks with pre-filled values and a source label ("from route data"); a visible "Confirm" tap target on each check; a "Flag" action on each check.
2. **Feature core (checklist).** Each check as a row with its value, a confirm toggle, and a flag control; a running "X of Y confirmed" count; a "Complete step" button, enabled when every check is confirmed or flagged; a save indicator showing each check is saved.
3. **Success / confirmation.** "Compliance complete" state with the completed time and stop count; a "Back to route" button; a notice if any check was flagged, pointing to the existing exception path.

**Functional requirements (measurable)**
1. Pre-fill: 100% of checks with a value in the route record appear pre-filled on first render of the step.
2. Taps: a clean step takes at most (number of checks) + 1 taps.
3. Autosave: each confirm is written to device storage before the next render. No server call is needed to save.
4. Crash resilience: in forced-kill tests at each step point, 100% of confirmed checks survive on reopen.
5. *(Should have.)* Exception path: a flagged check opens the existing exception flow in one tap, and the step can complete with flags present. Pilot prerequisite: the existing exception flow is verified end to end on the new screen before the pilot starts. No new exception UI is built.
6. Instrumentation: start, each confirm, flag, completion, and abandon events fire for 100% of sessions from week 1 of the pilot.
7. Guardrail: zero changes to the Route Optimizer module in this release (checked in code review).
8. *(Should have.)* Completed-step sync: when the step completes, its results reach the server through the existing completion path. Partial checks stay on the device until then. Pilot prerequisite: engineering confirms the existing completion path syncs before the pilot starts; if it doesn't, this becomes its own scoped build.

**Smart behaviours (If / Then)**

| Situation | Outcome |
|---|---|
| Check has a value in route data | Shown pre-filled, labelled "from route data", unconfirmed until tapped |
| Check has no value in route data | Shown blank with a required entry; never guessed or inferred |
| Driver confirms a check | Saved to device immediately; count updates |
| App is force-quit mid-step | On reopen, confirmed checks remain confirmed; unconfirmed checks stay unconfirmed |
| Driver flags a check | Existing exception path opens in one tap; the check counts toward completion |
| All checks confirmed or flagged | "Complete step" enables; one tap completes it |
| Route data is missing for the whole step | Step opens with every check blank. No error loop; the driver enters values manually |

**Technical constraints (what not to build)**
- No external APIs. Pre-fill uses only data already in the route record.
- No login or authentication changes.
- Prototype state uses `useState` only. No persistence library, no backend.
- No changes to Route Optimizer. Partial, autosaved checks are not synced to the server; completed steps sync through the existing completion path (FR 8, Should have).

### 3. The logistics

**Features out (from Won't Have)**
- AI prefill beyond route data (B2 territory)
- Daily report auto-fill (B2)
- Shift handoff changes (B3)
- Offline capture and cache fixes (FX1, EX1)
- Crash fixes outside the compliance step (FX1)
- Step entry shortcut from the route card (QW1, a separate item)
- A new failed-check note UI
- Coordinator-side views and PDF audit export (B9 and coordinator items)

**Edge cases**
- **Missing route data for a check:** the check shows blank and requires manual entry. Never filled with a default or guessed value.
- **Crash mid-confirm:** a check is saved only after the tap completes; a partial write must not mark it confirmed.
- **Route data missing for the whole step:** the step opens blank; the flow must still complete.
- **Flagged check:** the step can complete with flags, which route through the existing exception path (Should have; the path itself is unchanged), so no compliance data is silently dropped. If the existing path fails end to end on the new screen, the pilot waits for a fix; the path is not rebuilt.
- **Safety / hallucination guard:** a pre-filled value is never shown as confirmed until the driver taps it. The app never infers a value that isn't in the route record.

**Decision log**
1. **Local-only autosave for partial checks; completed steps sync through the existing path.** Keeps the build within the four-week window and the two-engineer team. Syncing partial progress touches the offline and crash work (FX1, EX1), which is out of this release.
2. **Pre-fill only from route data, no inference.** Prevents a hallucinated compliance value reaching a driver's record and keeps B1a separate from B2's AI scope.

**Evals (targets)**
1. **Pre-fill accuracy:** at least 95% of pre-filled values, once confirmed, match the route-record value without edit. (Proposed target; to validate in the pilot.)
2. **Time on task:** clean-step time at or below 7.3 min, half the 14.6-min coordinator baseline; replace with the driver baseline from pilot weeks 1–2 when available.
3. **Safety:** 0 lost confirmed checks across forced-kill tests at every step point (100% of runs).

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: [04-roadmap/prototype.html](prototype.html). It runs the core B1a flow: entry with pre-filled checks, confirm and flag per check, complete the step, and a simulated crash that keeps confirmed checks. Light and dark themes are included.

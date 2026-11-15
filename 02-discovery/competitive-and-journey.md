# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** Delivery drivers — the frontline, majority user group of the product.
- **Goal, what is this user ultimately trying to achieve?:** Complete their assigned deliveries correctly and quickly, with minimal friction between arriving at a stop and moving to the next one.
- **Friction, the main barrier (moment of misery) stopping them:** Critical functionality (marking a delivery complete, recovering an in-progress route) is buried behind too many taps and screens, and the app is unstable — crashing mid-route and losing data — making the core workflow both slow and unreliable.
- **External tools the user is forced to use:** Texting the dispatcher directly on a personal phone instead of using the in-app "Mark Delivered" flow; taking a screenshot of the day's route each morning as an offline backup; keeping a physical paper manifest as a fallback "in case the app dies"; calling the dispatch office to have a staff member manually read back the remaining stop list after a crash.
- **The process, the 3–5 manual steps they take:**
  1. At shift start, the driver screenshots the digital route — a manual step that exists purely to hedge against a known crash risk, duplicating data the app should already persist reliably.
  2. The driver also carries a paper manifest as a second backup — redundant effort layered on top of the screenshot, consuming prep time before the shift even starts.
  3. At each stop, rather than completing the 3-tap/3-screen "Mark Delivered" flow one-handed at a doorstep in the rain, the driver texts the dispatcher the delivery status directly — faster for the driver, but it removes the event from the system of record entirely.
  4. When the app crashes mid-route (common past ~40 stops), the driver must stop and phone the office so staff can read the remaining stops back manually — a multi-minute interruption with no in-app recovery path.
  5. When route optimization routes them to a closed road or misses a loading dock, the driver manually re-navigates from memory, overriding the tool rather than correcting it.
- **Core frustration, where the process feels most "broken":** The driver is forced to choose between a delivery-confirmation flow that's too slow to use safely in the field, and a crash that can erase an entire remaining route with no recovery. Both failure modes point to the same root cause: the app wasn't built around the single action drivers repeat dozens of times a day.
- **The evidence, a quote or behavior from the research:** _"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."_ — UXR-01, Diego, delivery driver.
- **Why this "hack" feeds the business crisis:** Every time a driver texts a dispatcher instead of tapping "Mark Delivered," that status update never reaches the system — compounding the dispatcher-side lag already measured at 20–60 minutes (BUG-2072) and reinforcing the "I can't trust the board" problem (UXR-09). This is precisely the tension named in the Problem Hook: the product's core functionality must become more intuitive and reliable "or else we'll continue to lose most of our customers." The enterprise account already evaluating a leaner competitor (UXR-04) and the regional manager naming renewal risk (UXR-10) show this isn't hypothetical — the driver-level workaround is actively undermining the admin-reporting value the company sells on.
- **Journey map, a shareable link or the map file you committed:** `02-discovery/journey-map-driver.html` — 4-stage Future State journey (Shift Start → En Route → At Stop → Mid-Route Recovery) with Action → Benefit framing and 3 competitive advantages over the manual workaround.

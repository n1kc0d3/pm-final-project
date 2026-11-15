# Persona & Future-State Journey, Module 2

> Module 2 — Persona & Journey Builder (Product School interactive builder). Companion to `competitive-and-journey.md` and `journey-map-driver.html`.

- **Scenario:** RouteLogic Velocity (B2B)

## Persona
- **Role:** Delivery drivers — the frontline, majority user group of the product.
- **Goal:** Complete their assigned deliveries correctly and quickly, with minimal friction between stops.
- **Friction:** Critical functionality (marking a delivery complete, recovering an in-progress route) is buried behind too many taps and screens, and the app is unstable — crashing mid-route and losing data.

## Current workaround (the status quo to beat)
- **External tools:** Texting the dispatcher directly instead of using "Mark Delivered," screenshotting the route each morning, keeping a paper manifest, and calling the office to recover a lost stop list after a crash.
- **The process:** Screenshot route at shift start as a crash hedge. (2) Carry a paper manifest as a second backup. (3) Text the dispatcher delivery status instead of tapping through the 3-screen "Mark Delivered" flow. (4) Call the office to recover stops after a mid-route crash. (5) Manually override route guidance around closures and loading docks.
- **Core frustration:** Forced to choose between a delivery-confirmation flow too slow to use safely in the field, and a crash that can erase an entire remaining route with no recovery.
- **The evidence:** "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." — UXR-01, Diego, delivery driver.

## Future-state journey map
1. Start of Shift — Route loads instantly from cache → no morning screenshot or paper backup needed.
2. En Route — Follow route built on real-world constraints → no manual override needed.
3. At the Stop — Confirm delivery with a single tap → status reaches dispatch instantly, no texting.
4. Mid-Route Recovery — Stops reload automatically from cache → no call to office, no lost time.

## Competitive advantages
1. Every delivery status reaches dispatch in real time, closing the 20–60 minute visibility gap the texting workaround created.
2. Zero data loss on crash or offline, eliminating the need for paper manifests and daily route screenshots.
3. Routing reflects real-world constraints, ending manual overrides and rebuilding driver trust in the tool.

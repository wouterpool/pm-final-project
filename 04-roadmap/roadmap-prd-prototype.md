# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._

**North Star:** Drivers use RouteLogic as their system of record again, completing the **full delivery workflow in-app** (every stop logged, compliance-checked, and synced) without WhatsApp, texts, or paper.
**Primary metric:** End-to-end driver workflow completion in-app, **45% → 70% by Week 8 → >80% by Week 12**.
**Guardrails:** Crash rate <1% · POD / delivery-outcome accuracy >99% · enterprise features 100% available to admins (hidden from drivers, not deleted).

| Horizon | What we ship | Why (moment of misery it removes) | Milestone / gate |
|---|---|---|---|
| **Now** (Weeks 1–4) | **1. Driver Delivery Flow:** one screen per stop, big buttons, **one tap "Delivered"**, auto-advance to the next stop, and a 2-tap "Can't deliver" with a reason.<br>**2. Per-stop compliance buttons:** Scan · Photo · Safe drop as large one-tap chips on the stop card. "Delivered" unlocks when all of them are done.<br>**3. Driver alerts:** push + in-app banner when dispatch adds, removes, or resequences a stop.<br>**4. Driver-only view:** hides Scheduling (1.9/5) and Reporting (1.1/5) from drivers. | 3 taps across 3 screens (45 s per stop) causes drop-off after about 30 stops. Compliance is buried in menus. Reassignments arrive 8–15 min late, so WhatsApp becomes "the real system". | **Week 4 gate:** time per stop <20 s and workflow completion ≥60% in the pilot (A/B in [experimentation-plan.md](../05-experimentation/experimentation-plan.md)) |
| **Next** (Weeks 5–8) | **5. Offline route cache + sync queue:** taps keep working without signal and sync on reconnect (BUG-2050).<br>**6. POD photo retry queue + upload confirmation** (BUG-2061).<br>**7. Real-time status to the dispatch board** in under 30 s (BUG-2072).<br>**8. Coordinator side:** One-Click Compliance pre-fill + Shift Handoff Wizard, so dispatch actually sends reassignments in-app. | Weak signal shows a blank route and leads to paper manifests. Silent upload failures mean photos get retaken 3+ times. A stale board triggers calls to the driver. | **Week 8 gate:** workflow completion ≥70%, crash rate <1%, WhatsApp messages per driver-shift down 50% |
| **Later** (Weeks 9–12+) | Step progress indicator · compliance audit-trail PDF export · in-app onboarding for new drivers and coordinators · GA rollout. **Deferred:** daily report auto-fill (manager persona), mobile coordinator dashboard. **Killed:** AI ETA display (11% adoption), fleet analytics view. | Polish and scale *after* the core loop is proven. Manager-centric items don't move the primary metric. | **Week 12 gate:** workflow completion >80% and the largest account renews (cancels its competitor trial) |

Full interactive roadmap with Value/Effort scoring: [ROADMAP-VELOCITY.html](ROADMAP-VELOCITY.html). Scoring rationale: [FEATURE-PRIORITIZATION-SCORECARD.md](FEATURE-PRIORITIZATION-SCORECARD.md).

## PRD snippets

_The key elements of your simplified PRD._

**Feature:** Velocity Driver Delivery Flow (one-tap delivery + per-stop compliance + route alerts)

**Problem statement:** Drivers drop off the app partway through their route because the per-stop loop is slow (3 screens, ~45 s) and route changes arrive late. Only ~45% of driver workflows are completed in-app; the rest move to WhatsApp, texts, and paper. That breaks the audit trail and puts renewal of our largest account at risk.

**Persona:** Delivery driver, 40+ stops a day, often working one-handed, often on weak signal.

**Success metrics**

| Type | Metric | Baseline → Target |
|---|---|---|
| Primary | Driver workflow completion in-app (share of driver-shifts where every stop is logged in-app, with compliance, and synced) | 45% → 70% (W8) → >80% (W12) |
| Secondary | Median time per stop (arrive → next stop shown) | 45 s → <20 s |
| Secondary | Route-alert acknowledgement time | 8–15 min → <2 min |
| Guardrail | Crash rate · POD/outcome accuracy · per-stop compliance completion | <1% · >99% · ≥ baseline |

**User stories (Must-have)**
1. *As a driver at the doorstep,* I see **one stop card** with address, note, and three big compliance buttons, *so that* I never navigate between screens.
2. *As a driver,* I tap **Scan, Photo, and Safe drop**, then **one "Delivered" button**, and the app **auto-advances** to the next stop, *so that* each stop takes under 20 s.
3. *As a driver who can't deliver,* I tap **"Can't deliver"** and then a reason, *so that* the failed stop is logged in 2 taps without calling dispatch.
4. *As a driver mid-route,* I get a **push alert and in-app banner** within seconds when dispatch changes my route, with the new stop highlighted, *so that* I never drive the wrong way or need WhatsApp.
5. *As a driver on weak signal,* my taps **save locally and sync automatically**, *so that* I can drop the paper manifest. (Offline cache is a Must in the prototype and hardened in "Next".)

**Smart behaviors (if/then)**

| If… | Then… |
|---|---|
| Not all compliance checks are tapped | "Delivered" stays disabled, with the hint "Tap each check, then Delivered" |
| Dispatch inserts a stop | Alert banner + haptic, the new stop gets a NEW badge and is highlighted in "Up next", and acknowledgement time is logged |
| The device is offline | Status shows "Offline · route cached". Completions are queued, then synced with a confirmation toast on reconnect |
| The driver double-taps "Delivered" | Only one completion is recorded (idempotent) |

**Won't have (this release):** in-app chat with dispatch, AI ETAs, manager reporting in the driver view, custom compliance templates per customer, a native app rewrite.

**Decision log**
- *The compliance checks stay as separate taps and are not auto-completed.* The driver has to confirm each check for the audit trail (POD >99% guardrail). We keep the checks fast with one big button each instead of a form.
- *Alerts go to the driver directly.* They do not wait for a coordinator to acknowledge. Our M2 evidence shows the 8–15 min lag is what pushes drivers to WhatsApp.

Deep-dive PRD for the coordinator-side compliance pre-fill: [PRD-COMPLIANCE-CHECKLIST.md](PRD-COMPLIANCE-CHECKLIST.md). Design brief: [LOVABLE-PROMPT-DRIVER-DELIVERY.md](LOVABLE-PROMPT-DRIVER-DELIVERY.md).

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

- **Lovable prototype:** https://lovable.dev/projects/42695643-27b9-44e8-8919-2e41632034db
- **Clickable HTML prototype (in repo):** [DRIVER-VELOCITY-PROTOTYPE.html](DRIVER-VELOCITY-PROTOTYPE.html). Open it in a browser and use the side panel to simulate dispatch alerts and going offline. It also shows live time-per-stop and tap counts.

![Velocity driver prototype: stop card with one-tap compliance checks, Delivered button, and route-update alert](driver-prototype-screenshot.png)

**What the prototype demonstrates:** one screen per stop. Four taps on a single screen (3 checks + Delivered) replace 3 taps across 3 screens plus buried compliance menus. A dispatch alert highlights the new stop instantly. When offline, stops are saved and auto-synced on reconnect. The route-complete screen confirms everything is logged, with no texts and no paper.

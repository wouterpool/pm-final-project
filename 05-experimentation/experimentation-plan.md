# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

We test the **Velocity Driver Delivery Flow** before we commit to a full rollout. The flow combines a single stop screen, big one-tap compliance buttons, one-tap "Delivered", and push alerts for route updates. The test runs in the friendly pilot accounts, including the largest at-risk account. The question is whether making the per-stop loop fast, and delivering route changes in seconds, keeps drivers in the app all the way to the end of the route instead of dropping off to WhatsApp after about 30 stops.

Validation runs in three steps:
1. **Prototype usability (Weeks 1–2):** 6–8 drivers run a timed route on the [prototype](../04-roadmap/DRIVER-VELOCITY-PROTOTYPE.html) ([Lovable](https://lovable.dev/projects/42695643-27b9-44e8-8919-2e41632034db)). Target: under 20 s per stop, no help needed to find the compliance checks, and the alert noticed in under 2 min.
2. **Controlled pilot A/B (Weeks 3–8):** the test described below.
3. **Ship decision (Week 8)**, then GA rollout with continued guardrail monitoring through Week 12, which is also the renewal decision for the largest account.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | If drivers can complete each stop on **one screen**, with one-tap compliance buttons (Scan · Photo · Safe drop) and one-tap "Delivered", and get **push alerts within seconds** when dispatch changes the route, then the share of driver-shifts **completed fully in-app** rises from **45% to ≥70%**, because the slow 3-screen loop and the 8–15 min reassignment lag are what push drivers to WhatsApp after about 30 stops. |
| Experiment design (A/B, etc.) | **Cluster-randomized A/B by depot** across 3 pilot accounts (about 6 depots, about 120 drivers, about 2,400 driver-shifts over 4 weeks). We randomize by depot, not by driver, because drivers and dispatchers at the same depot share WhatsApp groups and would contaminate the arms.<br>**Control (A):** current app (3-screen mark-delivered, compliance in menus, no push on reassignment).<br>**Variant (B):** Velocity driver flow (one-screen stop card + one-tap compliance chips + one-tap Delivered + route-update alerts + driver-only view).<br>Two-week pre-period to establish each depot's baseline. Then 4 weeks live, with the first 3 days excluded as novelty/learning time. |
| Primary metric | **Driver workflow completion in-app:** the share of driver-shifts where every stop is logged in the app (delivered or can't-deliver with reason), with compliance checks, and synced by the end of the shift. Baseline 45% → target ≥70%. Minimum detectable effect: +10 pp. |
| Secondary metrics | Median **time per stop** (45 s → <20 s) · **stop index of drop-off** (today about 30, target: no drop-off) · **alert acknowledgement time** (8–15 min → <2 min) · **WhatsApp/SMS messages per driver-shift** logged by dispatch (−50%) · driver CSAT on the new flow. |
| Guardrail metric | **Crash rate <1%** (Android 12/13 with 40+ stops) · **POD / delivery-outcome accuracy >99%** (audited sample of 100 stops per depot per week) · **per-stop compliance completion ≥ control** (speed must not come from skipping checks) · **enterprise/admin feature usage ≥95% of baseline** · **alert opt-out rate <10%** (alerts must not become noise). |
| Decision rule (ship / kill / pivot) | **Ship:** variant ≥70% completion *and* ≥ +15 pp vs. control (95% CI excludes 0) *and* every guardrail holds. Roll out to all pilot accounts, then GA.<br>**Iterate:** +5 to +15 pp, *or* time per stop is <20 s but completion is flat. The loop is fast, so the gap is elsewhere: prioritize offline queue/sync (Next), and re-test for 2 weeks.<br>**Kill / pivot:** under +5 pp, *or* **any guardrail breach** (crashes ≥1%, POD accuracy <99%, compliance completion below control). Roll back the variant and pivot toward the coordinator-side root cause (one-click compliance pre-fill, handoff). |

## Findings & decision _(after running it)_

_Pending. The experiment has not run yet. Results will be recorded here at the Week 8 gate._

| Result to record | Control (A) | Variant (B) | Δ / CI | Guardrail OK? |
|---|---|---|---|---|
| Driver workflow completion in-app | | | | |
| Median time per stop | | | | |
| Alert acknowledgement time | | | | |
| WhatsApp/SMS messages per driver-shift | | | | |
| Crash rate · POD accuracy · compliance completion | | | | |

**Decision:** ☐ Ship ☐ Iterate ☐ Kill/Pivot. **Rationale:** _____

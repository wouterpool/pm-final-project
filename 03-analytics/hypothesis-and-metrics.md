# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Pre-work · Hypothesis Check

Before you look at any quantitative data, anchor yourself in what you already know *qualitatively*. Transfer the key outputs from your Modules 1 & 2 deliverables into the table below; you'll return to these after each snapshot to check whether the numbers confirm, contradict, or add nuance.

| Element | Your Answer |
|---|---|
| **Role: who you are solving for (from M2)** | Delivery Driver (Frontline Ops) — A driver with 40+ stops per day, often in weak-signal areas, who receives real-time route reassignments from dispatch. |
| **Goal: what this user is ultimately trying to achieve** | Complete deliveries quickly and reliably with minimal app friction so more packages get delivered per hour and shifts end on time. |
| **Friction / moment of misery: the specific pain blocking their goal** | A driver marks a delivery in the rain, at a doorstep, with a package in one hand. The app requires 3 taps across 3 screens to mark "delivered." It takes 45 seconds per stop. With 50 more stops, the math is brutal. After 30 deliveries, the driver closes RouteLogic and starts texting their dispatcher instead. |
| **Current workaround: the external tool or manual process they rely on (M2)** | Text message thread with dispatcher; paper/screenshot printed route; phone call to dispatch for lost route data; manual GPS navigation (Google Maps/Apple Maps instead of RouteLogic routing). |
| **Problem Hook: your one-sentence framing of the business crisis (M1)** | We must solve churn and restore operational speed and reliability by separating the dispatcher experience from enterprise feature clutter, fixing data-sync lag, and ensuring the app remains responsive offline—so RouteLogic proves it can still be the fastest *and most trustworthy* tool on the market. |
| **Value Proposition: the outcome your initiative promised to deliver (M1)** | For frontline fleet coordinators and their dispatchers, Velocity delivers a focused, single-task dispatch interface that prioritizes speed (time-to-task in seconds, not minutes) *and* reliability (no crashes, real-time sync, offline capability) because enterprise admins and finance teams have separate experiences, unblocking the daily operational work that made RouteLogic valuable in the first place. This is urgent now because the largest customer is trialing a leaner competitor and may leave within 90 days. |

---

## Finalized Product Hypothesis

Based on **feature adoption data showing 69% coordinator abandonment (Snapshot 2), multi-role UI clutter (Snapshot 1), and NPS collapse to 12 with 80% citing complexity as churn reason (Snapshot 3)**, I believe that **separating role-based features (hiding Scheduling 1.9, Reporting 1.1 from driver view)** for **delivery drivers and fleet coordinators** will result in **drivers returning to the app as the system of record and coordinators completing workflows consistently**, as measured by a **70%+ increase in coordinator workflow completion** (from 31% → >80% completing shift handoff). I will protect **app crash rate (<1%), enterprise feature availability (100%), and POD accuracy (>99%)**, and make a go/no-go decision after **90 days with a friendly pilot account**.

---

## Hypothesis Reconciliation Table

| Element | Your Answer |
|---|---|
| **Qualitative evidence (M2): Quote the specific friction / moment of misery** | "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01, Diego) + "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02, Coordinator) |
| **Quantitative evidence (M3): Name the metric and cite the number** | Snapshot 1: Drivers navigate multi-role UI (Dispatch 88%, Compliance 64%, Reporting 3%). Snapshot 2: 69% coordinator abandonment at Compliance Checks (14.6 min, 5× benchmark). Snapshot 3: Coordinator NPS collapsed 30 points (12 from 18); 4 of 5 accounts cite "complexity" as churn reason; Drivers rate Scheduling 1.9/5.0 and Reporting 1.1/5.0 (critical). |
| **Persona: Role, goal, and confirmed friction** | Delivery Driver with 40+ stops per day in weak-signal areas. Goal: Complete deliveries quickly and reliably. Friction: Forced to navigate Scheduling (1.9) and Reporting (1.1)—manager-only features bleeding into driver view—which creates cognitive load and drives drivers away from the app. Secondary friction: Coordinator workflow breaks (69% abandon at Compliance), so drivers never get real-time reassignments, forcing them to use WhatsApp. |
| **Problem you are solving: One sentence** | Remove role-based feature clutter (Scheduling, Reporting, Compliance from real-time dispatch) so frontline drivers and coordinators can focus on the core 5% of features they actually use daily, restoring trust and adoption. |
| **Strategic outcome: Behaviour change → retention/revenue/churn** | Drivers stop using WhatsApp/text as primary coordination channel and return to in-app as system of record. Coordinators complete workflow >80% (not 31%) and stay in app for real-time reassignments. Result: Daily time lost drops 31 min → <10 min. Largest enterprise account cancels competitor trial and renews. NPS recovers +18 (from 12). Complexity stops being the #1 churn reason. |
| **Primary success metric (initiative signal): Leading indicator that gap is closing** | % of frontline users seeing role-based dispatch UI (Target: >85% adoption) + Coordinator workflow completion (Target: >80% reach shift handoff, up from 31%). These are the levers we control. Time-to-mark-delivered (<15s) is secondary/hygiene. |
| **Guardrail metric (product signal): Must NOT drop** | App crash rate stays <1% (reliability is the foundation of trust). Enterprise feature availability stays 100% (we're hiding features, not deleting). Proof-of-delivery accuracy stays >99% (audit trail must be intact). |
| **Decision window: Timeline + go/no-go threshold** | 90 days with friendly enterprise account (pilot). Go gate: Role-based UI adoption >70%, Coordinator workflow completion >75%, NPS trend positive. No-go gate: Crashes exceed 1%, enterprise complaints about hidden features, largest account still evaluating competitor. Scale gate: If go, begin rollout to broader cohort. |

---

## Full Hypothesis Statement

Based on feature adoption data (Snapshot 1), coordinator workflow breakdown (Snapshot 2: 69% abandonment at Compliance; 14.6 min waste), and account health collapse (Snapshot 3: NPS −30 points, 80% cite complexity as churn), I believe that **removing role-based feature clutter from the frontline dispatch experience** (hiding Scheduling 1.9, Reporting 1.1, and moving Compliance out of real-time flow) will result in **drivers and coordinators returning to the app as the system of record instead of using WhatsApp/manual workarounds**, as measured by:

- **Leading Indicator 1: >85% of frontline users adopt role-based dispatch UI** (we control this directly)
- **Leading Indicator 2: >80% of coordinators complete workflow through shift handoff** (up from 31%; unblocks driver reassignments)
- **Output Metric 1: Daily time lost to workarounds drops from 31 min to <10 min**
- **Output Metric 2: Largest enterprise account renews instead of adopting competitor**
- **Output Metric 3: NPS recovers to +15 to +18 (from current 12)**

I will **protect** crash rate (<1%), enterprise feature availability (100%), and POD accuracy (>99%), and make a **go/no-go decision after 90 days** with friendly pilot account.

**Success threshold to scale:** Role-based adoption >70%, coordinator completion >75%, NPS trend positive, no crash rate increase.

---

## Success Metrics (Updated)

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| **% frontline users seeing role-based dispatch UI** | Leading Indicator | >85% adoption | Direct measure: Are we successfully separating role-based features? This is the lever we pull. |
| **Coordinator workflow completion (reach shift handoff)** | Leading Indicator | >80% (from 31%) | Direct measure: Are coordinators staying in app? This unblocks driver adoption. This is the gating factor. |
| **Time-to-mark-delivered** | Hygiene Metric | <15 seconds (30% reduction from 45s) | Nice-to-have. If we solve cognitive load, speed follows. But speed alone won't fix churn. |
| **Daily active sessions (frontline users)** | Output Indicator | +50% vs. baseline | Shows whether drivers are staying in app instead of WhatsApp. Signals trust recovery. |
| **Daily time lost to workarounds** | Output Metric | <10 min (from 31 min) | Business outcome: Churn prevention. Direct proxy for adoption of digital-first workflow. |
| **NPS recovery** | Output Metric | +15 to +18 (from 12) | Business outcome: Accounts stop trialing competitors. Structural shift in satisfaction. |
| **Complexity as churn reason** | Output Metric | <1 of 5 accounts (from 4 of 5) | Business outcome: Proves we solved the #1 churn driver. Accounts renew. |
| **Churn prevention: Enterprise renewal** | North Star / Output | Largest account renews (cancels competitor trial) | The business outcome that justifies the initiative. No renewal = initiative failed. |
| **App crash rate** | Guardrail | <1% (must not worsen) | We can't trade simplicity for instability. If crashes increase, we've failed. |
| **Proof-of-delivery accuracy** | Guardrail | >99% (must not worsen) | We can't trade speed for data quality. If POD fails, audit trail breaks. |
| **Enterprise feature availability** | Guardrail | 100% (must not remove) | Admins and finance still have all reporting. We're hiding, not deleting. |

---

## Hypothesis Validation Approach

| Phase | Timeline | Validation | Go/No-Go Gate |
|---|---|---|---|
| **Phase 1: Design & Prototype** | Weeks 1–2 | Prototype 1-tap delivery, offline caching, real-time sync | Usability testing confirms <15 sec time-to-mark |
| **Phase 2: Pilot with Friendly Account** | Weeks 3–8 | Deploy to 1 enterprise customer's drivers; measure all leading indicators | Leading indicators trend +20% (adoption, session frequency) |
| **Phase 3: Scale & Monitor** | Weeks 9–12 | Roll out to broader cohort; monitor for guardrail violations | Crash rate stays <1%; churn prevention signal appears |
| **Phase 4: Renewal Decision** | Week 12 | Largest customer's renewal decision point | Account renews (or we've killed the initiative) |

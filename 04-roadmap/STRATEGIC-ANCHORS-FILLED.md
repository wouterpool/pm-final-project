# Module 4: Roadmap & Prioritization · Strategic Anchors

**RouteLogic Velocity · Your Reality Filter for Scoring**

---

## Your Strategic Anchors

Before scoring any feature, ground your prioritization in your prior research. These four anchors from your M2/M3 labs are your North Star for scoring "Value." **If a feature doesn't move your primary metric, its Value score can't be a 5.**

| Anchor                                                             | Your Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Persona (M2): Who are you solving for?**                         | **Delivery Driver (40+ stops/day, weak-signal areas) + Fleet Coordinator (dispatcher).** Both are frontline users forced to navigate multi-role UI clutter designed for managers/finance. Their goal: Complete deliveries/coordinate dispatch quickly and reliably with minimal app friction. Their pain: Cognitive load from irrelevant features (Scheduling 1.9/5.0, Reporting 1.1/5.0 for drivers; Compliance taking 14.6 min for coordinators) drives them to WhatsApp workarounds.                                  |
| **Primary success metric (M3): Your leading indicator**            | **End-to-End Workflow Completion Rate >80%** (% of daily operational cycles completing entirely in-app without drivers or coordinators resorting to WhatsApp/text workarounds; up from 30% baseline by Week 8 of pilot). This is the only metric that matters. If a feature doesn't move this, it's a time-sinker.                                                                                                                                                                                                       |
| **Moment of misery (M2): The specific friction blocking the goal** | **Driver in rain at doorstep:** 3 taps across 3 screens to mark "delivered" (45 sec/stop). With 50 more stops, the math is brutal. After 30 deliveries, driver closes RouteLogic and texts dispatcher instead. **Coordinator at dispatch desk:** 14.6 min compliance checks (5× benchmark of 3 min), causing 69% abandonment mid-workflow. Coordinator flees to WhatsApp for real-time coordination. Driver never sees in-app reassignment, so texting becomes the system of record. Daily workaround time: 31 min lost. |
| **Guardrail metric (M3): What must NOT drop or break**             | **Crash rate <1%** (reliability is the foundation of trust; can't trade speed for instability). **Enterprise feature availability 100%** (hiding features, not deleting; managers and finance teams still have reporting access). **POD accuracy >99%** (audit trail must stay intact; can't trade speed for data quality).                                                                                                                                                                                              |

---

## How to Use These Anchors

### When Scoring Value
**Ask yourself:** "Does this feature move Workflow Completion Rate?"

| Feature | Moves Workflow Completion? | Value Score |
|---|---|---|
| **Role-based UI separation** | ✅ YES (unblocks coordinators, enables drivers to get reassignments) | 5 (High) → +20% Workflow Completion |
| **Compliance redesign (1-tap)** | ✅ YES (removes 69% abandonment point) | 5 (High) → +15% Workflow Completion |
| **One-tap delivery marking** | ✅ YES (keeps drivers in-app to completion) | 4–5 (High) → +10–15% Workflow Completion |
| **Real-time sync (<2 min)** | ⚠️ PARTIALLY (supports driver trust, secondary lever) | 3–4 (Medium) → +5% Workflow Completion |
| **Offline capability** | ⚠️ PARTIALLY (edge case, weak-signal areas) | 2–3 (Low-Medium) → +2–3% Workflow Completion |
| **In-app messaging** | ❌ NO (nice-to-have; reinforces system but doesn't unblock) | 1–2 (Low) → <1% Workflow Completion |
| **AI Predictive ETAs** | ❌ NO (adoption 11%, doesn't solve core problem) | 1 (Very Low) → 0% Workflow Completion |

**Rule:** If it doesn't move the primary metric, it's not P0 or P1. Period.

---

### When Scoring Effort
**Ask yourself:** "What's the technical cost?" (Always consult engineering leads.)

Then plot: **Value ÷ Effort Ratio**

| Feature | Value | Effort (Weeks) | Ratio | Quadrant |
|---|---|---|---|---|
| **Role-based UI** | 5 (High) | 2–3 | 1.7 | Major Project (do next) |
| **Compliance redesign** | 5 (High) | 2–3 | 1.7 | Major Project (do after UI) |
| **One-tap marking** | 4–5 (High) | 1–2 | 2.5–4 | Quick Win (do first) |
| **Real-time sync** | 3–4 (Medium) | 2 | 1.5–2 | Major Project (run parallel) |
| **Offline capability** | 2–3 (Low-Medium) | 2–3 | 0.7–1 | Fill-In (spare capacity) |
| **In-app messaging** | 1–2 (Low) | 2–3 | 0.5–1 | Time Sinker (defer) |
| **AI Predictive ETAs** | 1 (Very Low) | 4–6 | 0.2 | Time Sinker (kill) |

---

### When Defending to Stakeholders
**Use the anchors to deflect feature creep:**

**Stakeholder says:** "We should add personalized recommendations for managers"

**You say:** 
> "Let's check that against our anchor: **Our primary metric is Workflow Completion Rate >80%.** Personalized recommendations are nice-to-have for managers, but they don't move Workflow Completion. Our drivers are still abandoning after 30 stops (the moment of misery). Our coordinators are still drowning in compliance (14.6 min instead of <5 min). **Until we move Workflow Completion from 30% → 80%, every engineering hour goes to unblocking the core workflow.** Personalized recommendations are deferred to Q2, after we've solved the core churn driver. If you want to prioritize them now, what should we remove from P0–P1?"

**Result:** The anchor forces a trade-off conversation, not a vague "we'll do both."

---

### When Your Team Gets Confused About Prioritization
**Pull the anchors:**

**Engineer says:** "Should we start on mobile native rewrite?"

**You say:**
> "Let's check the anchors. **Primary metric:** Workflow Completion >80%. **Mobile rewrite:** 8–12 weeks, doesn't move Workflow Completion (web UI works fine). **Moment of misery:** Driver closing app after 30 stops due to 45-sec marking time and Coordinator struggling with 14.6-min compliance. **Can mobile rewrite solve either?** No. It's a time-sinker. We defer this to Q3+ only if performance becomes critical. Right now, our constraint is unblocking workflow completion, not platform performance."

---

## Your Scoring Template

Use these anchors to score every feature. Format:

| Feature | Value (1–5) | Rationale | Effort (Weeks) | Ratio | Quadrant | Recommendation |
|---|---|---|---|---|---|---|
| **Example: One-tap marking** | 4–5 | Keeps drivers in-app past 30-stop abandonment point; moves Workflow Completion +10–15% | 1–2 | 2.5–4 | Quick Win | Ship in P2 (Weeks 4–6) |
| **Your feature:** | | | | | | |

---

## Checklist Before You Score Any Feature

✅ **Is the feature tied to unblocking the persona's moment of misery?** (Driver abandonment OR Coordinator workflow collapse)  
✅ **Does the feature move Workflow Completion Rate?** (If not, it's deferred)  
✅ **Have you consulted engineering on effort?** (Never score alone; always pair with eng leads)  
✅ **Can you defend this score in a stakeholder conversation using the anchors?** (If not, rescore)  
✅ **Is the value score proportional to effort?** (Quick wins are high value/low effort; time-sinkers are low value/high effort)

---

## Your Anchors at a Glance (For Rapid Reference)

🎯 **PRIMARY METRIC:** Workflow Completion >80%  
👥 **PERSONA:** Driver (40+ stops, weak signal) + Coordinator (dispatcher)  
😤 **PAIN POINT:** Driver: 45 sec/stop, closes app after 30. Coordinator: 14.6 min compliance, 69% abandon.  
🛡️ **GUARDRAIL:** Crash <1%, Enterprise features 100%, POD accuracy >99%

**All roadmap decisions filter through these four anchors. If a feature doesn't connect to one or more, it's not on the roadmap.**

---

*Use this template to score every feature in your roadmap. These anchors are your decision-making spine.*

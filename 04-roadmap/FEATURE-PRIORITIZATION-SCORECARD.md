# RouteLogic Velocity: Feature Prioritization Scorecard

**Senior PM Scoring: Effort vs. Value Framework**

---

## Strategic Anchors (Your Decision Framework)

| Anchor | Definition |
|---|---|
| **Persona** | Delivery Driver (40+ stops/day, weak-signal areas) + Fleet Coordinator (dispatcher) |
| **Primary Metric** | End-to-End Workflow Completion Rate >80% (% of daily cycles in-app without workarounds; baseline 30%) |
| **Moment of Misery** | Driver: 45 sec/stop, closes app after 30 stops → texts dispatcher. Coordinator: 14.6 min compliance, 69% abandon → flees to WhatsApp. |
| **Guardrails** | Crash <1%, Enterprise features 100%, POD accuracy >99% |
| **Timeline** | 90-day pilot (Weeks 1–12); go/no-go gates at Week 2, 4, 8, 12 |

---

## Scoring Rubric

**Value (1–5):** 1 = negligible/doesn't move Workflow Completion | 5 = directly unblocks persona's moment of misery + moves metric  
**Effort (1–5):** 1 = days | 2 = 1–2 weeks | 3 = 2–3 weeks | 4 = 3–4 weeks | 5 = 4+ weeks / high complexity  
**Ratio:** Value ÷ Effort (higher = quick wins; lower = time-sinkers)

---

## Feature Scores

| # | Feature | What it does | Value | Effort | Ratio | Quadrant | Rationale |
|---|---|---|---|---|---|---|---|
| **B1** | **One-Click Compliance Checklist** | Collapse 14.6-min compliance → smart pre-fill | **5** | **3** | **1.7** | **Major Project (P1)** | 🎯 **DIRECT HIT:** Removes the 69% coordinator abandonment bottleneck; enables Workflow Completion 30%→65%. Effort is medium-high due to sensor integration + state management, but ROI is undeniable. **PRIORITY: Weeks 2–4, right after role-based UI.** |
| **B3** | **Shift Handoff Wizard** | Guided handoff flow, saves 6.8 min/day | **4** | **2** | **2.0** | **Major Project (P1)** | 🎯 **SECONDARY HIT:** Handoff is 31% complete (need 80%). This makes handoff less painful, increasing completion from 31%→65%. Low effort. Pairs well with Compliance Redesign. **PRIORITY: Weeks 2–4, parallel to B1.** |
| **B6** | **Driver Alert Notifications** | Push alerts on route changes/reassignments | **4** | **2** | **2.0** | **Major Project (P2–P3)** | 🎯 **ENABLES DRIVER ADOPTION:** Drivers stay in-app when they see real-time reassignments (solves 10–15 min WhatsApp lag). Enables Workflow Completion 65%→80%. Low-medium effort. **PRIORITY: Weeks 4–6, after core coordinator workflow is unblocked.** |
| **B5** | **Step Progress Indicator** | Show workflow progress (UX polish) | **2** | **1** | **2.0** | **Quick Win / Fill-In** | ✅ **LOW-IMPACT UX:** Helps coordinators navigate, but doesn't move Workflow Completion. Ship as sprint filler or onboarding task (1 week, spare capacity). Don't block on this. |
| **B9** | **Compliance Audit Trail Export** | One-click PDF for regulatory audits | **2** | **1** | **2.0** | **Fill-In / Guardrail** | ✅ **MAINTAINS ENTERPRISE FEATURES:** Needed for guardrail (enterprise feature availability 100%), not for Workflow Completion. Low effort; ship in Weeks 7–8 as spare capacity. Don't delay core features. |
| **B2** | **Smart Daily Report Auto-Fill** | AI auto-fills daily report (manager feature) | **2** | **3** | **0.7** | **Time Sinker (Defer to Q2)** | ❌ **WRONG PERSONA:** Daily reporting is manager-centric; doesn't move Workflow Completion for drivers/coordinators. 3 weeks effort for 2-point value = poor ROI. Sales wants it; data says no. **DEFER to Q2 after Velocity pilot succeeds.** |
| **B10** | **In-App Coordinator Training** | Guided onboarding for new coordinators | **2** | **2** | **1.0** | **Time Sinker / Fill-In (Defer to Q2)** | ⚠️ **LOWER PRIORITY:** Useful for new hires, but doesn't move Workflow Completion for active coordinators. 2 weeks for 2-point value. **DEFER to Q2 as CS/training workstream.** |
| **B4** | **Mobile-First Coordinator Dashboard** | Mobile native dispatch in 2 taps | **3** | **5** | **0.6** | **Time Sinker (Defer to Q3+)** | ❌ **WRONG CONSTRAINT:** Problem isn't "mobile is hard"; it's "app has too many features" (Compliance 2.2/5.0, Scheduling 2.6/5.0). Mobile-first doesn't solve multi-role clutter. 5 weeks for 3-point value = poor ROI. **DEFER indefinitely until core web workflow is proven.** |
| **B8** | **Fleet Analytics Manager View** | Exec drill-down dashboard | **1** | **4** | **0.25** | **Time Sinker (Reject)** | ❌ **WRONG PERSONA:** Managers aren't our primary user. Drivers + Coordinators are. This doesn't move Workflow Completion. Sales-driven, not data-driven. 4 weeks for 1-point value = bury in backlog. **REJECT for Velocity; revisit after Workflow Completion 80%+ is proven.** |
| **B7** | **Contextual AI ETA Display** | Surface predictive ETA inline | **1** | **3** | **0.3** | **Time Sinker (Kill)** | ❌ **PROOF OF MISMATCH:** Adoption is only 11% (Snapshot 1). Drivers don't use it. Doesn't move Workflow Completion. 3 weeks for 1-point value = waste. **KILL for Velocity; evidence shows drivers want dispatch simplicity, not AI features.** |

---

## Prioritization Summary

### ✅ SHIP THESE (P0–P1: Weeks 1–4)
**High Value, Low-Medium Effort = Quick Wins + Major Projects**

| Priority | Features | Timeline | Expected Outcome |
|---|---|---|---|
| **P0** | Role-based UI separation (from previous sprint) | Weeks 1–2 | Workflow Completion 30%→50% |
| **P1** | B1 (Compliance Checklist) + B3 (Handoff Wizard) | Weeks 2–4 | Workflow Completion 50%→65% |

### ⚡ SHIP NEXT (P2–P3: Weeks 4–8)
**Medium-High Value, Low-Medium Effort = Major Projects + Quick Wins**

| Priority | Features | Timeline | Expected Outcome |
|---|---|---|---|
| **P2** | B6 (Driver Alerts) | Weeks 4–6 | Workflow Completion 65%→80% |
| **P2** | One-tap marking (from previous sprint) | Weeks 4–6 | Workflow Completion +10–15% |

### 📌 SPARE CAPACITY (Weeks 7–8)
**Low Value, Low Effort = Filler Tasks (Do If Time, Don't Block)**

| Feature | Timeline | Purpose |
|---|---|---|
| **B5** (Progress Indicator) | Week 7 | UX polish, onboarding task |
| **B9** (Audit Trail Export) | Week 8 | Maintains guardrail (enterprise features 100%) |

### 🔴 DEFER / REJECT (Backlog, Never / Q2+)

| Feature | Reason | Revisit When |
|---|---|---|
| **B2** (Report Auto-Fill) | Doesn't move Workflow Completion for frontline; manager-centric | After Velocity succeeds; consider for manager workstream Q2 |
| **B10** (Training) | Low priority; new hire feature, not on critical path | Q2+; defer to CS/training workstream |
| **B4** (Mobile Dashboard) | Wrong constraint; problem is feature clutter, not mobile UX | Q3+ only if performance issues emerge on web |
| **B8** (Analytics Dashboard) | Wrong persona; doesn't move Workflow Completion | Reject for Velocity; revisit after Workflow Completion 80%+ |
| **B7** (AI ETA) | Evidence of mismatch: 11% adoption; drivers don't want AI | Kill indefinitely; drivers want simplicity, not AI features |

---

## Scoring Decisions Explained

### Why B1 (Compliance Checklist) is P1, Not P0

**Decision:** This is the highest-ROI feature after role-based UI.

**Rationale:**
- Moment of misery: Compliance at 14.6 min is where 69% of coordinators abandon (Snapshot 2)
- Primary metric impact: Moving compliance from 14.6 min → <5 min unlocks Workflow Completion 50%→65%
- Effort: 2–3 weeks (medium-high, but defensible ROI)
- Sequencing: Must come after role-based UI (which simplifies the dispatcher view), because coordinators need to reach compliance step first

**What could go wrong:** Sensor integration reliability <99%, edge cases where data can't be auto-populated. **Mitigation:** Plan 1-week spike (Week 1) to validate sensor reliability before committing to full build (Weeks 2–4).

---

### Why B6 (Driver Alerts) is P2–P3, Not P1

**Decision:** High-value, but secondary to unblocking coordinator workflow.

**Rationale:**
- Moment of misery: Drivers don't see reassignments in time (10–15 min WhatsApp lag)
- Primary metric impact: Push alerts enable drivers to stay in-app for real-time workflow; Workflow Completion 65%→80%
- Effort: 2 weeks (low-medium)
- Sequencing: Comes after Compliance Redesign, because coordinators need to successfully assign routes first. If coordinators are drowning in compliance, there's nothing to push.

**Dependency:** Requires B1 (Compliance Checklist) to work. If Compliance is still taking 10+ min in Week 4, coordinators aren't assigning routes fast enough for alerts to matter.

---

### Why B2 (Smart Report Auto-Fill) is Deferred

**Decision:** Data says no, despite Sales pressure.

**Rationale:**
- Moment of misery: This doesn't address driver/coordinator pain. It's a manager convenience feature.
- Primary metric: Doesn't move Workflow Completion for frontline users
- Effort: 3 weeks
- ROI: 3 weeks effort for <1% metric impact = poor trade-off
- Persona alignment: Our persona is Driver + Coordinator, not Manager. Managers want reporting; Drivers + Coordinators want dispatch simplicity.

**Stakeholder conversation:**
> "Sales wants B2 because one customer asked for report automation. But our data (Snapshot 3) shows Managers already rate Reporting 4.5/5.0 (satisfied). Meanwhile, Drivers rate Scheduling 1.9/5.0 and Coordinators abandon at Compliance (14.6 min). We're betting the company on Workflow Completion >80%. B2 doesn't move that. We defer B2 to Q2, after we've proven Velocity works. If we ship B2 now, we delay Compliance Redesign by 3 weeks, risking our 90-day window."

**Result:** Sales understands the trade-off. Everyone agrees: Workflow Completion first, then reporting.

---

### Why B4 (Mobile Dashboard) is Deferred

**Decision:** Solving the wrong problem.

**Rationale:**
- Moment of misery: Drivers close app after 30 stops due to 45-sec marking time AND cognitive load from multi-role UI (Scheduling 1.9, Reporting 1.1)
- Mobile dashboard doesn't solve cognitive load; it's just UI responsive design
- Effort: 5 weeks (very high; full mobile redesign)
- ROI: 5 weeks effort for 3-point value = poor ratio
- Evidence: Drivers love Core Dispatch (4.3/5.0 on web). The problem isn't web UX; it's feature clutter.

**Stakeholder conversation:**
> "Mobile dashboard would be nice, but we have no evidence that drivers want mobile. We have evidence that they want dispatch simplicity. Web role-based UI solves that for 2 weeks of work. Mobile native solves it for 5 weeks. We're choosing web first."

**Result:** Deferred to Q3+ only if performance issues emerge.

---

### Why B7 (AI ETA) is Killed

**Decision:** Evidence of mismatch.

**Rationale:**
- Adoption: Only 11% (Snapshot 1); drivers don't use it
- Primary metric: Doesn't move Workflow Completion
- Effort: 3 weeks
- ROI: 3 weeks effort for 0% metric impact = waste

**Key insight:** This is a signal that we (RouteLogic) have been saying yes to low-value features for years. AI ETA sounded cool at the time; it got built; adoption was 11%; we still ship it. Velocity is about saying no to low-value features, even (especially) the ones we already invested in.

**Stakeholder conversation:**
> "AI ETAs have only 11% adoption. That's proof that drivers don't want it. We're not burying this in the backlog 'for later'; we're rejecting it. If adoption ever reaches 50%+, we'll reconsider. Until then, every engineering hour goes to Workflow Completion."

**Result:** Freed up 3 weeks of engineering capacity for higher-value features.

---

## Go/No-Go Gates (How Scores Adjust)

**Week 2 Gate:** Workflow Completion >50%?
- If YES: B1 (Compliance) is on track → proceed to Weeks 2–4
- If NO: Role-based UI redesign failed → revisit B1 scope or pivot entire approach

**Week 4 Gate:** Workflow Completion >65% + Compliance <8 min?
- If YES: B1 + B3 successful → unlock B6 (Alerts) in Weeks 4–6
- If NO: Compliance still broken → extend B1 scope, delay B6

**Week 8 Gate:** Workflow Completion >80%?
- If YES: Pilot is succeeding → plan Q2 work (B2, B10, B4 deferred items)
- If NO: Driver adoption fragile → pivot strategy; re-score B4–B8 for different approach

---

## Summary: The Ruthless Scorecard

| Quadrant | Features | Action |
|---|---|---|
| **Quick Wins** | B5 (Progress), B9 (Audit) | Spare capacity; don't block |
| **Major Projects** | B1 (Compliance), B3 (Handoff), B6 (Alerts) | P0–P2; build in sequence |
| **Fill-Ins** | (spare capacity tasks) | Use for onboarding/polish |
| **Time Sinkers** | B2, B4, B7, B8, B10 | Defer to Q2 or reject indefinitely |

**The rule:** If it doesn't move Workflow Completion or unblock the persona's moment of misery, it's not on the roadmap. Period.

---

*Scoring completed. Ready to present to exec team and engineering leads.*

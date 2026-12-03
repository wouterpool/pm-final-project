# A Roadmap Checklist: Five Things Every Good Roadmap Gets Right

**Reference Slide · Module 4 Roadmap Quality Gates**

---

## Overview

Five things every good roadmap gets right. Use this checklist before you publish your roadmap to avoid common pitfalls.

---

## 01. The Right Level of Detail for Your Audience

**Principle:** Leaders need outcomes and rough timing. Teams need deliverables. One roadmap, different views.

### What This Means
- **Executive view:** "P0 is role-based UI dispatch (Weeks 1–2). Success = Workflow Completion 50%. Impact = unblocks coordinator adoption."
- **Team view:** "P0 deliverables: Dispatch role UI, hide compliance from driver view, re-route finance reporting to manager portal. Dependencies: Design system complete by Week 1."
- **Same roadmap, two levels of abstraction.**

### For RouteLogic Velocity
| Audience | View | Detail Level |
|---|---|---|
| **Executive (C-suite, Board)** | 1-pager: P0–P4 overview + North Star metric + Go/No-Go gates + Risk | Outcomes, timing, business case |
| **Product Team** | Full roadmap: P0–P4 sequencing + wireframes + technical dependencies + success criteria | Deliverables, sprint allocation, blockers |
| **Design Team** | P0–P1 workstreams: Role-based UI specs, compliance UX, interaction flows | Wireframes, design system, QA criteria |
| **Engineering Team** | Technical breakdown: API changes, database schema, offline sync logic, testing plan | Code, architecture, effort estimates |

**Checklist:** ✅ Does your roadmap have multiple views, or is it one flat list that makes execs bored and engineers confused?

---

## 02. Organise Work Thematically

**Principle:** Group by outcome, capability, or team—not as a flat list of features.

### What This Means
❌ **Bad:** 
```
1. Add compliance checklist redesign
2. Build role-based UI for drivers
3. Implement real-time sync
4. One-tap delivery marking
5. Offline capability
6. In-app messaging
```
(This is a feature wish list, not a roadmap. No strategy, no sequencing, no logic.)

✅ **Good:**
```
PHASE 1: Unblock Coordinator Workflow (Weeks 1–4)
  Theme: Simplify the dispatch coordinator experience
  Outcome: Workflow Completion 50% → 65%
  
  - P0: Role-based UI separation (hide multi-role clutter)
  - P1: Compliance redesign (1-tap or async out of real-time flow)
  
PHASE 2: Enable Driver Adoption (Weeks 4–8)
  Theme: Keep drivers in-app as system of record
  Outcome: Workflow Completion 65% → 80%
  
  - P2: One-tap delivery marking + offline caching
  - P3: Real-time reassignment sync + push notifications
  
PHASE 3: Sustain & Reinforce (Weeks 8+)
  Theme: Lock in habit formation and competitive advantage
  Outcome: Workflow Completion >80% sustained
  
  - P4: In-app messaging (replace WhatsApp)
  - Continuous monitoring & optimization
```
(This is a strategy expressed as themes, phases, and outcomes.)

### For RouteLogic Velocity
| Phase | Theme | Outcome | Features |
|---|---|---|---|
| **Phase 1: Coordinator Workflow** | Simplify dispatch experience | Workflow Completion 30%→65% | Role-based UI (P0) + Compliance redesign (P1) |
| **Phase 2: Driver Adoption** | Keep drivers in-app as system of record | Workflow Completion 65%→80% | One-tap marking (P2) + Real-time sync (P3) |
| **Phase 3: Sustain Habit** | Lock in and reinforce system of record | Workflow Completion >80% sustained | In-app messaging (P4) + Continuous optimization |

**Checklist:** ✅ Is your roadmap organized by phases/themes (strategy-driven), or is it a flat feature list (request-driven)?

---

## 03. People Need to Know What and Why, as Well as When

**Principle:** Every item says what it is and which outcome it moves, not just the date it lands.

### What This Means
❌ **Bad:**
```
Q2 2024
- Role-based UI
- Compliance redesign
- One-tap marking
```
(Why are we doing these? What problem do they solve? Who cares?)

✅ **Good:**
```
PHASE 1 (Weeks 1–4): Unblock Coordinator Workflow
Outcome: Workflow Completion 50% (up from 30%)

Feature: Role-based UI for Dispatch Coordinator
  Problem: Coordinators navigating multi-role clutter (Dispatch + Compliance + Finance + Scheduling) → 69% abandon at compliance
  Solution: Hide Finance/Scheduling from dispatch view; keep only Dispatch + Compliance (optimized)
  Success: Coordinator workflow completion 31% → 65%; session continuity 5-min to 20-min blocks
  Effort: 2 weeks design + eng; frontend API changes; progressive disclosure logic
  Risk: Design system not ready by Week 1; compliance still takes 14 min even after UI separation

Feature: Compliance Redesign (1-tap or async)
  Problem: Compliance checks take 14.6 min (5× benchmark); 48% abandon at this step
  Solution: Auto-populate compliance from sensor data; require 1-tap approval instead of manual form
  Success: Compliance time 14.6 min → <5 min; coordinator handoff completion 31% → 65%
  Effort: 2 weeks backend (sensor integration) + 1 week frontend
  Risk: Sensor reliability <99%; coordinators still need manual override
  Dependency: Requires P0 (role-based UI) to be live first (coordinators need to get to compliance step first)
```

### For RouteLogic Velocity
**Template for Each Roadmap Item:**
- **What:** Feature name + 1-line description
- **Why:** Problem it solves (tied to Snapshot 2 or 3 pain point)
- **When:** Timeline (weeks, not quarters)
- **Outcome:** Which metric moves? By how much? (Workflow Completion 30%→50%)
- **How:** Key deliverables, effort estimate, dependencies
- **Risk:** What could go wrong? What assumptions are we making?

**Checklist:** ✅ Does each roadmap item explain its problem, outcome, and effort—or just list a feature and a date?

---

## 04. Show What You're Not Doing

**Principle:** Parked items and explicit nos stop the same requests coming back every quarter.

### What This Means
Backlog items that are **good ideas but not on the roadmap right now** should be listed visibly, with a brief explanation of *why* they're parked.

✅ **Example:**
```
PARKED (Future Quarters, Not on P0–P4):

🟡 AI Predictive ETAs (Deferred)
  Why: Adoption is only 11% (Snapshot 1). Drivers don't use it. Low impact on Workflow Completion.
  When: Revisit after Workflow Completion >80% is sustained. May be a Phase 4 optimization.
  
🟡 Shift Scheduling Module (Deferred)
  Why: Coordinator adoption is 42%, low engagement. Not core to dispatch. Belongs in manager UI, not real-time dispatch.
  When: Revisit after role-based UI separation; shift scheduling can move to separate manager portal.
  
🟡 Financial Reporting Enhancements (Deferred)
  Why: Drivers + Coordinators never use it (3% and 8% adoption). Managers own this. Not on critical path for Workflow Completion.
  When: Post-Velocity pilot; can be a Phase 4 or separate manager workstream.
  
🔴 Mobile App Native Rewrite (Rejected)
  Why: Effort is 8 weeks + tech debt. Web app role-based UI separation delivers 80% of value in 4 weeks. ROI doesn't justify rewrite.
  When: If performance issues emerge post-pilot, revisit. For now, web is sufficient.
```

### For RouteLogic Velocity
**Sections to include:**
- **On Roadmap (P0–P4):** Features you're committing to
- **Parked (Future Consideration):** Good ideas; not on critical path; revisit after validation
- **Rejected (Not Doing):** Explicitly blocked; explain why; prevents repeated requests

**Checklist:** ✅ Does your roadmap explicitly show what you're *not* doing, or do stakeholders have to guess?

---

## 05. HTML + AI = Roadmap Superpowers

**Principle:** Build it as a living, clickable page. AI makes it quick to update, easy to share, and detail on demand.

### What This Means
❌ **Static:** PowerPoint slides, quarterly updates, stakeholders asking "What's the status?" every week

✅ **Living:** 
- Interactive HTML roadmap with:
  - Phase view (high-level sequencing)
  - Feature view (expandable cards with detail)
  - Timeline view (Gantt-like, responsive to gate updates)
- AI-assisted: "Update Phase 1 completion status to 75% and re-score P2 impact"
- Shared: Central URL; everyone sees the same version; comments/feedback embedded
- Responsive: Updates reflect gate results (Week 2 → Week 4 → Week 8) in real time

### For RouteLogic Velocity
**A simple living roadmap could include:**

```html
<Roadmap>
  <Phases>
    <Phase1>
      Title: Unblock Coordinator Workflow
      Timeline: Weeks 1–4
      Outcome: Workflow Completion 50%
      Status: [On track / At risk / Blocked] ← Updated weekly
      Features:
        - Role-based UI (P0) | Status: 80% done | Gate: Design system ready by Week 1
        - Compliance redesign (P1) | Status: 20% done | Gate: Sensor integration by Week 2
    </Phase1>
    <Phase2>
      Title: Enable Driver Adoption
      Timeline: Weeks 4–8
      Outcome: Workflow Completion 80%
      Status: [Ready to start / Not yet ready] ← Depends on Phase 1 gate
      Features:
        - One-tap marking (P2) | Status: Blocked on Phase 1
        - Real-time sync (P3) | Status: Blocked on Phase 1
    </Phase2>
  </Phases>
  
  <Metrics>
    North Star: Workflow Completion Rate
    Current: 30%
    Phase 1 Target: 50% (by Week 4)
    Phase 2 Target: 80% (by Week 8)
    Live tracking: [Graph showing weekly progress]
  </Metrics>
  
  <Gates>
    Week 2: Workflow Completion >50%? [On track / At risk]
    Week 4: Workflow Completion >65%? [Ready to proceed / Pivot needed]
    Week 8: Workflow Completion >80%? [Success / Needs adjustment]
  </Gates>
  
  <Parked>
    - AI Predictive ETAs (adoption 11%, not core)
    - Shift Scheduling (coordinator adoption 42%, belongs in manager UI)
    - Financial Reporting (drivers 3%, coordinators 8%, not on critical path)
  </Parked>
</Roadmap>
```

### Why This Matters
- **Quick to update:** "Phase 1 is 80% done" takes 10 seconds, not 2 hours
- **Easy to share:** Stakeholders see live progress; no "I didn't know" surprises
- **Detail on demand:** Execs see phases; teams click to see deliverables; designers see wireframes
- **Data-driven:** Shows gate results (Week 2: Workflow Completion 55% ✅ Proceed) automatically

**Checklist:** ✅ Is your roadmap a static document that gets stale, or a living page that stakeholders check weekly?

---

## RouteLogic Velocity: Checklist for Your Module 4 Roadmap

Before you publish, verify:

| Check | For Velocity Roadmap |
|---|---|
| **01. Right level of detail** | ✅ Executive view (1-pager) + Team view (full deliverables) + Design/Eng views (technical) |
| **02. Thematic organization** | ✅ 3 phases (Coordinator Workflow → Driver Adoption → Sustain Habit), not flat feature list |
| **03. What + Why + When** | ✅ Each feature has: Problem, Solution, Outcome metric, Effort estimate, Dependency, Risk |
| **04. What you're not doing** | ✅ Parked list (AI ETAs, Shift Scheduling, Reporting) with rationale; Rejected list (mobile rewrite) with why |
| **05. Living document** | ✅ Shared HTML or interactive doc (Airtable, Figma, or Sheets); weekly gate updates; stakeholder access |

---

## Summary

✅ **Right level of detail:** Different views for different audiences  
✅ **Thematic organization:** Phases and outcomes, not flat features  
✅ **What + Why + When:** Every item explains its problem, outcome, and effort  
✅ **Show what you're not doing:** Parked and rejected items prevent repeat requests  
✅ **Living document:** Interactive, updateable, shared; not a static PowerPoint

---

*Reference: Product School Module 4 · Roadmap Quality Checklist*

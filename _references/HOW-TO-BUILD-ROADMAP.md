# How to Build a Roadmap: Step-by-Step

**Reference Slide · Module 4 Roadmap Execution**

---

## Overview

The roadmap bridges your strategy and your team's actual capacity. Three steps turn a pile of requests into a sequenced plan the whole org supports.

---

## Step 1: Ideate & Collect

**Goal:** Align leadership on the core vision and gather the reality checks you'll need.

### Actions
- **Align leadership early on the core vision**
  - What problem are we solving? (Not: what features are we building?)
  - What's our north star metric? (Workflow Completion >80%)
  - What's the timeline and churn risk? (90-day window, largest account at risk)
  - Get executive buy-in BEFORE you sequence—avoid roadmap thrash

- **Gather cross-team inputs (design + eng reality check)**
  - Design: "What's technically feasible? What's the interaction model?"
  - Engineering: "What are the dependencies? What's truly P0 vs. nice-to-have?"
  - Product: "What solves the problem? What's scope creep?"
  - Don't let one function own the roadmap; distribute the thinking

- **Centralize product concepts in one source**
  - One document (not Slack threads, not random spreadsheets)
  - Single source of truth for: Problem → Feature → Success Metric
  - Everyone knows where to find the vision

---

## Step 2: Prioritize & Sequence

**Goal:** Turn requests into a defensible prioritization that balances growth with de-risking.

### Actions
- **Score opportunities as impact vs. effort**
  - Impact: How much does this move the north star metric (Workflow Completion)?
  - Effort: How much engineering capacity does it require?
  - Plot on 2×2: High-Impact-Low-Effort go first (P0); Low-Impact-High-Effort go last
  - For RouteLogic: Role-based UI = high impact, medium effort → P0

- **Balance growth with a 70/20/10 split**
  - 70% = Core problem-solving features (P0–P1: role-based UI, compliance redesign)
  - 20% = High-value enhancements (P2–P3: one-tap marking, real-time sync)
  - 10% = Exploratory or nice-to-have (P4: in-app messaging, advanced reporting)
  - Prevents over-commitment and leaves room to respond to data

- **De-risk technical dependencies**
  - What features block other features? (Role-based UI unblocks compliance testing)
  - What needs design/discovery first? (Compliance redesign needs UX research)
  - Sequence to minimize blocking: P0 (independent) → P1 (depends on P0) → P2–P3 (can run parallel)

---

## Step 3: Communicate & Manage

**Goal:** Keep the org aligned as you execute and learn.

### Actions
- **Review with key stakeholders (Sales, Compliance, Enterprise)**
  - Sales: "Does this address customer churn concerns?"
  - Compliance: "Do we maintain enterprise audit trail and reporting?"
  - Enterprise (the pilot account): "Are we solving *your* problem?"
  - Surface disagreements now; don't let them surprise you at launch

- **Publish a central source of truth**
  - One living document: Vision + North Star Metric + Roadmap + Go/No-Go Gates
  - Shared with whole org: Prevents "I didn't know we were doing that"
  - Explicit: Why each feature is P0/P1/P2 (the trade-off logic)
  - Updated weekly/bi-weekly: "New data from Week 2 pilot shows compliance is worse than expected. We're bringing P1 forward."

- **Iterate on a cadence as new evidence emerges**
  - Week 2 gate: "Workflow Completion 50%?" → Adjust P1 timing if needed
  - Week 4 gate: "Compliance <8 min?" → Replan if compliance redesign failed
  - Week 8 gate: "Workflow Completion 80%?" → Confirm P2–P3 sequencing or pivot
  - Frame changes as evidence-based, not thrash: "We learned X, so we're adjusting"

---

## For RouteLogic Velocity: Applying the Framework

### Step 1: Ideate & Collect (DONE ✅)
- ✅ Leadership aligned: "Restore operational simplicity to prevent churn"
- ✅ North star metric: "End-to-End Workflow Completion >80%"
- ✅ Cross-team inputs: Design + Eng reality check in hypothesis table (M3)
- ✅ Single source: Hypothesis & Success Metrics document

### Step 2: Prioritize & Sequence (NEXT)
- Score each feature: Impact (moves Workflow Completion?) vs. Effort (engineering capacity?)
- 70/20/10 split: 70% core (P0–P1), 20% enhancements (P2–P3), 10% exploratory (P4)
- De-risk dependencies: P0 (role-based UI) → P1 (compliance) → P2–P3 (parallel marking + sync)

**P0–P1 Sequencing Logic:**
- Role-based UI: Unblocks coordinator workflow completion (30%→50%)
- Compliance redesign: Removes the 69% drop-off (50%→65%)
- One-tap marking: Keeps drivers in-app to completion (65%→80%)
- Real-time sync: Sustains trust and stickiness (reinforces 80%)

### Step 3: Communicate & Manage (ONGOING)
- Review with Sales, Compliance, Enterprise pilot account
- Publish: Vision + Hypothesis + Roadmap + Weekly Gates
- Iterate: Week 2, 4, 8, 12 gates; adjust sequencing based on data

---

## Tools Reference

### Dedicated Roadmap SaaS
- **ProductBoard:** Prioritization + stakeholder feedback
- **Aha!:** Comprehensive roadmap + planning
- **Airfocus:** Impact vs. effort scoring
- **Roadmunk:** Timeline-based roadmap visualization
- **ProductPlan:** Swimlane roadmaps + dependencies

### Vibecoding / AI-Assisted Tools
- **AI Studio:** Concept exploration and ideation
- **Lovable:** UI mockups and interactions
- **Bolt:** Technical prototype and de-risking

### Generic Productivity
- **Airtable:** Flexible roadmap database (good for 70/20/10 tracking)
- **Keynote & Sheets:** Presentation + data collaboration
- **Excel & PowerPoint:** Simple sequencing + stakeholder comms

**For RouteLogic:** A shared sheet (Airtable or Sheets) + weekly stakeholder review call is likely sufficient. Focus on communication cadence, not tool sophistication.

---

## Key Takeaways

✅ **Step 1 (Ideate):** Align on vision + metric + dependencies before sequencing  
✅ **Step 2 (Prioritize):** Use impact/effort scoring + 70/20/10 split + de-risk dependencies  
✅ **Step 3 (Communicate):** Weekly gates + living document + evidence-based pivots  

✅ **For Velocity:** You have Step 1 done. Now execute Steps 2–3 with the diagnostic metrics as your feedback loop.

---

*Reference: Product School Module 4 · Roadmap & Prioritization*

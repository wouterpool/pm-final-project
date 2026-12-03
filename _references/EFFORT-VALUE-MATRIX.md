# The Effort vs. Value Matrix: Your Reality Filter for the Backlog

**Reference Slide · Module 4 Prioritization Framework**

---

## Overview

Your reality filter for the backlog. Value is the anticipated lift on the success metric you defined in Module 3; Effort is the technical cost you size with your engineering leads. As the gatekeeper of engineering time, your job is to isolate the quick wins and kill the time-sinkers.

---

## The Framework: 4 Quadrants

### QUADRANT 1: Quick Wins (High Value, Low Effort)
**Strategy:** Build first. These unblock other work and prove momentum.

**Characteristics:**
- High impact on your north star metric (Workflow Completion)
- Low engineering cost (1–2 weeks, minor dependencies)
- Low risk (clear technical solution, minimal unknowns)
- High morale (team ships something that matters, fast)

**Examples:**
- Search Optimization (Spotify): High value (improves discovery), low effort (algorithm tweak)
- One-tap delivery marking (RouteLogic): High value (keeps drivers in-app), low effort (UI simplification)
- Progressive disclosure (hide finance from driver view): High value (reduces cognitive load), low effort (feature flags)

**Action:** Commit these in P0–P1. No debate. Ship them first.

---

### QUADRANT 2: Major Projects (High Value, High Effort)
**Strategy:** Next bets. Sequence after quick wins to maintain momentum and reduce risk.

**Characteristics:**
- High impact on your north star metric
- High engineering cost (3–6 weeks, complex dependencies, design unknowns)
- Medium-to-high risk (requires new architecture, integrations, or major UX changes)
- Requires unblocking or sequencing before starting

**Examples:**
- Role-based UI separation (RouteLogic): High value (unblocks coordinator workflow), medium-to-high effort (UI redesign, feature flags, testing)
- Compliance redesign—1-tap or async (RouteLogic): High value (removes 69% bottleneck), medium-to-high effort (backend sensor integration, state management)
- Real-time sync + reassignment push (RouteLogic): High value (proves app is faster than WhatsApp), medium effort (backend push logic, mobile latency optimization)

**Action:** Lock these in P1–P2 after quick wins validate momentum. De-risk with spikes (1-week design/technical investigation). Don't let them slip into time-sinker territory.

---

### QUADRANT 3: Fill-Ins (Low Value, Low Effort)
**Strategy:** Use for spare capacity. Build between major projects to avoid idle time, but don't let them displace high-value work.

**Characteristics:**
- Low impact on your north star metric
- Low engineering cost (1 week or less)
- Low risk (clear technical solution, isolated from other work)
- Useful for onboarding new engineers or filling sprint gaps

**Examples:**
- Lyrics integration (Spotify): Low value (doesn't improve core music discovery), low effort (data feed integration)
- Bug fixes and polish tasks (RouteLogic): Low value individually, low effort, valuable for stability
- UI improvements (better button placement, spacing tweaks): Low value on metric, low effort

**Action:** Assign to junior engineers or as sprint filler. Celebrate getting 5+ of these done as "quality tax" but don't confuse them with strategic progress.

---

### QUADRANT 4: Time Sinkers (Low Value, High Effort)
**Strategy:** Defer or kill. These are the gravity wells that swallow engineering time and produce minimal lift on your metric.

**Characteristics:**
- Low impact on your north star metric
- High engineering cost (4+ weeks, significant dependencies, architectural changes)
- High risk (new technology, uncertain ROI, easy to get trapped in perfectionism)
- Often sound good in theory but don't move the needle in practice

**Examples:**
- Mobile native rewrite (RouteLogic): 8–12 weeks effort; Drivers love web dispatch UI (4.3/5.0); native won't move Workflow Completion; defer
- AI Predictive ETAs (RouteLogic): 6 weeks effort; only 11% adoption (Snapshot 1); low value on Workflow Completion; kill for now
- Social API expansion (Spotify): High effort to open APIs; low usage; risk of security issues; defer until core platform is stable
- Personalized recommendations (Spotify early): 8 weeks effort; uncertain impact on engagement; turned out to be a time-sinker until algorithm was 10x better

**Action:** Explicitly defer ("Q3 2024, not in scope") or kill ("Rejected: ROI doesn't justify 8 weeks; revisit after core initiative succeeds"). Don't let them creep into the roadmap. Make this decision visible.

---

## How to Calculate Value

**Value = Anticipated Lift on Your North Star Metric**

For RouteLogic, your north star is **Workflow Completion Rate > 80%**.

| Feature | Current State | Target State | Value Lift | Why |
|---|---|---|---|---|
| **Role-based UI** | Coordinators abandon at 69%; Workflow Completion 30% | Coordinators reach handoff 65%; Workflow Completion 50% | +20% → High Value | Directly unblocks coordinator workflow; gating factor |
| **Compliance redesign (1-tap)** | Compliance takes 14.6 min; 48% abandon at this step | Compliance <5 min; 90% complete; Workflow Completion 65% | +15% → High Value | Removes the primary abandonment point; enables drivers to get reassignments |
| **One-tap marking** | Time-to-mark 45 sec; drivers close app after 30 stops | Time-to-mark <15 sec; drivers mark >90% daily | +10–15% → High Value | Keeps drivers in app to complete workflow; enables Workflow Completion 65%→80% |
| **Real-time sync (<2 min)** | Reassignments lag 10–15 min via WhatsApp | Drivers receive in-app within <2 min | +5% → Medium Value | Trust signal; enables drivers to stay in app; secondary to core workflow |
| **Offline capability** | Drivers in weak-signal areas lose route data | Drivers can mark offline; sync when reconnected | +3–5% → Medium Value | Enables Workflow Completion in edge cases; improves reliability |
| **In-app messaging** | Coordinators + drivers use WhatsApp; dual systems | Communication happens in-app; single system | +2–3% → Low Value | Nice-to-have; reinforces system of record but not critical path |
| **AI Predictive ETAs** | Adoption 11%; low usage despite high investment | Still 11% adoption; doesn't move Workflow Completion | 0% → Low Value | Headline feature but doesn't solve core problem; misdirected investment |
| **Personalized recommendations** | Managers get generic reports | Managers get role-specific insights | +2% → Low Value | Nice-to-have; doesn't move Workflow Completion |

**Rule of thumb:**
- **High Value:** Moves north star metric >10% (solves core problem)
- **Medium Value:** Moves north star metric 3–10% (enables or supports core problem)
- **Low Value:** Moves north star metric <3% (nice-to-have, doesn't solve core problem)

---

## How to Calculate Effort

**Effort = Technical Cost Sized with Engineering Leads**

| Feature | Dev Weeks | Design Weeks | QA Weeks | Blockers/Unknowns | Effort Level |
|---|---|---|---|---|---|
| **Role-based UI** | 2–3 | 1 | 1 | Design system ready by Week 1; feature flag logic | Medium |
| **Compliance redesign (1-tap)** | 2–3 | 1 | 1 | Sensor reliability >99%; state management untested | Medium-High |
| **One-tap marking** | 1 | 0.5 | 0.5 | Offline caching known pattern | Low |
| **Real-time sync** | 2 | 0 | 1 | Mobile push reliability; network latency | Medium |
| **Offline capability** | 2–3 | 0 | 1 | SQLite sync logic; edge cases | Medium-High |
| **In-app messaging** | 2–3 | 1 | 1 | Integration with existing chat service | Medium |
| **AI Predictive ETAs** | 4–6 | 1 | 1 | Algorithm training; edge cases; model updates | High |
| **Mobile native rewrite** | 8–12 | 2 | 2 | Complete rewrite; feature parity; testing | Very High |
| **Personalized recommendations** | 3–4 | 1 | 1 | Data modeling; performance testing | Medium |

**Rule of thumb:**
- **Low Effort:** <2 weeks total (1 dev + 0.5 design + 0.5 QA)
- **Medium Effort:** 2–4 weeks total
- **High Effort:** 4–6 weeks total
- **Very High Effort:** 6+ weeks total (consider splitting or deferring)

---

## Applying the Matrix to RouteLogic Velocity

```
                    HIGH VALUE
                        ↑
                        |
    QUICK WINS          |           MAJOR PROJECTS
    (Build first)       |           (Next big bets)
                        |
  One-tap marking ●     |           ● Role-based UI
                        |           ● Compliance redesign
                        |           ● Real-time sync
                        |
        FILL-INS        |           TIME SINKERS
        (Spare time)    |           (Defer/kill)
                        |
                        |           ● AI Predictive ETAs
                        |           ● Personalized Recommendations
                        |           ● Mobile native rewrite
                        |
        LOW VALUE       |
                        |
    ←─────────────────────────────────→
       LOW EFFORT              HIGH EFFORT
```

### Quadrant Mapping for RouteLogic

| Quadrant | Features | Action | Timeline |
|---|---|---|---|
| **Quick Wins** | One-tap marking (1-2 weeks, +10–15% value) | Build in P2, early in sprint | Weeks 4–6 |
| **Major Projects** | Role-based UI (2–3 weeks, +20% value) | P0, build first | Weeks 1–3 |
| | Compliance redesign (2–3 weeks, +15% value) | P1, build after UI | Weeks 2–4 |
| | Real-time sync (2 weeks, +5% value) | P3, can run parallel with marking | Weeks 4–6 |
| **Fill-Ins** | Bug fixes + polish (1 week, <1% value) | Spare capacity, sprint filler | Ongoing |
| | UI refinements (1 week, <1% value) | Onboarding task | Weeks 7–8 |
| **Time Sinkers** | AI Predictive ETAs (4–6 weeks, 0% value) | Kill for now; revisit after Workflow Completion 80%+ | Deferred |
| | Personalized Recommendations (3–4 weeks, +2% value) | Defer; nice-to-have | Q2 2024+ |
| | Mobile native rewrite (8–12 weeks, 0% value) | Reject; web is sufficient | Never (unless performance crisis) |
| | In-app messaging (2–3 weeks, +2% value) | P4, low priority | Weeks 8+ |

---

## The Decision Logic: What to Do in Each Quadrant

### For Quick Wins (High Value, Low Effort)
✅ **Decision: SHIP IT**
- No justification needed
- Prioritize in sprint
- Use to build momentum and team morale
- Reference: One-tap marking (1-2 weeks, +15% Workflow Completion)

### For Major Projects (High Value, High Effort)
✅ **Decision: SEQUENCE IT**
- Rank by value/effort ratio
- De-risk with 1-week spikes (design/technical investigation)
- Sequence to unblock other work
- Reference: Role-based UI (high value) → Compliance (high value) → Real-time sync (medium value)

**Don't:** Let these slip into "someday." Lock them in the roadmap. Gate them with go/no-go criteria.

### For Fill-Ins (Low Value, Low Effort)
⚠️ **Decision: USE SPARINGLY**
- Assign only to junior engineers or sprint gaps
- Don't let them displace high-value work
- Good for onboarding; bad for strategy
- Reference: Bug fixes, UI polish (high volume, low impact)

**Don't:** Let the team rationalize fill-ins as "strategic." They're not. They're maintenance.

### For Time Sinkers (Low Value, High Effort)
❌ **Decision: KILL OR DEFER**
- Explicitly state: "Deferred to Q3" or "Rejected: ROI doesn't justify 8 weeks"
- Make the decision visible to stakeholders
- Revisit only if core initiative succeeds and you have spare capacity
- Reference: AI Predictive ETAs (6 weeks, 0% impact on Workflow Completion)

**Don't:** Let them linger in the backlog. Decide: defer (with revisit date) or kill (with rationale).

---

## Real-World Example: Why Time Sinkers Kill Momentum

**Spotify's AI Recommendation Engine (Early Days)**

**Setup:** Spotify invested 8 weeks in a "personalized recommendation algorithm" to suggest songs users hadn't heard.

**The Matrix Analysis:**
- **Value:** Algorithm was elegant, but adoption was 12% (most users just played their favorite playlists). Impact on "time-to-discovery" (their metric then) was +2%.
- **Effort:** 8 weeks of machine learning engineers, 4 weeks of infrastructure, 3 weeks of QA = 15 weeks total
- **Verdict:** HIGH EFFORT, LOW VALUE = **Time Sinker**

**What actually happened:** Spotify shipped it anyway because "it's cool" and "we invested in it" (sunk cost). The algorithm took up scarce ML engineering capacity for 4 months without moving core metrics. By the time they shipped, they'd missed two competitive cycles (Apple Music launched).

**The lesson:** When they finally pivoted to Quick Wins (search optimization, homepage curation, playlist ranking), Spotify's engagement jumped 40% in 6 weeks. The time-sinker had been a distraction.

**How to avoid this:** Use the matrix to say NO early. "AI recommendations are a time-sinker (8 weeks, +2% impact). We defer this until our core metric (time-to-discovery) hits our target. If we still have capacity Q3, we revisit."

---

## For Your Roadmap: Use the Matrix to Defend Your Prioritization

**When a stakeholder says:** "We should add personalized recommendations to our roadmap"

**You say:** 
> "Personalized recommendations are high effort (3–4 weeks), low value (+2% on Workflow Completion). They're a Time Sinker. We're deferring to Q2 and focusing on Quick Wins (one-tap marking, 1-2 weeks, +15% value) and Major Projects (role-based UI, +20% value). If you want to prioritize recommendations, we'd need to remove either Compliance Redesign or Real-time Sync. Which would you like to cut?"

**The matrix forces the trade-off conversation,** not a vague "we'll add it to the roadmap" that never happens.

---

## Checklist for Your Module 4 Roadmap

Before publishing, verify:

| Check | Status |
|---|---|
| ✅ Are all P0–P1 items in Quick Wins + Major Projects quadrants? | Should be: role-based UI + compliance redesign (high value) |
| ✅ Are all Time Sinkers explicitly deferred or killed with rationale? | Should be: AI ETAs, mobile rewrite, personalized recommendations |
| ✅ Does each item show its value lift (impact on Workflow Completion)? | Should show: P0 +20%, P1 +15%, P2 +10–15%, P3 +5% |
| ✅ Does each item show its effort estimate (weeks of engineering)? | Should show: P0 2–3 weeks, P1 2–3 weeks, P2 1–2 weeks, P3 2 weeks |
| ✅ Are you prepared to defend any item in a stakeholder conversation? | Should be ready to explain: "This is high value, low effort; ships first" or "This is low value, high effort; deferred to Q2" |

---

## Summary

✅ **Quick Wins:** High value, low effort → ship first (one-tap marking)  
✅ **Major Projects:** High value, high effort → sequence next (role-based UI, compliance)  
✅ **Fill-Ins:** Low value, low effort → use for spare capacity (bug fixes)  
✅ **Time Sinkers:** Low value, high effort → kill or defer with explicit rationale (AI ETAs, mobile rewrite)

---

*Reference: Product School Module 4 · Prioritization Matrix*

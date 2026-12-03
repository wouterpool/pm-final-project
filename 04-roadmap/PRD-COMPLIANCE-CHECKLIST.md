# Simplified PRD: One-Click Compliance Checklist

**Title:** One-Click Compliance Checklist  
**Author:** You / Product School PM  
**Status:** Draft  
**Target:** High-Fidelity Prototype (2-week sprint)  
**Version:** 1.0

---

## 1. THE BIG PICTURE

### Vision
Reduce coordinator compliance time from 14.6 minutes to <5 minutes by auto-populating forms with real-time sensor data, eliminating manual re-entry and keeping coordinators in-app instead of switching to WhatsApp.

### Press Release (Moment of Misery)

RouteLogic Velocity solves a critical bottleneck: compliance checks are killing coordinator productivity. Today, every delivery requires coordinators to manually verify vehicle condition, temperature, and package count—a 14.6-minute step that 69% of coordinators abandon, switching to WhatsApp to bypass the app entirely.

One-Click Compliance Checklist changes that. By automatically pre-filling compliance forms with real-time sensor data (temperature, vehicle diagnostics, delivery count), coordinators confirm in one tap instead of spending 14+ minutes manually re-entering data they already have. The result: compliance time drops to <5 minutes, coordinator workflow completion rises from 31% to >70%, and drivers see real reassignments in-app instead of text messages.

### Success Metrics

**Primary Metric (North Star):**
- Workflow Completion >80% (from 45% baseline post-role-based UI)
- Compliance time 14.6 min → <5 min
- Coordinator workflow completion 31% → >70%

**Guardrail Metric (Must Not Drop):**
- POD accuracy >99% (audit trail logging every submission)
- Crash rate <1%
- Enterprise features 100% available
- Sensor data reliability >95% (no dropped submissions due to connectivity)

---

## 2. THE DETAILS

### User Stories

**Story 1: Coordinator Receives Pre-Filled Form (Entry Point)**
```
As a Delivery Coordinator at a stop with poor signal,
I want to open the compliance form and see it already filled with vehicle 
  condition, temperature, and delivery count from real-time sensors,
so that I can confirm in 30 seconds instead of re-entering data manually 
  for 14 minutes.

Acceptance Criteria:
  ✓ Form loads within 3 seconds (even on 2G/3G connection)
  ✓ All sensor fields pre-filled with current values (temp, vehicle status, count)
  ✓ Coordinator sees timestamp of when sensor data was collected
  ✓ If sensor data is missing, form shows "Manual Entry Required" label (not blank)
  ✓ No form submission allowed until all required fields have data (pre-filled or manual)
```

**Story 2: Coordinator Confirms Compliance in One Tap (Core Action)**
```
As a Delivery Coordinator in the field,
I want to tap a single "Complete & Confirm" button after reviewing pre-filled data,
so that I can mark compliance done and move to the next delivery without friction.

Acceptance Criteria:
  ✓ One visible "Complete & Confirm" button on form (no multi-step review)
  ✓ Button is disabled if required fields are empty or manually edited to invalid values
  ✓ Upon tap, submission happens within 2 seconds (or queues if offline)
  ✓ Success confirmation appears immediately (green checkmark + "Compliance Complete")
  ✓ Next delivery loads automatically (no manual refresh needed)
  ✓ All submission data logged with coordinator ID, timestamp, and sensor values
```

**Story 3: Compliance Audit Trail Recorded (Safety)**
```
As a RouteLogic administrator or legal reviewer,
I want every compliance submission to be logged with coordinator ID, timestamp, 
  sensor values, and manual overrides,
so that I can prove compliance happened and detect fraud or errors post-delivery.

Acceptance Criteria:
  ✓ Every submission creates an immutable audit record (timestamp, coordinator ID, all field values)
  ✓ Manual overrides (coordinator changed a sensor value) are flagged in log
  ✓ Audit log is queryable by delivery ID, coordinator, date range, or status
  ✓ Legal/CS can export audit trail as PDF for customer or regulator review
  ✓ Crash/connectivity failures do NOT lose audit data (queued + synced)
```

---

### Screens to Build

**Screen 1: Compliance Entry Point (Before Form Opens)**
- Route display showing current stop number (e.g., "Stop 12 of 40")
- "Start Compliance Check" button (blue, centered)
- Status bar: "Waiting for sensor data…" or "Sensor data ready"
- Fallback: "No sensor connection – manual entry required" (if sensors offline)

UI Elements:
  - Header: "Compliance Verification"
  - Subheader: Stop address + vehicle ID
  - Loading spinner (if sensors loading)
  - Error state (if no data available)

---

**Screen 2: Pre-Filled Compliance Form (Core Feature)**
- **Vehicle Condition** (auto-populated from diagnostics): 
  - Dropdown showing "Green" / "Yellow" / "Red" (pre-selected based on sensor)
  - Coordinator can override manually if needed
  
- **Temperature** (auto-populated from climate sensor):
  - Display: "72°F ✓" with green checkmark if in range
  - Display: "78°F ⚠" with orange warning if out of range
  - Coordinator can confirm or manually adjust
  
- **Delivery Count** (auto-populated from manifest scan):
  - Display: "24 packages confirmed"
  - Coordinator can confirm or correct if count is wrong
  
- **Data Freshness Indicator**:
  - "Data as of 2 min ago" (shows coordinator when sensor data was last updated)
  - Refresh button if coordinator wants fresh data
  
- **Manual Override Note** (optional):
  - Text field: "Any issues with this stop? (optional)"
  - Used if coordinator is overriding sensor data
  
- **One-Tap Confirmation Button**:
  - Large blue button: "Complete & Confirm"
  - Disabled state (greyed out) if required fields invalid

UI Elements:
  - Form title: "Confirm Compliance"
  - 3–4 form fields (each with pre-filled value + override capability)
  - Timestamp indicator
  - Confirmation button (always visible at bottom)
  - Cancel/Back option (top left)

---

**Screen 3: Success Confirmation (Feedback)**
- Full-screen success state with green checkmark
- Message: "Compliance Complete ✓"
- Subtext: "Submission recorded. Moving to delivery."
- Auto-advance to next delivery after 2 seconds (or tap to skip)
- Submission timestamp logged to audit trail

UI Elements:
  - Large green checkmark (animated)
  - Completion message
  - Auto-advance timer ("Next delivery in 2…1…")
  - Option to view audit trail (link, for transparency)

---

### Functional Requirements (from MUST-HAVE)

**FR1: Pre-Filled Compliance Form**
- Sensor data (vehicle condition, temperature, delivery count) must auto-populate form fields within 3 seconds of form load
- If sensor data unavailable, form displays "Data not available – manual entry required" label
- Pre-filled data must include timestamp (e.g., "Data as of 1 min ago")

**FR2: One-Tap Submission**
- Form submission must occur with single "Complete & Confirm" button click
- Button must be disabled (greyed out) if any required field is empty or invalid
- Submission must complete within 2 seconds on normal network connection

**FR3: Real-Time Sensor Reliability**
- Sensor data pipeline must achieve 95%+ successful data fetch rate (measured per stop)
- If sensor fetch fails, form loads with "Manual Entry Required" label (not blank fields)
- Fallback: Coordinator can manually type values if sensors offline

**FR4: Compliance Audit Trail**
- Every form submission creates immutable log entry with: Coordinator ID, timestamp, all field values, any manual overrides
- Audit log must be queryable and exportable as PDF for regulatory review
- Failed submissions (network errors) must queue and retry (no loss of data)

**FR5: Mobile Responsiveness**
- Form must render correctly on phone (375px width), tablet (768px), and desktop (1920px)
- Touch targets (buttons) must be ≥44px height for mobile accessibility
- Submission button must remain visible even when keyboard is open (iOS/Android)

---

### Smart Behaviors (If/Then Logic)

| Situation | Trigger | Outcome |
|---|---|---|
| Coordinator opens compliance form | Form loads | Auto-fetch sensor data; display pre-filled values with green checkmarks if in range |
| Sensor data unavailable (offline/timeout) | Fetch fails after 3s | Display "Manual Entry Required" label; allow coordinator to type values manually |
| Coordinator manually edits a pre-filled field | Field value changes | Audit log flags this as "manual override"; confirmation button remains enabled |
| Coordinator taps "Complete & Confirm" with valid data | All required fields populated | Submit form; show success screen; advance to next delivery after 2s |
| Coordinator taps "Complete & Confirm" with missing data | Required field is empty | Button stays disabled; show inline error "Missing vehicle condition" |
| Network connectivity drops mid-submission | Submission fails | Queue submission locally; retry when connection restored; show "Syncing…" indicator |
| Temperature reading is out of safe range | Sensor data = temp >75°F | Pre-fill with orange warning "⚠ Out of range"; require coordinator confirmation before submit |
| Compliance submission completes | Audit trail logged | Record coordinator ID, timestamp, all values, and any manual overrides to immutable log |
| Coordinator clicks "Back" mid-form | Form is incomplete | Warn "Compliance not submitted – continue?" before allowing exit |

---

### Technical Constraints (What NOT to Build)

🚫 **No external regulatory APIs**
- Do NOT integrate with government compliance databases or external audit systems
- Audit trail is internal (RouteLogic database only)

🚫 **No login/re-auth per stop**
- Assume coordinator is already logged in for the day
- Do NOT require re-authentication for each compliance check

🚫 **No real-time push notifications to drivers yet**
- Driver notification (B6) is a separate feature shipping Weeks 3–6
- Compliance submission must just log the data; driver alert happens later

🚫 **No custom compliance templates per customer**
- Use RouteLogic's standard compliance checklist (vehicle, temp, count)
- Multi-template support is "Could Have" (Q2)

🚫 **No offline-first queue with sync retry (MVP)**
- Must-Have: If submission fails, show error and allow retry
- Should-Have (Weeks 3–6): Offline queue with auto-sync when back online

🚫 **No machine learning predictions**
- Do NOT use AI to predict compliance issues before submission
- Sensor data is displayed as-is; coordinator decides if override is needed

🚫 **React hook limits:**
- Use only useState, useEffect, useCallback
- No context, Redux, or state management library
- Keep component state flat and simple

---

## 3. THE LOGISTICS

### Features Out (Won't Have)

| Feature | Reason |
|---|---|
| Full compliance management system redesign | Out of scope. Optimizing existing system only. |
| Integration with external regulatory APIs (OSHA, DOT) | Not required for MVP. Pilot accounts don't demand it. |
| Compliance training modules | Deferred to B10 (In-App Coordinator Training), Weeks 7–12. |
| Native mobile app | Web + role-based UI sufficient for MVP. No app store builds. |
| Multi-language support | Pilot accounts are English-speaking. Post-pilot feature (Q2). |
| Voice-based compliance entry | Nice-to-have. Text is faster. Deferred to Could-Have. |
| Photo/video proof capture | Useful for disputes. Deferred to Should-Have (Weeks 3–6). |

---

### Edge Cases & Unhappy Paths

**Edge Case 1: Weak Signal Mid-Submission**
- **Situation:** Coordinator taps "Complete & Confirm"; network drops before submission completes
- **Unhappy Path:** Data is lost; coordinator must re-enter compliance manually
- **Solution:** Implement client-side submission queue; show "Syncing… please keep app open" (2-week MVP doesn't retry, but queues for future sync)
- **Safety Guard:** Log the attempt locally; retry when connection returns (should-have feature)

**Edge Case 2: Sensor Data is Stale (>5 min old)**
- **Situation:** Coordinator opens form; sensor data was last updated 10 minutes ago (old data)
- **Unhappy Path:** Coordinator confirms outdated data; compliance check is invalid
- **Solution:** Show timestamp "Data as of 10 min ago"; require coordinator to tap "Refresh Data" or confirm they accept old data
- **Safety Guard:** Audit trail flags age of sensor data; legal can query suspicious old submissions

**Edge Case 3: Coordinator Closes Browser Tab**
- **Situation:** Coordinator has form open, closes browser tab without submitting
- **Unhappy Path:** No compliance logged; delivery is marked but compliance is missing
- **Solution:** Browser "beforeunload" warning: "Compliance not submitted – close anyway?" (vanilla JS, no library)
- **Safety Guard:** Audit trail shows no submission for this stop; daily report will flag missing compliance

**Edge Case 4: Duplicate Submissions (Coordinator Taps Button Twice Fast)**
- **Situation:** Coordinator taps "Complete & Confirm" twice in rapid succession
- **Unhappy Path:** Two compliance records created for one stop; audit trail is duplicated
- **Solution:** Disable button immediately after first tap; show "Submitting…" state (no double-tap possible)
- **Safety Guard:** Audit log includes submission timestamp; duplicates within <5s are flagged for review

**Edge Case 5: All Sensor Data Missing**
- **Situation:** Vehicle diagnostics, temp sensor, and manifest scan all fail
- **Unhappy Path:** Coordinator sees blank form; WhatsApp workaround kicks in
- **Solution:** Form shows "No sensor data available. Manual entry required." Coordinator must manually type all three values before confirming.
- **Safety Guard:** Audit trail flags "manual entry only" submissions; CS monitors these for reliability issues

**Hallucination Guard (AI Safety):**
- Compliance form must NEVER auto-submit without explicit coordinator confirmation
- Pre-filled data must NEVER be treated as "complete" until coordinator taps the confirmation button
- Sensor data must NEVER override coordinator's manual decision (coordinator always has final say)
- Audit trail must NEVER be deleted or modified post-submission (immutable)

---

### Decision Log (Scope Protection)

**Decision 1: Pre-Filled Form vs. Fully Automated Compliance**
- **What:** Should compliance submission be one-tap (coordinator confirms pre-filled data) or fully automated (no coordinator action needed)?
- **Trade-off:** Fully automated = faster but risky (coordinator not legally accountable). One-tap = slower but legally defensible (coordinator confirms + audit trail shows human approval).
- **Decision:** **One-tap confirmation is required.** Coordinator must explicitly confirm compliance for legal liability. This is non-negotiable per guardrail (POD accuracy >99%, enterprise requirement).
- **Impact:** Compliance time 14.6 min → ~3–5 min (not instant), but stays accountable.

**Decision 2: Sensor Auto-Refresh vs. Manual Refresh**
- **What:** Should form auto-fetch fresh sensor data while coordinator is filling it out, or only on form load?
- **Trade-off:** Auto-refresh = accurate but may distract coordinator mid-confirmation. Manual refresh = coordinator controls refresh, but might use stale data.
- **Decision:** **Manual refresh only.** Coordinator taps "Refresh Data" button if they want fresh sensor values. Auto-refresh can cause confusion (data changing as they're confirming).
- **Impact:** Keeps form predictable; coordinator in control. Weak-signal areas won't suffer from repeated failed auto-fetches.

---

### Evals (Measurement Targets for Prototype)

**Eval 1: Form Completion Speed**
- **Metric:** Time-on-task for compliance check (from form load to successful submission)
- **Target:** <3 minutes avg (vs. current 14.6 min baseline)
- **Measurement:** Log form start time + submission time; aggregate across pilot accounts
- **Success Threshold:** 90% of compliance checks complete within 5 minutes

**Eval 2: Sensor Data Accuracy**
- **Metric:** Percentage of pre-filled fields that match coordinator's manual decision (if they had to re-enter)
- **Target:** >90% of sensor values are correct (don't require override)
- **Measurement:** Log pre-filled value + final submitted value; compare match rate
- **Success Threshold:** <10% manual override rate (indicates sensors are reliable)

**Eval 3: Workflow Completion Rate**
- **Metric:** End-to-end compliance + handoff completion within single app session
- **Target:** 65% of coordinators complete full workflow in-app (vs. 31% baseline)
- **Measurement:** Audit trail shows compliance logged + handoff sent to driver in same session
- **Success Threshold:** >65% workflow completion = feature is working (gating metric for go/no-go Week 2)

---

## Appendix: Pilot Success Criteria

**Week 1–2 Pilot Goals:**
- Compliance form loads in <3s (even on weak signal)
- Sensor data pre-fills 95%+ of forms
- Coordinator confirmation time <3 min avg
- Zero data loss (all submissions logged to audit trail)
- No crashes (crash rate <1%)

**Go/No-Go Gate (Week 2):**
- If compliance time achieves <5 min AND audit trail is complete AND crash rate <1%: **GO** to production pilot (3 accounts)
- If compliance time still >8 min OR sensor reliability <90% OR crashes observed: **PIVOT** (move "Real-Time Sensor Reliability" to should-have; ship manual override version)
- If audit trail is incomplete OR coordinator confusion/support tickets high: **NO-GO** (hold for fixes before shipping)

---

**Status:** Ready for high-fidelity prototype build.  
**Next Step:** Generate wireframes/mockups for the 3 screens. Begin sensor integration testing Week 1.

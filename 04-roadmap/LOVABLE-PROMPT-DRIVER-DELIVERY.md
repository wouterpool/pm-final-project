# Lovable Design Brief: RouteLogic Driver Delivery App

**Project:** RouteLogic Velocity — Driver Delivery Workflow  
**Objective:** Design a simplified, mobile-first driver app that reduces time-per-delivery-step from 45 seconds to <20 seconds  
**Persona:** Delivery driver (Alex, 32, 40 stops/day, needs fast, frictionless UX)  
**Target Platform:** iOS/Android, mobile-first design  
**Design System:** Clean, minimal, grey-to-black color scheme (no icons, no decorative elements)

---

## Core Problem Solved

Drivers currently spend **45 seconds per delivery** due to:
- Multiple taps to navigate between route view and delivery confirmation
- Unclear next-stop visibility
- Friction when skipping deliveries (redundant screens)

**Success metric:** Reduce to **<20 seconds per delivery step** while maintaining 98%+ accuracy in outcome capture.

---

## Screens to Build

### Screen 1: Route Overview

**Purpose:** Driver sees full day's route at a glance, with next stop prominently featured.

**Layout:**
- **Header (top 20% of screen):**
  - Page title: "Your Route Today"
  - Route stats: "12 / 40 completed" and current status ("On time" or "Late")
  - Font: Bold, easy to scan

- **Next Stop Card (prominent, centered, 50% of screen):**
  - Background: **Dark grey (#1a1a1a)** to visually separate from list
  - Displays:
    - Stop number and address (line 1: street; line 2: city, state ZIP)
    - Customer name
    - Number of packages
    - **Distance to stop** (in miles)
    - **Estimated Time of Arrival (ETA)** in HH:MM format
    - **On-time indicator:** Green/neutral if on schedule, Red if late
    - Special delivery instructions (if any): e.g., "Hand to customer only" or "Leave at front door"
  - Text color: White on dark background for high contrast
  - Font sizes: Address 18px, Customer 14px, Distance/ETA 16px bold

- **Action Buttons (bottom 20% of screen, sticky):**
  - Two large buttons side-by-side:
    - **"Confirm Delivery"** (black background, white text, 44px height minimum)
    - **"Skip / Cannot Deliver"** (light grey background, dark text, 44px height minimum)
  - Buttons must stay visible when scrolling through upcoming stops list
  - Tap area: Full width minus margins (16px on each side)

- **Upcoming Stops List (between header and buttons, scrollable):**
  - Show stops **after the next one** (stops 2–5, etc.)
  - Each stop item (compact):
    - Address (14px, one line with ellipsis if long)
    - Customer + packages (12px, grey)
    - Distance and ETA (12px, grey)
  - Visual separation: Light dividers between items
  - No interactions on these items (they're informational only; driver focuses on next stop)
  - Scroll behavior: User can preview upcoming stops but always returns focus to next stop

**Color scheme:**
- Next stop card: #1a1a1a (dark grey/black) with white text
- Upcoming stops: #f8f8f8 (light grey) background
- Text: #2c2c2c (dark grey) on light backgrounds
- Buttons: #1a1a1a (Confirm) and #f0f0f0 (Skip)
- ETA late indicator: Red (#d1434d)

**Interactions:**
- Tapping "Confirm Delivery" → goes to Screen 2 (Acknowledge Success/Failed)
- Tapping "Skip / Cannot Deliver" → shows modal with skip reasons (see Modal below)
- Scrolling upcoming stops list does **not** dismiss the next-stop card or buttons

---

### Screen 2: Acknowledge Delivery Outcome

**Purpose:** Driver captures delivery success or failure with categorical options.

**Layout:**
- **Header (top 15% of screen):**
  - Page title: "Complete Delivery"
  - Stop address (same address as Screen 1 next-stop card)
  - Customer name (14px, grey)

- **Delivery Instructions (if present, 20% of screen):**
  - Background: Light grey (#f8f8f8)
  - Text: Dark, left-aligned
  - Border-left: 3px solid black (#1a1a1a)
  - Example: "Leave at front door. Ring doorbell twice."
  - Font: 14px, line-height 1.6

- **Status Selection (40% of screen, centered):**
  - **Heading:** "How was this delivery?" or "Delivery Status" (16px, bold)
  - **Two-column grid of outcome buttons** (2 columns, 2 rows = 4 options visible at once):
    - **If Confirm was tapped (success path):**
      - "Handed to customer"
      - "Left at front door"
      - "Left at neighbor"
      - "Left at reception"
    - **If Skip was tapped (failure path):**
      - "Customer not home"
      - "Address incorrect"
      - "Package damaged"
      - "Customer refused"
      - "Access denied"
  - Each button:
    - Background: #f8f8f8 (light grey) by default
    - Border: 2px transparent
    - On selection: Black background (#1a1a1a), white text, 2px black border
    - Font: 12px, bold, uppercase, letter-spacing 0.5px
    - Padding: 16px
    - Border-radius: 2px (sharp corners)
  - Only **one option can be selected at a time**

- **Action Button (bottom 15% of screen, sticky):**
  - Single button: **"Complete & Next"** (or "Back to Route")
  - Background: Black (#1a1a1a), white text, 44px height
  - Only enabled when an outcome option is selected
  - Disabled state: 50% opacity
  - Tap: Saves outcome → returns to Screen 1 (Route Overview) with next stop auto-advanced
  - If no more stops → shows "Route Complete" screen (or returns to home)

**Interactions:**
- Tap any outcome option → it becomes selected (visual feedback: black background + white text)
- Tap again to deselect (optional; allow toggle)
- "Complete & Next" only works when an option is selected
- After tapping "Complete & Next" → auto-advance to next stop on Screen 1 (or show route-complete message if final stop)

---

### Screen 3: Modal — Skip Reason (triggered from Screen 1)

**Purpose:** Lightweight modal that appears when driver taps "Skip / Cannot Deliver" on Screen 1.

**Layout (bottom sheet modal, slides up from bottom):**
- **Header:** "Why are you skipping this delivery?" (16px, bold)
- **Reason options (vertical list):**
  - "Address not found"
  - "Customer not available"
  - "Traffic / Running late"
  - "Vehicle issue"
  - "Other"
- Each reason item:
  - Background: #f8f8f8, border: 2px transparent
  - On selection: #1a1a1a background, white text, 2px black border
  - Font: 14px, medium weight
  - Padding: 12px
  - Border-radius: 2px

- **Action buttons (at bottom of modal):**
  - Two buttons side-by-side:
    - **"Cancel"** (light grey, dark text, 44px height)
    - **"Skip & Move On"** (red #d1434d, white text, 44px height, only enabled when reason is selected)

**Behavior:**
- Modal appears as bottom sheet, can be dismissed by tapping "Cancel" or clicking outside modal
- When "Skip & Move On" is tapped:
  - Reason is logged (for coordinator visibility)
  - Driver is returned to Screen 1 (Route Overview)
  - Next stop card auto-advances to show the following delivery
  - Skipped stop remains in list (shown as completed or greyed out in upcoming stops)

---

### Screen 1b (Variant): Route Notifications Badge

**Location:** Top of Screen 1 (Route Overview), above the route stats

**When HQ updates a route (e.g., new stop added, stop removed, re-sequencing):**
- Show a **banner notification** at top (height: 48px, background: #333, text: white)
- Message: "📌 Route updated: New stop added" or "📌 Route changed: Resequenced"
- CTA button: "View Changes" (small, inline)
- Dismissible: X button on the right
- Alternative: Bell icon badge in header corner showing # of unread notifications

**Nice-to-have (not MVP):**
- Settings screen to toggle route notifications on/off
- Notification center to view history of route changes

---

## Design System & Specs

**Color Palette:**
- Primary dark: #1a1a1a (black for buttons, headers, prominent text)
- Secondary grey: #f8f8f8 (light backgrounds, cards)
- Neutral grey: #666 (secondary text)
- Text dark: #2c2c2c (body text)
- Accent (error/late): #d1434d (red for late ETA or failed outcomes)
- Borders: #ddd (light grey borders)

**Typography:**
- **Headings:** 20px, font-weight 700, color #1a1a1a
- **Subheadings:** 16px, font-weight 600, color #1a1a1a
- **Body:** 14px, font-weight 400, color #2c2c2c
- **Small text (labels):** 12px, font-weight 500, color #666
- **Button text:** 12px, font-weight 600, uppercase, letter-spacing 0.5px

**Spacing:**
- Margins: 16px (screen edges), 12px (between sections)
- Padding: 15px (cards, buttons), 12px (list items)

**Button Sizes:**
- Primary action buttons: 44px height (iOS standard), full width minus 32px margins
- Secondary buttons: 44px height
- Small buttons (modals): 40px height
- Border-radius: 2px (sharp, minimal design)

**Icons:** None. Use text-based labels only.

**Layout:** Mobile-first, single column, full viewport. No sidebars or complex grids.

---

## User Flows

### Happy Path: Confirm & Complete
1. Driver sees Route Overview with next stop card
2. Taps "Confirm Delivery"
3. Sees Screen 2 (Acknowledge Delivery Outcome)
4. Selects success outcome (e.g., "Handed to customer")
5. Taps "Complete & Next"
6. Auto-returns to Screen 1; next stop card now shows stop #2
7. **Repeat for each stop**

### Unhappy Path: Skip Delivery
1. Driver sees Route Overview
2. Taps "Skip / Cannot Deliver"
3. Modal appears with skip reasons
4. Selects reason (e.g., "Customer not available")
5. Taps "Skip & Move On"
6. Returns to Screen 1; next stop card auto-advances to skip the missing stop
7. Skipped stop appears in upcoming list as greyed-out or marked "Skipped"

### Notification: Route Changed
1. Driver is on Screen 1
2. HQ adds or resequences a stop
3. Banner notification appears at top: "📌 Route updated"
4. Driver can tap "View Changes" to see what changed, or dismiss
5. Screen 1 refreshes to reflect new route

---

## Acceptance Criteria

- [ ] Screen 1 (Route Overview) loads with next stop card prominently displayed, upcoming stops scrollable, buttons always visible
- [ ] Confirm button navigates to Screen 2 without page reload delay
- [ ] Screen 2 (Outcome Selection) displays 4 outcome options, only one selectable at a time
- [ ] "Complete & Next" button disabled until outcome is selected
- [ ] After completing delivery, Screen 1 auto-advances to next stop (no manual refresh needed)
- [ ] Skip flow: Modal appears, reason captured, driver returned to Screen 1 with next stop advanced
- [ ] All interactions (tap, scroll, modal dismiss) are smooth and <100ms latency on 4G
- [ ] Notification banner appears and dismisses cleanly
- [ ] No external icons; use text labels only
- [ ] Color scheme: Grey-to-black with minimal red accent for late/error states
- [ ] Mobile responsive: Works on iPhone 12 (390×844px) and Android (412×915px)

---

## Success Metrics (Validation Post-Launch)

- **Avg time per stop:** Currently 45s → Target <20s
- **Workflow completion rate:** Currently 45% → Target 70%+
- **Delivery outcome accuracy:** >98% (success vs. fail vs. skip captured correctly)
- **In-app usage retention:** >95% (drivers don't switch to WhatsApp workarounds)
- **User satisfaction:** NPS >40 among pilot drivers

---

## Notes for Design Team

- **Simplicity is key:** Every screen should take <20 seconds to complete
- **Large touch targets:** Buttons must be 44px tall minimum (iOS HIG standard)
- **High contrast:** Text must pass WCAG AA on mobile
- **No loading states:** Keep interactions instant; pre-load stop data in background
- **Error handling:** Show inline error messages (e.g., "Failed to save outcome. Try again?") without blocking flow
- **Offline resilience:** All interactions must work offline; sync when connectivity returns
- **Accessibility:** Support screen readers for outcome buttons; allow keyboard navigation

---

## Deliverables from Lovable

1. **Interactive prototype** with all 3 screens + modal
2. **High-fidelity mockups** (1x, 2x resolution exports for iOS/Android specs)
3. **Component library** (button states, card variants, modal)
4. **Responsive specs** for 390px (iPhone), 412px (Android), and tablet stretch (if applicable)
5. **Interaction documentation** (transitions, delays, error states)
6. **Figma hand-off file** with component styles, spacing grid, and typography specs

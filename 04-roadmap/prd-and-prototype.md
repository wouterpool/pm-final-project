# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **Velocity Driver Delivery Flow.** Each stop happens on one screen: the driver taps big one-tap compliance buttons (Scan · Photo · Safe drop), then one "Delivered" button, and the app moves straight to the next stop. Push alerts tell the driver within seconds when dispatch changes the route. Goal: driver workflow completion in-app goes from 45% to ≥70%, so drivers no longer drop off to WhatsApp after about 30 stops.
- **My finalized Must-Haves (after overriding the AI):**
  1. **A single stop card per stop.** Address, delivery note, and ETA on one screen, so the driver never navigates between screens to finish a stop.
  2. **Per-stop compliance as three big one-tap buttons** (Scan · Photo · Safe drop) on the stop card. "Delivered" stays disabled until all three are tapped, which protects the POD >99% guardrail.
  3. **One-tap "Delivered" that moves straight to the next stop**, with a target of under 20 s per stop (today about 45 s).
  4. **Two-tap "Can't deliver" with a reason**, so failed stops are logged in-app instead of texted to dispatch.
  5. **Route-update alerts.** A push notification plus an in-app banner within seconds of a dispatch change, with the new or moved stop highlighted in "Up next".
  6. **Driver-only view.** Scheduling and Reporting are hidden from drivers, but stay 100% available to admins.
  7. **Basic offline safety.** The route is cached on the phone, completions are saved locally and sync automatically on reconnect, and a status chip shows Online/Offline.
  8. **Measurement built in.** Time per stop, taps per stop, alert acknowledgement time, and in-app completion are logged per driver-shift, so we can run the A/B test.
- **What I demoted from Must → Should/Won't, and why:**
  - **Separate outcome-picker screen** (the AI draft had "Confirm → pick handed/left at door/neighbor → Complete & Next") moved to **Should**. It brought back a second screen and more taps, which is exactly what causes drop-off. The "Safe drop" check covers the audit need. Detailed outcome categories can come later as an optional long-press.
  - **Map view / split-view on the stop screen** moved to **Should**. It is heavy on weak signal and drivers already use their own navigation app. It doesn't move workflow completion.
  - **Sensor auto-filled compliance form** moved to **Next (coordinator side)**. It depends on sensor integration and serves the coordinator. For the driver, three one-tap buttons are faster and need no integration.
  - **Notification settings and alert history** moved to **Should**. That is nice for power users, but the Must is that the alert arrives and gets acknowledged.
  - **In-app chat with dispatch** and **AI ETA display** are **Won't**. Chat recreates WhatsApp inside the app without fixing the slow loop, and AI ETA has only 11% adoption with no effect on the primary metric.
- **One thing my PRD makes explicit that a vague brief would have missed:** **The compliance checks gate the "Delivered" button, and they are never auto-completed.** A vague brief like "make delivery faster" invites taking out or skipping compliance to hit the speed target. That would raise our metric and silently break the audit trail and the POD >99% guardrail. The PRD makes speed come from *fewer screens*, not from *fewer checks*. The experiment also tracks "per-stop compliance completion ≥ control" as a guardrail, so we can catch any gaming of the metric.
- **Where the prototype revealed a gap in my PRD logic (what I updated):**
  1. **Taps vs. screens.** Building the flow showed it is 4 taps per stop (3 checks plus Delivered), which is *more* taps than today's 3. The win is **one screen instead of 3, with no menu hunting**. I changed the success metric from "number of taps" to **time per stop (<20 s)** and added a live per-stop timer to the prototype to prove it.
  2. **Alerts need a "where".** In the first version, a banner said "Route updated", but the driver still had to work out what changed. I added a **NEW badge and a highlight on the inserted or moved stop**, and acknowledgement time as a metric (<2 min).
  3. **Offline completions were invisible.** Without a sync indicator, drivers would go back to texting "just to be sure". I added an **Online/Offline status chip, a counter for updates waiting to sync, and an "N updates synced" confirmation** on reconnect.
  4. **Where the compliance step lives.** My earlier compliance PRD put compliance on the coordinator's screen. The prototype showed the per-stop checks belong on the **driver's stop card**, where the delivery actually happens. The coordinator-side pre-fill moved to "Next".
- **My shareable prototype URL:** https://lovable.dev/projects/42695643-27b9-44e8-8919-2e41632034db. There is also a clickable HTML version in the repo, [DRIVER-VELOCITY-PROTOTYPE.html](DRIVER-VELOCITY-PROTOTYPE.html), with a [screenshot](driver-prototype-screenshot.png).

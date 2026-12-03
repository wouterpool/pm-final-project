# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** The **Delivery Driver** (frontline ops). They drive 40+ stops a day, often in weak-signal areas, log every stop in RouteLogic (including the per-stop compliance checks), and get route changes from dispatch during the day.
- **Goal, what is this user ultimately trying to achieve?:** Get through the whole route on time, recording each stop *in the app* fast and correctly. No calls to the office, no re-keying, no paper backup. In metric terms: **complete the full delivery workflow in-app**, from the first stop to the synced end of the shift.
- **Friction, the main barrier (moment of misery) stopping them:** A driver is at the doorstep in the rain with a package in one hand, and the app is slow. Marking a stop "delivered" takes **3 taps across 3 screens (~45 s per stop)**, and the compliance checks sit in separate menus. Route changes from dispatch arrive **8–15 minutes late with no alert**. After about 30 stops the driver **drops off**: they close RouteLogic and text dispatch instead. Only **~45% of driver workflows are completed in-app**.
- **External tools the user is forced to use:** A **WhatsApp group** with dispatch (described as "the real system"), **SMS/phone calls** to report deliveries and recover lost routes, a **paper manifest or morning screenshots** in case the app dies or goes offline, and **Google/Apple Maps** when the route optimizer ignores closures.
- **The process, the 3–5 manual steps they take:**
  1. **Before leaving the depot:** screenshot or print the route as a paper backup, because offline mode shows a blank route (BUG-2050).
  2. **At each stop:** tap through 3 screens to mark delivered and dig through menus for the compliance checks. On weak signal, retake the proof-of-delivery photo 3+ times because uploads fail silently (BUG-2061).
  3. **After about 30 stops:** stop using the app and text dispatch "done #31" instead. Dispatch re-keys this into the board later.
  4. **Mid-route reassignment:** hear about it on WhatsApp or by phone, because the in-app update arrives 8–15 min late with no push notification (BUG-2044). Re-plan manually in Maps.
  5. **End of shift:** call dispatch to reconcile which stops were actually logged. The board lags 20–60 min (BUG-2072).
- **Core frustration, where the process feels most "broken":** The **per-stop loop**: deliver, do the compliance checks, mark delivered, then move to the next stop. It happens 40+ times a day, so every extra second and screen compounds, and this is exactly where drivers drop off. Late reassignments make it worse: once WhatsApp carries the real route, the app is no longer the source of truth, and drivers stop bothering to finish the workflow in it.
- **The evidence, a quote or behavior from the research:**
  > *"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."* (UXR-01, Diego, driver)

  > *"I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."* (UXR-02, coordinator)

  Behavior: **5 of 7 drivers keep a paper manifest "just in case the app dies"**, and all 7 said *speed matters more than any new feature* (UXR-12). Quant: drivers rate Core Dispatch 4.3/5 but Scheduling 1.9 and Reporting 1.1. Manager-only features crowd the driver's screen (Snapshots 1 & 3).
- **Journey map, a shareable link or the map file you committed:** [driver-journey-map.html](https://github.com/wouterpool/pm-final-project/blob/main/02-discovery/driver-journey-map.html). The future-state driver journey has four stages: **Load & Go** (offline route), **Get Rerouted** (push alert in seconds), **Deliver in One Tap** (one screen per stop), and **Sync & Close** (offline queue syncs automatically). Narrative version: [06-Driver-Future-State-Journey.md](../_working-docs/06-Driver-Future-State-Journey.md).

## Competitive snapshot: the workaround is the competitor

| | WhatsApp + phone + paper (today's workaround) | Leaner "routing-only" competitor (being trialed by our largest account) | **RouteLogic Velocity (driver flow)** |
|---|---|---|---|
| **Speed per stop** | Fast to type, but dispatch has to re-key everything | Fast, single-purpose UI | **One screen per stop: tap the compliance checks, then one tap "Delivered" (target <20 s)** |
| **Route changes** | Instant, but outside the system of record | Real-time | **Push alert + in-app banner within seconds** |
| **Compliance & POD audit trail** | None. Compliance is lost | Basic | **Per-stop checks and POD logged with timestamp** |
| **Weak signal** | SMS works, but the paper manifest is the backup | Varies | **Cached route + offline queue that auto-syncs** |
| **Enterprise reporting** | None | Weak | **Kept for admins, hidden from the driver view** |

**Where the workaround breaks:** it wins on speed, but it breaks the single source of truth. Dispatch re-keys every stop, compliance isn't recorded, and the board is wrong for 20–60 min. Velocity has to be *faster than a text* at the doorstep to win the driver back.

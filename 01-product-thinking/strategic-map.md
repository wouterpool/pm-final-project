# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Context: RouteLogic Today

RouteLogic is a logistics platform used by regional delivery fleets. Over years of feature expansion, it has become an all-in-one suite: global shipping compliance, real-time dispatch, executive financial reporting, inventory management, and more. The C-suite values this power; the board approves of the breadth. But internal usage data shows a sharp decline among frontline fleet coordinators (the 95% who use the product daily for real-time dispatch). They experience it as an administrative burden that slows down their time-sensitive work. The largest enterprise customer is trialing a leaner competitor and may churn.

**The strategic crisis:** If we don't reclaim operational simplicity, we lose the enterprise account (revenue/NPS cascade) and cede the daily-user segment to purpose-built dispatch tools, fragmenting our market position.

**The moment of misery:** A dispatcher opening RouteLogic to coordinate a pick-up change encounters 8 navigation tiers, compliance dialogs, and financial reporting dashboards before reaching the dispatch board. Competitors do it in 2 clicks. Frustration drives workarounds (phone calls, duplicate tools).

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):**  
  **Executive Financial Reporting module.** It's powerful and enterprise-grade, but it's used by accounting teams 1–2 times per month. If we removed it today, 95% of daily users wouldn't notice. The board asks for it; no customer is threatening to churn because we lack it. It's baggage, not a 12-week priority—it's a reason to defer it in favor of Velocity.

- **Feature that looks "correct" but has zero strategic weight:**  
  **Multi-currency Compliance Automation.** It's technically correct (GDPR/tariff compliance is real), but internal data shows <2% of regional fleets operate cross-border enough to trigger it. It consumes cognitive load in the UI for almost everyone and solves a niche problem that could live in a buried settings page or a separate admin dashboard. It *feels* premium, but it's not moving the customer who's about to leave.

- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:**  
  **Step 1 baseline:** "Make the UI faster and prettier."  
  **V3:** "Separate the dispatcher experience from the admin experience—ship a Velocity-focused dispatch dashboard (embedded, embedded-first, or as a separate surface) that hides enterprise features behind progressive disclosure or a settings toggle, so the 95% see only the 5 things they use daily. Keep full functionality available; just move it out of the hot path."  
  **What changed:** Realizing that speed isn't just about performance—it's about *cognitive load* and *feature density*. Removing features is dangerous (enterprise customers revolt). Hiding them (via role-based UI, progressive disclosure, or modal workflows) lets us serve both segments simultaneously. That's a strategy, not a cosmetic fix.

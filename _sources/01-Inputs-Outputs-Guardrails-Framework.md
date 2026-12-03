# 🎯 Inputs, Outputs & Guardrails Framework

> **Instructor Note:** "If we remember 1 slide, it is this one."
>
> This is the foundational framework for thinking about metrics, KPIs, and what actually matters in a product strategy.

---

## The Framework

### **INPUT METRIC (Leading Indicator)**
**What you do — the things that cause the result**

- The things that cause the result
- You can move it directly, this week
- Often hard to find, and owned by the product and tech team

**Management Strategy:**
Give it an owner and a target, and review it weekly.

**Example:**
% of new users who complete setup in their first week

**Why it matters:**
You control these inputs. They're actionable this sprint. If you move an input, you should see output changes in weeks/months.

---

### **OUTPUT METRIC (Lagging Indicator)**
**What you get — the result the business cares about**

- The result the business cares about
- Many hands, many causes: you can't move it directly
- Often your KPIs or headline OKRs

**Measurement Strategy:**
Watch it: check that your inputs are working.

**Example:**
Retention, revenue, cost to serve

**Why it matters:**
Outputs are the proof that your inputs are working. They lag by weeks or months, so you need leading indicators to course-correct faster.

---

### **GUARDRAIL METRIC (Protection)**
**What must not get worse — the health of the product and business**

- The health of the product and business
- Push an input hard and something else can break
- No target to chase, just a line not to cross

**Protection Strategy:**
Know the moment it slips.

**Example:**
Error rate, support contacts, customer satisfaction

**Why it matters:**
You can't optimize for one thing at the cost of everything else. Guardrails prevent you from breaking the foundation while chasing growth.

---

## RouteLogic Velocity Application

### **INPUT METRICS (What We Control This Sprint)**
- **1-tap mark delivery** (from 3 taps)
- **Real-time sync latency** (<2 seconds for reassignments, not 8–15 min)
- **Offline route caching** (% of shifts that work offline)
- **Photo upload retry logic** (% of uploads that succeed on first attempt)

### **OUTPUT METRICS (What We're Chasing)**
- **Driver adoption** (daily active users)
- **Time-to-task** (seconds to mark delivered)
- **Churn prevention** (renewal of largest enterprise account)
- **Session duration** (minutes per shift in app)

### **GUARDRAIL METRICS (What Cannot Get Worse)**
- **App crash rate** (must stay <1%)
- **Data sync reliability** (must stay >99.5%)
- **Enterprise feature availability** (must stay 100% — can't remove for admins)
- **Proof-of-delivery accuracy** (must stay >99%)

---

## Key Insight

**Leading indicators are under your control.** If you nail your inputs this week, your outputs (and churn prevention) will follow in 4–12 weeks. But you need guardrails to make sure you're not trading one problem for another.

Don't chase outputs directly—they're lagging. Instead, own your inputs, watch your outputs, and protect your guardrails.

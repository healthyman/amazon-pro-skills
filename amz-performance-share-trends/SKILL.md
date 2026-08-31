---
name: "PPC Performance Share Trends"
description: "Compare weekly PPC performance against prior weeks to identify actionable trends, anomalies, and optimization opportunities. Isolate day-of-week patterns and spot 20%+ performance swings before they impact profit."
metadata:
  author: "Jay GPT Pro"
  version: "1.0"
  category: "PPC Optimization"
  tags: ["PPC", "trends", "anomalies", "performance-analysis"]
---

# PPC Performance Share Trends

Compare this week's PPC metrics against previous weeks to spot patterns, anomalies, and profit-killer anomalies.

## When to Use This

- You notice PPC profit swings week-to-week and need to know if it's a trend or noise.
- Monday's sales tanked. Is this seasonal or a red flag.
- Weekend performance is soft. Should you adjust bids.
- You want to double down on your best-performing days without over-reacting to noise.
- You're planning budget changes and need confidence that patterns will hold.

## The Share Trends Framework

The Share Trends model compares three sequential weeks across 7 KPIs:
1. **Sales (£)** - absolute revenue
2. **Spend (£)** - total ad cost
3. **Profit (£)** - gross profit before VAT
4. **ROI %** - return on ad spend percentage
5. **RPU (£)** - revenue per unit (signal of price/demand)
6. **Units** - volume of units sold
7. **CPA (£)** - cost per acquisition

For each KPI, you calculate: **(This Week - Last Week) / Last Week × 100%**

Anomalies are changes exceeding ±20% on profit or ROI, or ±15% on sales within a single day.

## Step-by-Step Process

### Step 1: Gather Your Data
Paste 3 weeks of daily PPC performance data into a table with these columns:
- Date and Day of Week
- Total Sales (£)
- Spend/Cost (£)
- Profit (£)
- ROI (%)
- RPU (£)
- Units Sold
- CPA (£)

If your dashboard doesn't break out "Profit," calculate it: **Profit = Sales - Spend**

### Step 2: Calculate Weekly Totals & Averages
For each week (Sun-Sat or Mon-Sun), sum:
- Total Sales
- Total Spend
- Total Profit
- Average ROI (mean of daily %)
- Average RPU
- Total Units
- Average CPA

Store these in a summary table so you can compare Week 1 ↔ Week 2 ↔ Week 3.

### Step 3: Identify Day-of-Week Patterns
Look at the same day across 3 weeks. For example:
- Monday (Week 1) vs Monday (Week 2) vs Monday (Week 3)
- Tuesday (Week 1) vs Tuesday (Week 2) vs Tuesday (Week 3)
- ... and so on.

Create a mini table for each day showing the trend.

### Step 4: Flag Anomalies
For each day in the current week, check:
- **Does profit change >20%** from the same day last week. If yes, mark 🚨.
- **Does sales change >15%** (up or down). If yes, mark ⚠️.
- **Does ROI swing >25 points** (e.g., 100% → 75%). If yes, mark ⚠️.
- **Is CPA creeping up >10% week-over-week.** If yes, mark 📈.

### Step 5: Classify Each Anomaly
For every flagged day, ask:
1. **Is it a one-off or a pattern.** Does it happen on the same day in Week 3 too.
2. **Is it market-wide or just me.** (Does competitor activity spike on that day. Are searches trending.)
3. **Is it within my control.** (Bid adjustments, budget caps, creative rotation, campaign pause.)

### Step 6: Calculate Confidence Score
A trend is reliable only if:
- It repeats in **2+ consecutive weeks** (high confidence).
- It aligns with **market events** (holidays, sales season, competitor activity).
- Your **spend is stable** across those weeks (not a budget cut masquerading as a trend).

One-week anomalies are **low confidence.** Don't reallocate budget on them.

### Step 7: Output Your Findings
Create a report with 3 sections:
1. **Weekly Summary** (total sales, spend, profit, ROI for each week).
2. **Day-of-Week Patterns** (which days are hot, which are cold).
3. **Actionable Recommendations** (which days get higher bids, which get paused, which need investigation).

---

## Example: Real Profit Flip

**Scenario:** Last week Monday was £1,439 profit. This week Monday is £479 profit. That's -66.7%. 🚨

| Metric | Last Monday | This Monday | Change |
|--------|------------|------------|--------|
| Sales | £2,739 | £1,757 | -35.9% |
| Spend | £1,301 | £1,277 | -1.8% |
| Profit | £1,439 | £479 | -66.7% 🚨 |
| ROI | 111% | 38% | -73 pts |

**Diagnosis:** Spend is nearly identical, but sales crashed. This suggests:
- Campaign was paused over the weekend.
- Competitor outbid you Monday morning.
- Inventory ran out; seller fulfilled only partial orders.
- Payment processing or delivery delays killed conversions.

**Next Step:** Check campaign logs, bid history, and inventory. This is not a market trend; it's a technical issue.

---

## Worked Example: 3-Week Amazon PPC Analysis

**Week 1 (Aug 17-23): Baseline**
- Total Sales: £21,110.94
- Total Spend: £9,312.78
- Total Profit: £11,798.16
- Avg ROI: 99%

**Week 2 (Aug 24-30): Current**
- Total Sales: £19,808.45 (-6.2%)
- Total Spend: £9,164.54 (-1.6%)
- Total Profit: £10,643.91 (-9.8%) ⚠️
- Avg ROI: 108% (+9 pts) ✓

**Day-of-Week Patterns:**

| Day | W1 Profit | W2 Profit | Change | Signal |
|-----|-----------|-----------|--------|--------|
| Mon | £1,439 | £479 | -66.7% | 🚨 CRASH |
| Tue | £1,170 | £1,825 | +55.9% | ✓ SURGE |
| Wed | £1,140 | £1,714 | +50.3% | ✓ SURGE |
| Thu | £2,092 | £1,620 | -22.5% | ⚠️ |
| Fri | £1,762 | £1,685 | -4.3% | ✓ Stable |
| Sat | £1,084 | £815 | -24.8% | ⚠️ |
| Sun | £743 | £896 | +20.6% | ✓ Recovery |

**Analysis:**
- Midweek (Tue-Wed) is now **your engine**: combined profit +£1,000 vs last week.
- Monday is **broken**: spend barely changed, profit collapsed. Technical issue, not market.
- Saturday is **weakening**: second straight week of profit loss. Weekend audience may be shifting.
- Sunday **recovered** despite lower sales—cost management working.

**Confidence Assessment:**
- **High Confidence Trend:** Midweek strength (Tue-Wed up 50%+).
- **High Confidence Issue:** Monday collapse (unprecedented, -67%).
- **Medium Confidence Concern:** Saturday decline (second week down, but smaller scale).
- **Low Confidence:** Single Sunday uptick—needs one more week to confirm.

**Recommendations:**
1. **Immediate:** Investigate Monday (technical audit of campaigns, bids, budget caps).
2. **This Week:** Increase Tue-Wed bids by 15-20%. Test rotating budget from Sat to Tue-Fri.
3. **Next Week:** Rerun this analysis to confirm patterns hold. Only reallocate budget if midweek strength repeats.

---

## Common Mistakes

1. **Ignoring Spend Changes**
   - "Last week I made more profit." Yes, because you spent 20% more. It's not a real trend.
   - Always compare **like-for-like spend.** If spend swings >10%, adjust your expectations.

2. **One-Week Noise as Destiny**
   - "Tuesday crushed it once. I'm shifting all Monday budget to Tuesday."
   - Wait for 2 weeks of Tuesday wins before moving budget.

3. **Confusing Percentage Gains with Profit**
   - "ROI jumped 15 points, so I'm doing better."
   - Wrong. You might have lower sales and lower spend, neutral profit. ROI % ≠ profit £.

4. **Forgetting External Factors**
   - "Saturday tanked." Was it your campaigns or did Amazon traffic drop across the category.
   - Check competitor activity, search volume trends, promotional calendars.

5. **No Baseline for Anomalies**
   - You don't know what's normal until you've seen 3+ weeks.
   - A 20% profit drop on one Tuesday doesn't mean Tuesdays are broken; it might be a one-off.

---

## Quality Self-Check

Before you act on a trend, verify:

- [ ] I have 3 consecutive weeks of clean data (no partial weeks).
- [ ] For each anomaly, I've ruled out spend changes as the cause.
- [ ] I've checked if the anomaly repeats in week 3 (is it a pattern or a fluke).
- [ ] I understand the business reason (e.g., Monday is soft because my supplier had weekend outages).
- [ ] My recommendation doesn't rely on a single data point (e.g., only ONE Tuesday was strong).
- [ ] I'm comparing stable spend scenarios (not comparing a £1,000 spend week to a £500 spend week).

---

## Output Template

Copy this and fill it in with your numbers:

```
WEEKLY SUMMARY
==============
Week [Date Range]: Sales £___, Spend £___, Profit £___, ROI ___%, Avg CPA £___
Week [Date Range]: Sales £___, Spend £___, Profit £___, ROI ___%, Avg CPA £___
Week [Date Range]: Sales £___, Spend £___, Profit £___, ROI ___%, Avg CPA £___

Change (Latest vs Previous): Profit ___%, ROI ___ pts

ANOMALIES DETECTED
==================
[Day of Week]: [Metric] changed [___]%. [Diagnosis].
[Day of Week]: [Metric] changed [___]%. [Diagnosis].

PATTERNS CONFIRMED
==================
[Pattern 1]: [Day] consistently [outperforms / underperforms] by ___%.
[Pattern 2]: [Metric] trending [up / down] across 3 weeks.

CONFIDENCE LEVEL
================
High: [which trends/issues I'm confident in]
Medium: [which trends/issues need one more week]
Low: [which are one-off noise]

RECOMMENDATIONS
================
1. [Action] on [day/metric] because [reason]. Expected impact: £___ profit.
2. [Action] on [day/metric] because [reason]. Expected impact: £___ profit.
3. Monitor [metric] next week for [threshold]. Re-check if [condition].
```

---

## Common Triggers for This Skill

"My PPC is all over the place." / "Why is Monday so soft." / "Should I pause weekends." / "I made less profit but higher ROI—what happened." / "Which days should I bid up." / "Is this a trend or am I overreacting."

---

**Built by Jay GPT Pro for Amazon sellers who trust data, not hunches.**

_Last updated: Aug 2026. See docs/DECISIONS.md for framework evolution._

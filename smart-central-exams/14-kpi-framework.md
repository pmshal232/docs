# 14. KPI Framework

## Overview

KPIs are organized across three dimensions: Business, Educational Outcomes, and Engagement. Each KPI has a definition, measurement method, target, and reporting cadence.

---

## 14.1 Business KPIs

### Monthly Recurring Revenue (MRR)
- **Definition:** Total predictable revenue from active subscriptions per month.
- **Formula:** `Σ (active_subscriptions × monthly_price)`
- **Year 1 Target:** SAR 172,000/month by Month 12.
- **Year 2 Target:** SAR 750,000/month.
- **Year 3 Target:** SAR 2.9M/month.
- **Reporting:** Weekly trend, monthly review.

---

### Annual Recurring Revenue (ARR)
- **Definition:** MRR × 12. Indicator of business scale and investor value.
- **Year 1 Target:** SAR 2M.
- **Year 2 Target:** SAR 9M.
- **Year 3 Target:** SAR 35M.

---

### Customer Acquisition Cost (CAC)
- **Definition:** Total sales and marketing spend / new paying customers acquired.
- **Target:** CAC < SAR 150 for individual plans; CAC < SAR 5,000 for school plans.
- **Channels tracked:** Paid social, WhatsApp referral, organic SEO, direct sales.
- **Blended CAC:** < SAR 200 in Year 1.

---

### Customer Lifetime Value (LTV)
- **Definition:** Average revenue per customer over their entire subscription lifecycle.
- **Formula:** `(Average MRR per customer) / Monthly Churn Rate`
- **Target:**
  - Student Plan: SAR 1,200 LTV (based on 2-year retention at SAR 49/month).
  - Family Plan: SAR 1,900 LTV.
  - School Plan: SAR 40,000+ LTV (3-year contract typical).
- **LTV:CAC Ratio Target:** > 5:1 for individual plans; > 8:1 for school plans.

---

### Churn Rate
- **Definition:** % of subscribers who cancel in a given month.
- **Formula:** `Canceled Subscriptions / Active Subscriptions at Start of Month`
- **Targets:**
  - Individual (Student/Family): < 5% monthly churn.
  - School: < 15% annual churn.
- **Churn cohort analysis:** Track churn by registration month, plan type, usage level.
- **Leading indicator:** Students who practice < 3x/week in Month 1 churn at 3× the rate.

---

### Free-to-Paid Conversion Rate
- **Definition:** % of Free plan users who upgrade to a paid plan within 30 days.
- **Target:** 8–12%.
- **Key conversion moments:** After first diagnostic, after first readiness score reveal, after week 2 session limit hit.

---

### Net Revenue Retention (NRR)
- **Definition:** Revenue retained from existing customers including upgrades, minus downgrades and churn.
- **Target:** > 110% (growth from existing customers outpaces churn).
- **Driver:** Family Plan upgrades from Student Plan; school plan expansions.

---

### Gross Margin
- **Definition:** Revenue minus direct costs (hosting, AI API costs, payment fees).
- **Cost structure:**
  - AI API: ~SAR 8–15/student/month at scale.
  - Hosting: ~SAR 3–5/student/month.
  - Payment fees: 2.5% of revenue (Moyasar).
- **Target Gross Margin:** > 70% at Year 2 scale.

---

### School Pipeline
- **Definition:** Total Annual Contract Value (ACV) of schools in sales pipeline.
- **Stage breakdown:**
  - Prospect → Demo Requested → Pilot → Active.
- **Target:** 20 schools in pipeline at all times from Month 6+.

---

## 14.2 Educational KPIs

### Readiness Score Improvement Rate
- **Definition:** Average weekly increase in Readiness Score for active students.
- **Target:** > 2% per week for students practicing ≥4 sessions/week.
- **Measurement:** Cohort analysis of students by registration week.
- **Benchmark:** Students on platform for 8 weeks should average 75%+ readiness vs. 52% baseline.

---

### Skill Mastery Growth Rate
- **Definition:** Average number of new skills mastered per student per week.
- **Target:** 0.5–1.5 skills mastered per week (for students at appropriate practice level).
- **Measurement:** Track `student_skill_mastery.tier` changes to 'mastered' over time.

---

### Average Score Improvement
- **Definition:** Difference in mock exam scores between a student's first and most recent mock exam.
- **Target:** 12+ percentage point improvement over 6 weeks.
- **Segmented by:** Subject, grade, starting score tier.

---

### Study Plan Adherence Rate
- **Definition:** % of study plan items completed on or before the scheduled date.
- **Target:** > 60%.
- **Importance:** Adherence is the strongest predictor of readiness score improvement.

---

### Prediction Accuracy (CERE Calibration)
- **Definition:** % variance between CERE-predicted Central Exam score and actual score reported.
- **Measurement:** Post-exam survey / school data collection.
- **Target:** Mean absolute error < 8 percentage points.
- **Action if >8%:** Recalibrate CERE weights, review mock exam difficulty calibration.

---

### Skill Remediation Rate
- **Definition:** % of students who move from Critical tier to Mastered tier on their top 3 weak skills within 6 weeks of starting.
- **Target:** > 40% within 6 weeks.
- **Proxy for:** Platform's core educational effectiveness.

---

### Exam Anxiety Reduction
- **Definition:** Self-reported confidence level before first mock exam vs. before Central Exam.
- **Measurement:** In-app pre-exam confidence survey (1–5 stars).
- **Target:** Average confidence increase of ≥ 1 star.

---

## 14.3 Engagement KPIs

### Daily Active Users (DAU)
- **Definition:** Unique users who complete at least one practice question per day.
- **Year 1 Target:** 3,000 DAU by Month 12.
- **Year 2 Target:** 15,000 DAU.
- **Year 3 Target:** 60,000 DAU.

---

### Weekly Active Users (WAU)
- **Definition:** Unique users with at least one session per week.
- **Target:** WAU / MAU ratio > 50% (indicates strong weekly habits).

---

### Monthly Active Users (MAU)
- **Definition:** Unique users with at least one login per month.
- **Year 1 Target:** 18,000 MAU.
- **Year 2 Target:** 80,000 MAU.
- **Relationship:** DAU/MAU ratio (stickiness) target > 20%.

---

### Stickiness (DAU/MAU)
- **Definition:** DAU divided by MAU. Measures how often monthly users engage daily.
- **Target:** > 20% (best-in-class EdTech platforms achieve 25–30%).
- **Duolingo benchmark:** ~25–30% DAU/MAU.

---

### Session Length
- **Definition:** Average duration of a practice session.
- **Target:** 18–25 minutes per session.
- **Alert:** < 10 minutes = too short (likely disengaged); > 45 minutes = possible friction.

---

### Sessions Per Active User Per Week
- **Definition:** Average number of sessions completed by WAU.
- **Target:** > 4 sessions per week per active user.
- **Best-in-class:** 6+ sessions/week indicates strong habit formation.

---

### Retention Rate
- **Definition:** % of new users who are still active after:
  - Day 1 (same-day return): Target > 50%.
  - Day 7: Target > 35%.
  - Day 30: Target > 25%.
  - Day 90: Target > 15%.
- **Reported as:** Cohort retention curves (same format as app store benchmarks).

---

### Streak Completion Rate
- **Definition:** % of students with an active streak who complete their daily challenge before midnight.
- **Target:** > 65% on weekdays; > 50% on weekends.
- **Optimization:** Push notification timing A/B test to find optimal reminder time.

---

### NPS (Net Promoter Score)
- **Definition:** Measured via in-app survey ("How likely are you to recommend this platform to another parent?"). Scale 0–10.
- **Target:** NPS > 50 (excellent).
- **Measured:** Quarterly, segmented by user type.
- **Action on low NPS:** Qualitative follow-up interviews, feature prioritization.

---

## 14.4 KPI Dashboard Structure

### Frequency of Review

| KPI Category | Review Cadence | Audience |
|-------------|---------------|---------|
| Business KPIs | Weekly | CEO, CTO, CMO |
| Revenue (MRR/ARR/Churn) | Weekly | CEO, CFO |
| Engagement KPIs | Daily | Product, Marketing |
| Educational KPIs | Monthly | Product, Education team |
| School-specific KPIs | Quarterly | Sales, Customer Success |
| Investor metrics | Monthly | Board, Investors |

### Leading vs. Lagging Indicators

| Leading Indicator | Lagging Indicator |
|------------------|------------------|
| DAU (predicts retention) | Monthly Churn |
| Session completion rate | Educational outcome improvement |
| Streak active rate | LTV |
| Week 1 sessions completed | 90-day retention |
| Free diagnostic completion | Free-to-paid conversion |

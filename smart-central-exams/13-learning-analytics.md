# 13. Learning Analytics System

## Overview

The Learning Analytics System transforms raw interaction data (question responses, session activity, time-on-task) into actionable insights for all stakeholders. Analytics are organized in three tiers: student-level, teacher-level (class), and school-level.

---

## 13.1 Student Analytics

### 13.1.1 Skill Mastery Dashboard

**Data Displayed:**
- Visual skill map: grid of all skills for the student's grade and subjects.
- Color coding: Red (Critical: 0–40%), Orange (Developing: 41–65%), Yellow (Near-Mastery: 66–79%), Green (Mastered: 80–100%).
- Click any skill → drilldown: mastery history chart, recent practice questions, specific mistakes.

**Underlying Calculation:**
- Bayesian Knowledge Tracing (BKT) runs after every question response:
  ```
  P(L_t) = P(L_{t-1} | correct) or P(L_{t-1} | incorrect)
  
  P(L_t | correct) = (P(L_{t-1}) × (1 - P(slip))) / 
                     (P(L_{t-1}) × (1 - P(slip)) + (1 - P(L_{t-1})) × P(guess))
  
  P(L_t | incorrect) = (P(L_{t-1}) × P(slip)) / 
                       (P(L_{t-1}) × P(slip) + (1 - P(L_{t-1})) × (1 - P(guess)))
  ```
- After BKT update, mastery score is normalized to 0–100 scale.
- Mastery tier is assigned from thresholds.

**Key Metrics:**
- Skills at Critical level (urgent attention needed)
- Skills at Near-Mastery (one push to green)
- Total Mastered skills
- Mastery velocity: skills mastered per week

---

### 13.1.2 Progress Trends

**Data Displayed:**
- Line chart: Readiness Score over the past 30/60/90 days.
- Subject-level progress lines (Math, Arabic, Science) overlaid.
- Milestone markers: first diagnostic, first mock exam, study plan start.

**Key Metrics:**
- Current Readiness Score vs. 30 days ago.
- Readiness Score trajectory: on track / ahead / behind plan.
- Days of consistent practice (streak history).
- Average session length trend.
- Questions answered per week (volume indicator).

**Predictive Analytics:**
- Based on current learning velocity, the platform projects the Readiness Score trajectory to exam day.
- Alert threshold: "At current pace, you will reach 68% by exam day — short of your 80% target. Increase daily practice to 35 minutes to close the gap."

---

### 13.1.3 Readiness Growth

**Data Displayed:**
- Waterfall chart showing what contributed to readiness score changes:
  - +3.2% from 5 practice sessions this week.
  - +1.8% from Math mock exam.
  - -0.5% from 3 days without practice (velocity decay).
  - Net change: +4.5% this week.
- Predicted exam score: current + confidence interval.
- Time-to-target calculator (interactive: drag the "daily study time" slider and see how it changes the predicted target date).

---

### 13.1.4 Practice Analysis

**Data Displayed:**
- Time spent per subject (pie chart).
- Questions answered per subject (bar chart).
- Accuracy rate per subject.
- Best and worst performance times of day (when is the student sharpest?).
- Session completion rate (% of started sessions fully completed).

---

## 13.2 Teacher Analytics (Class Level)

### 13.2.1 Class Performance Overview

**Data Displayed:**
- Average Readiness Score for the class.
- Distribution histogram of readiness scores (bell curve visualization).
- Students by tier: At Risk (<60%), On Track (60–79%), Ready (>80%).
- Class vs. school average comparison.
- Class vs. prior term comparison.

**Key Metrics:**
- Class Readiness Score (mean).
- Standard deviation (class consistency indicator — high deviation = wide spread).
- Percentage of students at risk.
- Weekly active usage rate.

---

### 13.2.2 Skill Gap Heatmap

**Data Displayed:**
- Matrix: Students (rows) × Skills (columns).
- Cell colors: mastery level of each student on each skill.
- Sort by: student name, student readiness score, skill.
- Filter by: subject, mastery tier.

**Use Cases:**
- Identify skills where the entire class is weak (entire column is red) → teaching priority.
- Identify students who are uniquely strong or weak across all skills.
- Compare two classes side-by-side.

**Example Insight:**
> "15 of 28 students have < 55% mastery in Long Division. This skill appears in 12% of the Math Central Exam. Recommend a focused lesson session before next week's mock exam."

---

### 13.2.3 Individual Student Monitoring

**Data Displayed (per student):**
- Readiness Score trend (last 4 weeks).
- Last session date and duration.
- Current streak.
- Top 3 weak skills.
- Completion rate for teacher-assigned exercises.
- Mock exam scores and trend.

**Intervention Indicators:**
- Red flag: no practice in >3 days.
- Orange flag: Readiness Score declining.
- Yellow flag: assignment completion < 50%.
- Blue flag: student has questions or errors on a specific skill cluster (needs in-class attention).

---

### 13.2.4 Assignment Analytics

**Data Displayed (per assignment):**
- Completion rate: X of Y students completed.
- Average score.
- Distribution of scores.
- Per-question error rate: which questions did most students get wrong?
- Time to complete (distribution).

**AI Insight After Assignment:**
> "Question 7 had an 84% error rate — this question on 'comparing fractions' may need re-teaching. Consider reviewing this concept in tomorrow's class."

---

## 13.3 School Analytics

### 13.3.1 School Readiness Index

**Definition:**
```
School Readiness Index = 
  Weighted average of all students' Readiness Scores
  Weight: number of subjects × grade importance
```

**Data Displayed:**
- School Readiness Index (0–100%).
- Monthly trend chart.
- Grade-level breakdown:
  - Grade 3: 71%
  - Grade 4: 75%
  - Grade 5: 68%
  - Grade 6: 79%
- Subject-level breakdown across the school.
- Active student rate (% of enrolled students who practiced this week).

---

### 13.3.2 Class Rankings

**Data Displayed:**
- Ranked table of all classes with:
  - Class name / teacher
  - Average readiness score
  - Trend (up/down vs. last month)
  - At-risk student count
  - Active usage rate
- Classes highlighted if below school average.

**Use for admin:** Identify which teachers/classes need support.
**Use for teachers:** Competitive motivation (class rankings visible to teachers).

---

### 13.3.3 Grade-Level Insights

**Data Displayed (per grade):**
- Grade readiness score.
- Subject breakdown within grade.
- Weakest skills across the grade.
- Inter-class comparison.
- Historical trend (this year vs. prior year).

**AI School Insight Example:**
> "Grade 5 has the lowest readiness score in the school (68%). The weakest subject is Arabic Language, with a grade-wide mastery of 57% in Reading Comprehension. Two of three Grade 5 classes are below 65% on this skill. Recommend a school-wide Arabic reading intervention for Grade 5."

---

### 13.3.4 Teacher Performance Analytics

**Data Displayed (per teacher):**
- Class readiness score and trend.
- Student engagement rate (% active weekly).
- Assignment frequency and completion rates.
- Student improvement over the term.

**Important:** These metrics are for school admin use only, displayed with context and caveats (class size, student starting points, etc.). Teacher scores are not publicly ranked.

---

### 13.3.5 At-Risk Analysis

**Data Displayed:**
- Total students at risk (Readiness Score < 60%).
- At-risk students by grade.
- At-risk students who have NOT been assigned targeted practice.
- Projected at-risk count at exam day (based on current trends).
- Students whose Readiness Score is declining (negative velocity).

**Priority Intervention List:**
| Student Name | Grade | Class | Readiness | Risk Factors | Recommended Action |
|-------------|-------|-------|-----------|-------------|-------------------|
| محمد الشمري | 5 | 5A | 42% | No practice 7 days, 3 critical skill gaps | Urgent: contact parent + assign daily practice |
| سارة البقمي | 4 | 4B | 55% | Declining trend, low mock score | High: teacher check-in + targeted skill drill |

---

## 13.4 Analytics Data Pipeline

```
User Interaction (question answer, session complete)
         ↓
Event captured (NestJS event emitter)
         ↓
Async queue (BullMQ)
         ↓
Processors:
  ├── BKT Model Update → student_skill_mastery
  ├── CERE Score Recalculation → readiness_scores
  ├── Spaced Repetition Update → study_plan_items
  ├── Gamification Award → student_xp, student_badges
  ├── Leaderboard Update → Redis sorted set
  └── Analytics Event → PostHog (anonymized)
         ↓
Scheduled Jobs (nightly):
  ├── Weekly report generation → S3
  ├── At-risk detection → notifications queue
  ├── Study plan rebalancing → study_plan_items
  └── Materialized view refresh → PostgreSQL
```

---

## 13.5 Analytics KPIs Tracked

### Learning Effectiveness Metrics
| KPI | Definition | Target |
|-----|-----------|--------|
| Skill Mastery Rate | % of students who master each skill | > 70% of enrolled students per skill |
| Readiness Score Improvement | Average weekly readiness score increase | > 2% per week for active students |
| Prediction Accuracy | % variance between predicted and actual Central Exam score | < 8% variance |
| Study Plan Adherence | % of plan items completed on schedule | > 60% |

### Engagement Metrics
| KPI | Definition | Target |
|-----|-----------|--------|
| Daily Active Rate | % of enrolled students who practice daily | > 40% |
| Session Completion Rate | % of started sessions fully completed | > 80% |
| Streak Average | Average student streak length | > 7 days |
| Mistake Review Rate | % of students who review their mistakes | > 50% |

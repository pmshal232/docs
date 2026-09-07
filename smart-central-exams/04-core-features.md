# 4. Core Platform Features

---

## 4.1 Student Features

### 4.1.1 Diagnostic Exams
- **Entry Diagnostic:** 45-minute baseline exam administered at registration and at the start of each term.
- **Mini Diagnostics:** 10-minute targeted assessments after completing a study topic.
- **Format:** Multiple choice, drag-and-drop matching, fill-in-the-blank.
- **Adaptive Logic:** IRT-based adaptive sequencing adjusts difficulty in real-time.
- **Output:** Skill map with mastery levels, study plan seed data.
- **Retake Policy:** Full diagnostic available once per term; mini diagnostics available anytime.

---

### 4.1.2 Central Exam Practice
- **Question Bank:** 15,000+ questions mapped to Saudi MoE Central Exam formats.
- **Practice Modes:**
  - Skill-Specific Practice (focus on one skill at a time).
  - Mixed Practice (random selection from weak skills).
  - Subject Practice (full subject session, exam format).
- **Question Types:** MCQ, fill-in-blank, matching, short-answer (auto-graded where applicable).
- **Hints System:** 3-tier hint system (nudge → concept reminder → step-by-step solution).
- **Immediate Feedback:** After each question, the correct answer and explanation are shown.
- **Bookmarking:** Students can bookmark difficult questions for later review.

---

### 4.1.3 Full Mock Exams
- **Exam Library:** 12+ full-length Central Exam simulations per grade level per subject.
- **Realistic Format:** Matches actual exam timing, question count, and format distribution.
- **Proctoring Simulation:** Countdown timer, no navigating away, optional camera mode.
- **Post-Exam Report:** Full answer sheet review, AI explanations, predicted score, readiness impact.
- **Schedule Integration:** Mock exams appear in the student's study plan at recommended intervals.

---

### 4.1.4 Instant Results
- Scores displayed immediately upon session completion.
- Per-question breakdown: correct/incorrect, time spent, difficulty level.
- Skill-level impact: "This session improved your Fractions mastery from 62% to 71%."
- Readiness Score update: "Your Central Exam Readiness Score increased from 74% to 77%."
- Celebration animation and XP reward on session completion.

---

### 4.1.5 Answer Review
- Full annotated answer sheet for every completed exam or practice session.
- AI-generated explanation for every incorrect answer.
- "Why was I wrong?" button generates step-by-step correction.
- "Show me a similar question" generates a fresh problem targeting the same skill.
- Notes field for students to write their own understanding.
- All reviewed questions added to the Mistake Notebook.

---

### 4.1.6 AI Tutor
- **Interface:** Chat-based, Arabic-language AI assistant embedded in every practice session.
- **Capabilities:**
  - Explain any question or concept in simple, age-appropriate language.
  - Generate step-by-step walkthroughs.
  - Create similar practice questions on demand.
  - Summarize a concept in a 60-second micro-lesson.
  - Answer "why is this important?" to motivate studying.
- **Limits:** AI Tutor activated after a student attempts a question twice (to prevent shortcutting).
- **Personalization:** AI Tutor references the student's own mistake history to contextualize explanations.

---

### 4.1.7 Mistake Notebook
- Automatic collection of all incorrectly answered questions.
- Organized by subject, skill, and date.
- Each entry shows: original question, student's answer, correct answer, AI explanation.
- "Re-practice" button re-serves similar questions until the skill is mastered.
- Mistake trends: "You have made 12 errors on long division in the last 2 weeks."
- Weekly Mistake Digest notification.
- Print-to-PDF for offline review.

---

### 4.1.8 Weak Skills Training
- Automatically populated from the Weakness Detection Engine.
- Dedicated training modules for each weak skill:
  - Concept introduction (video or animated explainer).
  - Guided example with AI narration.
  - Practice problems starting at foundational level.
  - Progressive difficulty as mastery improves.
- "Skill Mastered!" celebration when score exceeds 80%.
- Prerequisite learning: if a weak skill has an unresolved prerequisite gap, the platform surfaces the prerequisite first.

---

### 4.1.9 Adaptive Learning
- Every practice session dynamically adjusts:
  - Question difficulty based on recent performance.
  - Skill focus based on latest mastery scores.
  - Session length recommendation based on engagement patterns.
- Optimal Challenge Zone targeting: questions served at difficulty level where the student answers correctly ~70% of the time (highest learning efficiency).
- Long-term spaced repetition: previously mastered skills resurface at calculated intervals to prevent forgetting.

---

### 4.1.10 Daily Practice
- "Daily Challenge" — 15-question curated session designed by the AI.
- Streak mechanic: complete your daily challenge every day to maintain your streak.
- Daily challenges auto-adjust to available study time (5-min, 15-min, 30-min modes).
- Reminders via push notification and WhatsApp at student-preferred time.
- Weekend bonus challenges with double XP.

---

### 4.1.11 Achievement System
| Achievement | Trigger | Reward |
|-------------|---------|--------|
| First Steps | Complete first diagnostic | 50 XP + Bronze Badge |
| Skill Slayer | Master a weak skill | 100 XP + Skill Badge |
| Perfect Day | 100% daily challenge | 75 XP + Star |
| Mock Master | Complete first mock exam | 150 XP + Exam Badge |
| Week Warrior | 7-day streak | 200 XP + Streak Badge |
| Top of Class | Rank #1 in class leaderboard | 300 XP + Crown Badge |
| Exam Ready | Readiness Score > 85% | 500 XP + Readiness Certificate |
| Perfect Score | 100% on any exam | 500 XP + Gold Star |

---

### 4.1.12 Study Streaks
- Daily streak counter visible on dashboard.
- Grace Period: one streak freeze per week (prevents break on sick/travel days).
- Streak milestones: 7 days, 30 days, 60 days, 100 days.
- Visual streak flame animation on dashboard.
- Parent notification when streak is at risk (after 18:00 if not yet practiced).
- Class streak leaderboard: whose class has the most combined streak days.

---

### 4.1.13 Performance Dashboard
- **Central Exam Readiness Score™** — large, prominent display (e.g., "82% Ready").
- **Predicted Score** — "Based on your practice, you are predicted to score 88/100 on Math."
- **Study Plan Progress** — % of today's plan completed.
- **Skill Map** — visual grid of all skills colored by mastery level.
- **Weekly Progress Chart** — line chart of readiness score over time.
- **Next Recommended Activity** — one-click action to the highest-priority task.
- **Upcoming Events** — next scheduled mock exam, days until Central Exam.

---

## 4.2 Parent Features

### 4.2.1 Child Progress Dashboard
- Simplified, jargon-free overview of child's readiness.
- Central Exam Readiness Score displayed prominently.
- Last 7 days: sessions completed, time spent, skills improved.
- Current weak skills: plain-language list ("Needs work on: Multiplication, Reading Comprehension").
- Comparison to grade-level average (anonymized).

---

### 4.2.2 Weekly Reports
- Automated report delivered every Sunday morning (email + in-app).
- Contents:
  - Readiness Score change (up/down + delta).
  - Skills improved this week.
  - Skills still needing attention.
  - Sessions completed vs. plan.
  - AI advisor recommendation for the coming week.
  - Motivational note based on student's effort.
- Arabic and English language options.

---

### 4.2.3 Readiness Monitoring
- Live readiness score with trend indicator (↑↓ vs. last week).
- Readiness trajectory chart: "At current pace, your child will reach 85% readiness by [date]."
- Time-to-target calculator: "Your child needs 14 more days of consistent practice to reach their goal."
- Subject-level readiness: Math 82%, Arabic 71%, Science 68%.

---

### 4.2.4 Performance Alerts
Push notification + WhatsApp alert triggers:
- Streak at risk (child hasn't practiced by 18:00).
- Readiness Score drops by >5% (indicates skills regressing).
- Mock exam completed (results available).
- New weak skill detected.
- Goal milestone reached (celebration alert).
- Exam date approaching (<14 days).

---

### 4.2.5 Multi-Child Support
- Family Plan supports up to 4 children on one account.
- Child switcher in top navigation.
- Consolidated Family Report showing all children's readiness scores side by side.
- Individual study plans per child.
- Separate push notifications per child.

---

## 4.3 Teacher Features

### 4.3.1 Classroom Dashboard
- Overview of all students in the class with current readiness scores.
- Class average readiness score vs. school/national average.
- Last 7 days: class activity rate, sessions completed.
- Top 5 struggling students highlighted.
- Top 5 highest performers highlighted.
- Upcoming mock exam schedule.

---

### 4.3.2 Student Monitoring
- Individual student drilldown:
  - Readiness score history.
  - Skill mastery map.
  - Session activity log.
  - Mistake patterns.
  - Assignment completion rate.
- Comparison view: place any two students side-by-side.
- Export student report to PDF for parent meetings.

---

### 4.3.3 Assignment Creation
- Teacher can create custom practice assignments:
  - Select specific skills to target.
  - Set question count and difficulty range.
  - Set due date and time limit.
  - Add personal instructions.
- Assignment distributed to entire class or selected students.
- Real-time completion tracking.
- Auto-graded results available after deadline.

---

### 4.3.4 Skill Analytics
- **Class Skill Heatmap:** Table of all students (rows) × all skills (columns), colored by mastery.
  - Green: mastered, Yellow: developing, Red: weak.
  - Identifies class-wide weak spots vs. individual student gaps.
- **Skill Distribution:** For any skill, histogram of student mastery scores.
- **Progress Trends:** Class average mastery per skill over the past 4 weeks.

---

### 4.3.5 Intervention Recommendations
- AI-generated list of recommended actions:
  - "7 students in your class have critical gaps in Long Division. Recommend a 30-minute targeted lesson."
  - "Ahmed has not practiced in 5 days. Consider a check-in."
  - "Class average on Science is declining. Consider assigning the Ecosystems module."
- One-click action to create assignment, send reminder, or schedule mock exam.

---

## 4.4 School Features

### 4.4.1 School Performance Dashboard
- School-wide Central Exam Readiness Index (aggregate readiness across all students).
- Grade-level breakdown: Grade 3, 4, 5, 6 readiness scores.
- Subject-level breakdown: Math, Arabic, Science, Social Studies.
- Month-over-month readiness trend.
- Active students / total enrolled ratio.

---

### 4.4.2 Class Comparisons
- Table of all classes with readiness scores, ranked.
- Identify highest and lowest performing classes.
- Drill down to class-level skill gaps.
- Compare current term vs. prior term.

---

### 4.4.3 Teacher Analytics
- Per-teacher: class readiness score, student engagement rate, assignment completion rate.
- Teacher effectiveness correlation: classes with higher teacher assignment activity → higher readiness scores.
- Teacher activity feed: last 10 assignments created, last student interaction.

---

### 4.4.4 Readiness Reports
- Scheduled monthly PDF report covering:
  - School readiness index.
  - Class-level rankings.
  - Top 10 at-risk students needing intervention.
  - Skill areas with school-wide gaps.
  - Recommended school-level interventions.
- Ad-hoc report generation for board presentations.

---

### 4.4.5 School-wide Insights
- "Which skills are weakest across our school?"
- "How does our school compare to similar schools?" (anonymized benchmarking).
- "Which grade level needs the most support this term?"
- Predictive alert: "Based on current readiness trends, 23% of Grade 5 students are at risk of failing the Central Exam."
- Integration with school information system (SIS) for roster sync.

---

## 4.5 Admin Features (Platform Administration)

### 4.5.1 Question Bank Management
- CRUD for questions, options, explanations, AI hints.
- Tag management: subject, grade, chapter, skill, difficulty, source.
- Bulk import via CSV/Excel.
- Question quality scoring: flag questions with unusually high/low error rates.
- Version control: track changes to questions over time.
- Curriculum alignment verification tool.

---

### 4.5.2 Content Moderation
- Review queue for user-reported questions.
- Teacher-submitted custom questions (pending admin approval).
- AI content review: flag questions with unclear language, formatting errors, or curriculum misalignment.
- Audit log of all content changes.

---

### 4.5.3 User Management
- Full CRUD for all user types (students, parents, teachers, admins).
- Bulk user creation via CSV import.
- Role assignment and permission management.
- Account suspension / deactivation.
- Data export (GDPR/PDPL compliance).
- Impersonation for support purposes (with audit trail).

---

### 4.5.4 Subscription Management
- View all active subscriptions with status, plan, and renewal date.
- Manual subscription override (comps, refunds, extensions).
- Coupon and discount code management.
- Revenue dashboard: MRR, ARR, churn, LTV.
- Invoicing and receipts.
- Moyasar/Stripe webhook management.

---

### 4.5.5 Reporting
- Platform-wide KPI dashboard.
- Cohort retention analysis.
- Usage heatmaps (peak usage times).
- Geographic distribution of users.
- Exam performance correlation studies.
- Export to CSV, PDF, PowerBI connector.

---

### 4.5.6 Analytics
- PostHog event tracking integration.
- Funnel analysis: registration → diagnostic → practice → subscription.
- Feature adoption rates.
- A/B test management.
- Error monitoring integration (Sentry).

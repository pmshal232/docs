# 15. MVP Roadmap

## MVP Philosophy

The MVP validates one core hypothesis: **Students who use CERE-powered diagnostic + adaptive practice improve their Central Exam readiness scores significantly faster than students using traditional study methods.**

To validate this, the MVP needs only:
1. A working diagnostic exam.
2. Adaptive practice sessions.
3. A visible Readiness Score.
4. A basic study plan.

Everything else is enhancement. The MVP is designed to be testable with real Saudi elementary students within 30 days of development start.

---

## Phase 1: Core MVP (Days 1–30)

### Goal
Launch a functional web app that allows a student to take a diagnostic exam, see their Readiness Score, and practice targeted skills.

### Must-Have Features

#### Week 1: Foundation
- [ ] Authentication (phone + OTP via WhatsApp/SMS)
- [ ] Student registration flow (name, grade, school, exam date)
- [ ] Basic PostgreSQL schema (users, students, questions, skills, attempts)
- [ ] Question bank setup: load 500 Math + Arabic questions for Grade 5 (manually curated)
- [ ] Admin portal: basic question management (add/edit/activate)

#### Week 2: Diagnostic
- [ ] Diagnostic exam engine (serve questions, record answers, calculate scores)
- [ ] Fixed diagnostic (30 questions, not yet adaptive — adaptive in Phase 2)
- [ ] Basic skill scoring: calculate mastery % per skill from diagnostic results
- [ ] First Readiness Score calculation (simplified: average of skill scores weighted by exam weight)
- [ ] Results screen: show Readiness Score + skill breakdown

#### Week 3: Practice
- [ ] Skill-specific practice sessions (10 questions from the question bank, by skill)
- [ ] Mixed practice sessions (random selection from weak skills)
- [ ] Answer review: show correct answer + explanation after each question
- [ ] Session results: XP earned, skills updated
- [ ] Mistake tracking: save incorrect answers to mistake log

#### Week 4: Dashboard + Study Plan
- [ ] Student dashboard:
  - Readiness Score (prominent)
  - Top 3 weak skills with "Practice Now" buttons
  - Last session summary
  - Streak counter
- [ ] Basic study plan: generate 5-item daily plan based on weakest skills
- [ ] Parent view: read-only Readiness Score + last session info (shared via link)
- [ ] First mock exam: 1 full Math mock exam (30 questions, timed)
- [ ] QA, bug fixes, UI polish

### Phase 1 Technical Stack
- **Frontend:** Next.js + Tailwind CSS + Zustand.
- **Backend:** NestJS + Prisma + PostgreSQL.
- **Auth:** JWT + Twilio (SMS OTP) or WhatsApp Business API.
- **Hosting:** Single AWS EC2 instance (Docker Compose, not yet Kubernetes).
- **No AI yet** — explanations are manually written by the content team.

### Phase 1 Success Metrics
- 50 beta students complete a diagnostic.
- Average session length > 15 minutes.
- > 60% of students return within 48 hours.
- No critical bugs in production.

---

## Phase 2: Analytics & Intelligence (Days 31–60)

### Goal
Replace rule-based scoring with real adaptive algorithms and launch the parent portal properly.

### Features Added

#### BKT-Based Skill Mastery
- Implement Bayesian Knowledge Tracing for each skill.
- Replace simple average with BKT-based mastery scores.
- Skill mastery tier assignment (Critical / Developing / Near-Mastery / Mastered).

#### Adaptive Question Serving
- Implement IRT-based difficulty calibration.
- Questions served at the appropriate difficulty for each student's current ability.
- Question selection algorithm: optimize for highest information gain.

#### Readiness Score v2 (CERE)
- Multi-component weighted formula (as per Section 5).
- Daily score recalculation via background job.
- Score history tracked (enables trend charts).

#### Parent Portal (Full)
- Parent registration + child linking.
- Parent dashboard with child's Readiness Score, skill summary.
- Weekly report generation (automated, Sunday delivery via email).
- Parent alert system (streak at risk, score drop, mock exam completed).

#### Analytics Dashboard (Student)
- Readiness Score history chart.
- Skill mastery progress chart.
- Practice volume and consistency metrics.

#### Spaced Repetition
- Implement SM-2 algorithm for question scheduling.
- "Next Review" date calculated per question per student.

### Phase 2 Technical Additions
- BullMQ + Redis for background jobs.
- Nightly batch jobs (report generation, score recalculation).
- Email delivery (SendGrid integration).
- WhatsApp notification integration (Twilio WhatsApp or official Business API).

### Phase 2 Success Metrics
- Readiness Score prediction accuracy: < 15% variance vs. simulated exam scores (validated against beta students' own self-graded practice).
- Parent email open rate > 40%.
- Week-over-week readiness improvement for active users (avg. +3%).

---

## Phase 3: Study Plans & Gamification (Days 61–90)

### Goal
Make the study experience sticky through personalized plans and gamification mechanics.

### Features Added

#### Personalized Study Plan
- Full study plan generation engine.
- Calendar view with scheduled activities.
- Daily "Today's Focus" widget on dashboard.
- Plan auto-adjustment when student deviates.

#### Mock Exam Library
- 5 full mock exams per grade per subject (Math + Arabic).
- Realistic timing and format.
- Post-exam full analysis report.
- AI-generated exam report (first AI integration).

#### Gamification System
- XP points system (full table as per Section 7).
- Badges (first 20 core badges).
- Streak mechanics with freeze.
- Weekly class leaderboard (for students in a class).
- Level system (10 levels).

#### Daily Challenge
- Auto-generated 15-question daily challenge.
- Daily challenge history.
- Double XP weekends.

#### Mistake Notebook (Full)
- Full mistake collection and categorization.
- "Re-practice similar" button.
- Mistake trend analysis.

### Phase 3 Success Metrics
- Daily Challenge completion rate > 40% of active users.
- Average streak length > 5 days for active users.
- Students with study plan active show 2× higher readiness improvement vs. without.

---

## Phase 4: AI Layer (Days 91–120)

### Goal
Integrate OpenAI to enable the AI Tutor, AI Teacher Assistant, and AI Parent Advisor.

### Features Added

#### AI Student Coach
- "Why was I wrong?" button on every incorrect answer.
- "Explain this concept" micro-lesson generator.
- "Give me a similar question" AI question generator.
- Chat interface (basic, question-answer format).

#### AI Teacher Assistant
- Class performance summary (AI narrative, weekly).
- At-risk student detection with AI intervention suggestions.
- AI worksheet generator (PDF output).

#### AI Parent Advisor
- AI-generated weekly summary (replaces manual template).
- Personalized home study suggestions.
- Risk alert messaging generated by AI.

#### AI Infrastructure
- OpenAI API integration with rate limiting and cost controls.
- Explanation caching (Redis, by question ID).
- Content safety filter (education-specific).
- AI usage tracking and cost dashboard.

### Phase 4 Budget Estimate
- OpenAI API cost at 5,000 students: ~SAR 8,000–12,000/month.
- Cached explanations reduce costs ~40%.
- Free-plan users: limited to 5 AI interactions/month.

### Phase 4 Success Metrics
- AI Tutor used in > 30% of practice sessions.
- Parent satisfaction score on AI reports > 4/5.
- Teacher AI worksheet generated at least once by > 50% of teachers.

---

## Phase 5: School Management (Days 121–150)

### Goal
Enable school-wide deployment and unlock the school subscription tier.

### Features Added

#### Teacher Portal (Full)
- Class dashboard.
- Full student monitoring.
- Assignment creation and tracking.
- Skill heatmap.

#### School Admin Portal
- School Performance Dashboard.
- Class comparison analytics.
- Teacher management.
- Student roster management (CSV import).
- School Readiness Index.
- Monthly school report (PDF).

#### School Onboarding Flow
- Guided setup: school profile → add teachers → import students → assign classes.
- Teacher onboarding email + tutorial.
- Dedicated onboarding session scheduling.

#### SIS Integration (Basic)
- CSV import/export for student roster.
- API webhook for roster sync (school-specific).

### Phase 5 Sales Enablement
- School demo environment (pre-loaded with sample data).
- School pricing page + contract workflow.
- Customer Success playbook for school onboarding.

### Phase 5 Success Metrics
- 5 pilot schools onboarded.
- > 70% teacher activation rate within 1 week.
- School Readiness Index tracking functional.

---

## Development Timeline Summary

| Phase | Duration | Focus | Key Deliverable |
|-------|----------|-------|----------------|
| 1 | Days 1–30 | Core MVP | Working diagnostic + practice + readiness score |
| 2 | Days 31–60 | Analytics | Adaptive algorithms + parent portal |
| 3 | Days 61–90 | Engagement | Study plans + gamification |
| 4 | Days 91–120 | AI | AI tutor + AI teacher + AI parent advisor |
| 5 | Days 121–150 | Schools | Full school management platform |

---

## Team Required for MVP

| Role | Count | Phase |
|------|-------|-------|
| Full-Stack Developer (Next.js + NestJS) | 2 | All |
| Backend Developer (algorithms, ML) | 1 | 1–5 |
| UI/UX Designer | 1 | 1–5 |
| Content Creator (Arabic, educational) | 1 | 1–3 |
| QA Engineer | 1 | 1–5 |
| Product Manager | 1 | All |
| Educational Consultant (Saudi curriculum) | Part-time | 1–3 |

**Team Size:** 7–8 people for MVP phases 1–5.
**Estimated MVP Budget:** SAR 600,000–900,000 (5 months, including infrastructure, AI API costs, content creation).

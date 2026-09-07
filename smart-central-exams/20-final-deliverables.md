# 20. Final Deliverables

---

## 20.1 Full Product Requirements Document (PRD)

### Product: Smart Central Exams Platform
**Version:** 1.0 | **Status:** Investment-Ready Blueprint

#### P0 Requirements (Must-Have for MVP)
| ID | Requirement | Acceptance Criteria |
|----|------------|-------------------|
| P0-01 | Student diagnostic exam | Student can complete a 30-question diagnostic and receive skill mastery results within 5 seconds of submission |
| P0-02 | Readiness Score calculation | CERE calculates and displays a 0-100% readiness score after every session |
| P0-03 | Adaptive practice session | System serves questions at appropriate difficulty based on current skill mastery |
| P0-04 | Skill mastery tracking | BKT model updates mastery scores after every question response |
| P0-05 | Student dashboard | Dashboard displays Readiness Score, weak skills, streak, and recommended next action |
| P0-06 | Mock exam | Student can complete a full timed mock exam and receive score + detailed review |
| P0-07 | Parent view | Parent can view child's Readiness Score and top weak skills |
| P0-08 | Mistake notebook | All incorrect answers saved and accessible for review |
| P0-09 | Authentication | Phone + OTP authentication with JWT session management |
| P0-10 | Study plan | System generates a prioritized weekly study plan |

#### P1 Requirements (Critical for Growth)
| ID | Requirement | Acceptance Criteria |
|----|------------|-------------------|
| P1-01 | AI Tutor | AI explains mistakes in Arabic within 3 seconds |
| P1-02 | Full gamification | XP, badges, streaks, leaderboards all functional |
| P1-03 | Parent portal | Full parent dashboard with weekly AI-generated reports |
| P1-04 | Teacher portal | Class dashboard, skill heatmap, assignment creation |
| P1-05 | School portal | School Readiness Index, class rankings, monthly reports |
| P1-06 | Subscription management | Moyasar payment integration with all 6 plan tiers |
| P1-07 | Multi-grade content | Grade 4, 5, and 6 content across Math, Arabic, Science, Social Studies |

#### P2 Requirements (Enhancement)
| ID | Requirement | Acceptance Criteria |
|----|------------|-------------------|
| P2-01 | AI question generation | AI generates valid practice questions on demand |
| P2-02 | AI worksheet generator | Teacher can generate printable worksheet PDF in <60 seconds |
| P2-03 | Central Exam Countdown | Special 30-day countdown campaign mode activates before exam |
| P2-04 | School competition | School-wide competition events can be created and tracked |
| P2-05 | SIS integration | Schools can import student rosters via API or CSV |
| P2-06 | Voice AI Coach | Arabic text-to-speech for AI Coach responses |

---

## 20.2 Product Vision Statement

**One-Line Vision:**
> Every Saudi elementary student enters their Central Exam knowing exactly what they've mastered, exactly where their gaps are, and exactly how ready they are — and every parent, teacher, and school knows too.

**Expanded Vision:**
Smart Central Exams Platform will become the essential infrastructure for Saudi elementary exam preparation — the way that every child's learning gap is identified, addressed, and resolved before it becomes a failing grade. By combining the intelligence of AI with the depth of Saudi curriculum expertise, we will democratize access to world-class exam preparation for every family in the Kingdom, regardless of their location, income, or access to private tutors.

---

## 20.3 User Stories

### Student User Stories
```
As a student, I want to...
- Take a diagnostic exam so that I know which skills I need to improve.
- See my Readiness Score after every practice session so I can track my progress.
- Practice the specific skills I'm weakest in so I can improve efficiently.
- Get an explanation when I get a question wrong so I understand my mistake.
- Complete a full mock exam so I can experience the real exam format.
- See how I rank in my class leaderboard so I can stay motivated.
- Maintain a daily streak so I feel accomplished and consistent.
- Earn badges when I master a skill so I feel recognized for my progress.
- See a study plan that tells me what to practice each day so I don't study randomly.
- Get AI explanations in Arabic so I can understand in my native language.
```

### Parent User Stories
```
As a parent, I want to...
- See my child's Readiness Score so I know how prepared they are.
- Receive a weekly report so I can track progress without checking the app daily.
- Get an alert when my child hasn't practiced so I can encourage them.
- See which specific skills my child is weak in so I can support them at home.
- Receive a notification when my child earns a badge so I can celebrate with them.
- Manage multiple children's accounts so I can monitor all my kids in one place.
- Understand the AI recommendations in plain language so I don't need to be an expert.
- Download a progress report for the parent-teacher meeting so I can have an informed conversation.
```

### Teacher User Stories
```
As a teacher, I want to...
- See all my students' readiness scores in one view so I know who needs attention.
- Identify which skills my class is weakest in so I can plan my teaching accordingly.
- Create a practice assignment for specific students so I can differentiate instruction.
- Receive an AI summary of my class performance so I don't spend hours analyzing data.
- Generate a practice worksheet in minutes so I don't waste time creating resources.
- Get alerted when a student is at risk so I can intervene early.
- See each student's skill mastery map so I can have informed conversations with parents.
- Track assignment completion so I know who needs a follow-up.
```

### School Admin User Stories
```
As a school administrator, I want to...
- See the School Readiness Index so I know how prepared my school is overall.
- Compare class performance so I can identify which teachers need support.
- Generate a monthly school report so I can present to school leadership.
- See which grade levels are most at risk so I can allocate resources.
- Manage teacher accounts and class assignments so I can maintain organizational structure.
- See how our school compares to the national average so I can benchmark our performance.
- Get early warning alerts about at-risk students so I can intervene before the exam.
```

---

## 20.4 Feature Specifications Summary

See Sections 4 (Core Features) and 5 (CERE Engine) for full feature specifications.

### Feature Priority Matrix
| Feature | Business Value | Dev Effort | Priority |
|---------|---------------|-----------|---------|
| Diagnostic Exam | Critical | Medium | P0 |
| CERE Readiness Score | Critical | High | P0 |
| Adaptive Practice | High | High | P0 |
| Mistake Notebook | High | Low | P0 |
| Study Plan | High | Medium | P0 |
| Mock Exams | High | Medium | P0 |
| Gamification (XP/Badges/Streaks) | High | Medium | P1 |
| AI Tutor | High | High | P1 |
| Parent Portal | High | Medium | P1 |
| Teacher Portal | High | High | P1 |
| School Dashboard | Medium | High | P1 |
| AI Worksheet Generator | Medium | Medium | P2 |
| School Competitions | Medium | Medium | P2 |
| Voice AI Coach | Low | High | P3 |

---

## 20.5 Database Schema

See Section 11 for the complete production-grade database schema including all 20+ tables, indexes, and scalability considerations.

**Core Tables:** users, student_profiles, parent_profiles, teacher_profiles, schools, classes, subjects, grades, skills, skill_prerequisites, questions, question_options, exams, exam_questions, exam_attempts, attempt_answers, student_skill_mastery, readiness_scores, study_plans, study_plan_items, recommendations, ai_insights, badges, student_badges, student_xp, subscriptions, payments, notifications, audit_logs.

---

## 20.6 ERD Summary

```
users (1) ──── (1) student_profiles ──── (*) student_skill_mastery ──── (1) skills
                         │                          │
                         │── (*) exam_attempts ──── (*) attempt_answers
                         │
                         │── (*) study_plan_items ──── (*) skills
                         │
                         │── (*) readiness_scores
                         │── (*) student_badges ──── (1) badges
                         └── (*) student_xp

users (1) ──── (1) parent_profiles ──── (*) parent_student_links ──── (1) student_profiles
users (1) ──── (1) teacher_profiles ──── (*) classes ──── (*) class_students
                                                    └──── (*) teacher_assignments
schools (1) ──── (*) classes
schools (1) ──── (1) subscriptions ──── (*) payments
```

---

## 20.7 Technical Architecture Summary

See Section 12 for the complete enterprise-grade architecture.

**Stack:**
- Frontend: Next.js 15 + TypeScript + Tailwind CSS
- Backend: NestJS + Prisma + PostgreSQL
- Cache: Redis (ElastiCache)
- Queue: BullMQ
- AI: OpenAI GPT-4o
- Auth: JWT + WhatsApp OTP
- Payments: Moyasar (Saudi) + Stripe (international)
- Analytics: PostHog
- Infra: Docker + Kubernetes (EKS) + Cloudflare CDN
- Storage: S3-compatible (media, reports, worksheets)
- Monitoring: Sentry + Datadog + PostHog

---

## 20.8 API Structure

### RESTful API Endpoints (v1)

```
Authentication
  POST /api/v1/auth/register
  POST /api/v1/auth/login
  POST /api/v1/auth/otp/send
  POST /api/v1/auth/otp/verify
  POST /api/v1/auth/refresh
  POST /api/v1/auth/logout

Students
  GET    /api/v1/students/:id
  PUT    /api/v1/students/:id
  GET    /api/v1/students/:id/readiness-score
  GET    /api/v1/students/:id/skill-mastery
  GET    /api/v1/students/:id/study-plan
  GET    /api/v1/students/:id/achievements
  GET    /api/v1/students/:id/mistake-notebook
  GET    /api/v1/students/:id/recommendations

Exams
  GET    /api/v1/exams (list available exams)
  GET    /api/v1/exams/:id
  POST   /api/v1/exams/:id/attempts (start attempt)
  PUT    /api/v1/exams/attempts/:attemptId/answers (submit answer)
  POST   /api/v1/exams/attempts/:attemptId/complete
  GET    /api/v1/exams/attempts/:attemptId/results

Practice
  POST   /api/v1/practice/sessions (create session)
  GET    /api/v1/practice/sessions/:id/next-question
  POST   /api/v1/practice/sessions/:id/answers
  POST   /api/v1/practice/sessions/:id/complete

AI
  POST   /api/v1/ai/explain-mistake
  POST   /api/v1/ai/generate-question
  POST   /api/v1/ai/explain-concept
  GET    /api/v1/ai/teacher/class-summary/:classId
  GET    /api/v1/ai/parent/weekly-summary/:studentId

Analytics
  GET    /api/v1/analytics/student/:id/progress
  GET    /api/v1/analytics/class/:id/heatmap
  GET    /api/v1/analytics/school/:id/readiness-index

Schools
  POST   /api/v1/schools
  GET    /api/v1/schools/:id/dashboard
  GET    /api/v1/schools/:id/classes
  GET    /api/v1/schools/:id/reports/monthly

Subscriptions
  POST   /api/v1/subscriptions/checkout
  GET    /api/v1/subscriptions/current
  POST   /api/v1/subscriptions/cancel
  POST   /api/v1/subscriptions/webhooks/moyasar
```

---

## 20.9 AI Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    AI Architecture                       │
│                                                         │
│  AI Request → Safety Filter → Cache Check               │
│                                        │ Cache Miss      │
│                                        ▼                │
│                               OpenAI GPT-4o API         │
│                                        │                │
│                               Response Validation       │
│                               (Math Checker + Safety)   │
│                                        │                │
│                               Cache Save (Redis)        │
│                                        │                │
│                               Response to User          │
│                                                         │
│  Scheduled AI Jobs (BullMQ):                            │
│  - Weekly parent summaries (Sunday 05:00)               │
│  - Weekly teacher summaries (Sunday 06:00)              │
│  - At-risk student detection (daily 07:00)              │
│  - Study plan rebalancing (nightly 02:00)               │
│                                                         │
│  ML Models (Custom, Python):                            │
│  - BKT Skill Mastery Model                             │
│  - IRT Difficulty Calibration                          │
│  - CERE Readiness Score Engine                         │
│  - Spaced Repetition Scheduler                         │
└─────────────────────────────────────────────────────────┘
```

---

## 20.10 SaaS Pricing Model Summary

| Plan | Monthly Price | Annual Price | Target |
|------|-------------|-------------|--------|
| Free | SAR 0 | — | All students (acquisition) |
| Student | SAR 49 | SAR 399 | Individual students |
| Family | SAR 79 | SAR 699 | Families with 2–4 children |
| Teacher | SAR 99 | SAR 899 | Individual teachers |
| School | SAR 8,000–40,000/yr | — | Schools by enrollment |
| District | Custom | — | Districts + education groups |

See Section 9 for complete pricing details and upgrade incentives.

---

## 20.11 UX Structure Summary

**Design Language:**
- Arabic RTL first (all screens designed for right-to-left reading).
- Color system: Deep Blue (trust/education) + Amber (achievement/energy) + Green (success/mastery).
- Typography: Noto Naskh Arabic (readability) for body; Poppins Arabic for headings.
- Tone: Warm, encouraging, never shame-based.

**Key UX Principles:**
1. Readiness Score always visible (anchors every session to the goal).
2. One recommended action per session (reduces decision fatigue).
3. Progress visible in every screen (mastery bars, streak flame, XP).
4. Celebration moments designed for genuine delight (skill mastered, badge earned, goal reached).
5. Parent-friendly language: plain Arabic, no educational jargon.
6. Accessibility: large tap targets (mobile), high contrast, screen reader support.

---

## 20.12 MVP Plan Summary

| Phase | Weeks | Deliverable |
|-------|-------|------------|
| Phase 1: Core | 1–4 | Diagnostic + Practice + Readiness Score + Dashboard |
| Phase 2: Analytics | 5–8 | BKT Engine + Parent Portal + Weekly Reports |
| Phase 3: Engagement | 9–12 | Study Plans + Gamification + Mock Exams |
| Phase 4: AI | 13–17 | AI Tutor + AI Teacher + AI Parent Advisor |
| Phase 5: Schools | 18–22 | School Portal + Teacher Portal + Billing |

---

## 20.13 Go-To-Market Strategy Summary

**Phase 1 (Months 1–3):** Teacher acquisition → 50 teachers → 1,500 student beta users.
**Phase 2 (Months 4–6):** Parent acquisition via WhatsApp + social media → 5,000 registered students.
**Phase 3 (Months 7–12):** School deals → 10 schools → 5,000 school-attributed students.
**Steady State:** Referral flywheel + SEO + school partnerships driving organic growth.

See Section 16 for full marketing strategy.

---

## 20.14 Financial Model Assumptions

| Assumption | Value |
|-----------|-------|
| Free-to-paid conversion (30 days) | 8% |
| Monthly churn (individual) | 5% |
| Annual churn (schools) | 12% |
| Average revenue per user (ARPU) | SAR 58/month |
| AI API cost per active student | SAR 10/month |
| Hosting cost per active student | SAR 4/month |
| Payment processing fee | 2.5% |
| Marketing CAC (individual) | SAR 150 |
| Sales CAC (school) | SAR 3,000 |
| School average ACV | SAR 18,000 |
| Gross margin target | 72% |
| Payback period | 3 months (individual); 5 months (school) |
| Team growth (Year 1 → Year 2) | 8 → 20 people |
| Runway needed (seed) | SAR 3M (18 months) |

---

## 20.15 Investor Pitch Summary

### The Opportunity
- **5+ million** Saudi elementary students prepare for Central Exams annually.
- **Zero** AI-powered, exam-specific, Arabic-language preparation platforms exist at scale.
- Saudi Vision 2030 education digitization creates a **regulatory tailwind**.
- Saudi family spending on education is **among the highest globally** (parents pay for quality).

### The Solution
Smart Central Exams Platform is the only platform that:
1. **Knows exactly** what each student needs to study (diagnostic intelligence).
2. **Predicts** how they will perform on the real Central Exam (CERE Engine™).
3. **Adapts** every session to maximize learning efficiency (AI + BKT).
4. **Connects** students, parents, teachers, and schools in one ecosystem.

### Traction & Milestones
*(To be updated with real numbers at pitch time)*
- Target Day 90: 500 registered, 50 paying.
- Target Month 6: 3,000 registered, 300 paying, 5 schools.
- Target Month 12: 15,000 registered, 2,000 paying, 15 schools.

### Financial Highlights
| Metric | Year 1 | Year 2 | Year 3 |
|--------|--------|--------|--------|
| ARR | SAR 2M | SAR 9M | SAR 35M |
| MRR | SAR 170K | SAR 750K | SAR 2.9M |
| Paying users | 2,500 | 12,000 | 45,000 |
| Schools | 15 | 75 | 250 |
| Gross Margin | 60% | 70% | 75% |

### The Ask
- **Seed Round:** SAR 3M (USD 800K)
- **Use of Funds:**
  - 50% Product & Engineering (team + infrastructure)
  - 25% Content creation (question bank, curriculum alignment)
  - 15% Marketing (teacher + school acquisition)
  - 10% Operations (legal, admin, customer success)
- **Runway:** 18 months to Series A milestones.

### Team
- CEO/Co-founder: Vision, Saudi education market expertise, school partnerships.
- CTO/Co-founder: System architecture, AI/ML, platform engineering.
- CPO/Co-founder: Product design, UX, EdTech product experience.

### Why Now
1. Saudi Vision 2030 mandate for education digitization.
2. Ministry of Education digital transformation (Madrasati, digital assessments).
3. Post-COVID acceleration of EdTech acceptance in Saudi families.
4. OpenAI GPT-4o Arabic capabilities now world-class — enabling high-quality Arabic AI tutoring.
5. First-mover advantage in Central Exam-specific AI preparation.

---

*End of Smart Central Exams Platform Blueprint — Version 1.0*

*This document is confidential and intended for founders, investors, and product team members only.*

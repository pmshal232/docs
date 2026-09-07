# 19. 90-Day Execution Plan

## Principles

- **Bias toward shipping:** A working feature in front of real students beats a perfect feature that doesn't exist.
- **Validation before build:** Every major feature starts with a hypothesis and ends with a measurement.
- **Weekly review:** The team reviews progress every Sunday and adjusts the following week's plan.
- **Parallel tracks:** Product + Design + Content + QA run concurrently, not sequentially.

---

## Team Structure (Day 1)

| Role | Person | Primary Responsibility |
|------|--------|----------------------|
| Product Manager | [PM] | Sprint planning, roadmap, stakeholder communication |
| Full-Stack Dev 1 | [Dev1] | Frontend (Next.js + UI) |
| Full-Stack Dev 2 | [Dev2] | Backend (NestJS + APIs) |
| Backend Dev (Algorithms) | [Dev3] | BKT model, CERE engine, adaptive algorithms |
| UI/UX Designer | [Designer] | Design system, screen design, UX flows |
| Content Creator | [Content] | Arabic question writing, skill tagging, review |
| QA Engineer | [QA] | Test plans, manual testing, bug reporting |
| Educational Consultant | [EduConsult] | Curriculum alignment, content review |

---

## WEEK 1 — Foundation

### Product & Design
- [ ] Define and finalize skill taxonomy: subjects, chapters, skills for Grade 5 Math + Arabic (targeted first launch grade).
- [ ] Create low-fidelity wireframes for: registration flow, diagnostic exam, results screen, dashboard.
- [ ] Design system foundation: color palette, typography, component library (Arabic RTL).
- [ ] Finalize onboarding UX flow.

### Development
- [ ] Repository setup: monorepo (pnpm workspaces), Next.js + NestJS scaffold.
- [ ] Database: PostgreSQL setup on local Docker; run initial migrations.
- [ ] Auth module: phone + OTP (SMS via Twilio) + JWT implementation.
- [ ] User registration API + student profile creation.
- [ ] Admin question management: basic CRUD for questions + options.

### Content
- [ ] Audit existing Saudi Grade 5 Math Central Exam question samples.
- [ ] Write 100 Grade 5 Math questions across 10 skills (10 questions per skill).
- [ ] Tag each question: skill, difficulty level, question type.

### QA
- [ ] Set up testing framework: Jest (unit) + Playwright (E2E).
- [ ] Write test cases for registration and auth flows.

---

## WEEK 2 — Diagnostic Engine

### Product & Design
- [ ] Finalize diagnostic exam UX: progress indicator, timer, question display (Arabic RTL).
- [ ] Design results screen: Readiness Score reveal, skill map.
- [ ] Prototype first Readiness Score reveal animation.

### Development
- [ ] Exam engine: create exam attempt, serve questions, record answers.
- [ ] Fixed diagnostic: assemble 30-question Grade 5 Math diagnostic from question bank.
- [ ] Skill scoring: calculate mastery % per skill from diagnostic results (simple average for now).
- [ ] First Readiness Score: weighted average of skill scores × exam weight.
- [ ] Results API: return score breakdown by skill.

### Content
- [ ] Write 100 more Grade 5 Arabic Language questions (Reading Comprehension, Grammar).
- [ ] Create skill descriptions and explanations for all Grade 5 skills.
- [ ] Write answer explanations for all 200 questions.

### QA
- [ ] Test diagnostic exam flow end-to-end.
- [ ] Validate scoring calculation accuracy.

---

## WEEK 3 — Practice Engine

### Product & Design
- [ ] Design practice session UX: question card, hint system (3 levels), feedback display.
- [ ] Design session results screen.
- [ ] Design dashboard (student) initial wireframes.
- [ ] Design mistake notebook.

### Development
- [ ] Practice session API: create session, serve adaptive questions, record answers.
- [ ] Skill-specific practice: filter questions by skill_id, difficulty range.
- [ ] Mixed practice: random selection from weak skills (based on diagnostic results).
- [ ] Hint system: 3-tier hint delivery.
- [ ] Mistake tracking: save incorrect answers to mistake log.
- [ ] XP award system: calculate and grant XP after each session.

### Content
- [ ] Write 100 more questions across Grade 5 Science and Social Studies.
- [ ] Finalize question difficulty ratings for all 400 questions.

### QA
- [ ] Practice session flow testing.
- [ ] Verify XP calculation.
- [ ] Test mistake tracking.

---

## WEEK 4 — Dashboard + MVP Polish

### Product & Design
- [ ] Finalize dashboard design (high-fidelity).
- [ ] Design study plan (simple weekly view).
- [ ] Design parent read-only view (sharable link).
- [ ] Mobile responsiveness review.

### Development
- [ ] Student dashboard: Readiness Score, weak skills, streak, recent activity.
- [ ] Basic study plan: generate top 5 daily practice items from weakest skills.
- [ ] Parent read-only view (no login required — shareable link with token).
- [ ] One full mock exam (30 questions, timed, Grade 5 Math).
- [ ] Streak tracking logic.
- [ ] Push notification setup (PWA service worker).

### Content
- [ ] Build mock exam #1 (30 carefully curated questions, balanced difficulty distribution).
- [ ] Write mock exam instructions and timing guide.

### QA
- [ ] Full E2E regression testing.
- [ ] Mobile testing (iOS Safari + Android Chrome).
- [ ] Accessibility review (Arabic RTL, font sizes).
- [ ] Load testing: simulate 100 concurrent users.

### Launch
- [ ] Deploy to production (AWS EC2, Docker Compose).
- [ ] Recruit 30–50 beta students (from teacher network).
- [ ] Set up Sentry error monitoring.
- [ ] Set up PostHog analytics.

---

## WEEKS 5–6 — Beta Feedback Loop

### Key Activities
- [ ] Daily beta user monitoring (PostHog session recordings).
- [ ] Weekly check-in with 5 beta students and their parents.
- [ ] Bug triage and fixes (P0 bugs fixed within 24 hours).
- [ ] Feature gap analysis from user feedback.

### Metrics Tracked
- Diagnostic completion rate (target: >80%).
- Day-1 return rate (target: >50%).
- Session length (target: >15 min).
- Most common drop-off points in the funnel.

### Development (Based on Beta Feedback)
- [ ] Top 3 UX friction points identified and fixed.
- [ ] Question clarification edits (any confusing questions flagged by students).
- [ ] Performance optimization (page load speed).
- [ ] Notification timing optimization.

---

## WEEKS 7–8 — Analytics + BKT

### Development
- [ ] BKT model implementation (Python microservice called from NestJS via internal API).
- [ ] Replace simple skill scoring with BKT-based mastery scores.
- [ ] Mastery tier assignment (Critical / Developing / Near-Mastery / Mastered).
- [ ] Readiness Score v2: multi-component weighted formula.
- [ ] Score history tracking (enables trend chart).
- [ ] Redis caching for readiness score (5-minute cache).
- [ ] BullMQ queue for async score recalculation.

### Content
- [ ] Add Grade 4 content: 200 questions across Math + Arabic.
- [ ] Begin Grade 6 content: 100 questions.

### QA
- [ ] Verify BKT model outputs match expected behavior.
- [ ] Load testing with 500 concurrent users.

---

## WEEKS 9–10 — Parent Portal + Notifications

### Development
- [ ] Parent registration: phone + OTP + child linking flow.
- [ ] Parent dashboard: child's Readiness Score, skill summary, last session.
- [ ] Weekly report generation job (every Sunday night).
- [ ] SendGrid integration: HTML email report.
- [ ] WhatsApp notification integration (Twilio WhatsApp).
- [ ] Streak alert: parent notified if child hasn't practiced by 18:00.
- [ ] Score drop alert: parent notified if readiness score drops >5%.

### Marketing
- [ ] Launch parent WhatsApp community.
- [ ] First email marketing campaign to beta users' parents.
- [ ] Create referral program (unique referral link generation).

---

## WEEKS 11–12 — Gamification + Study Plans

### Development
- [ ] Full XP system: award XP on all gamified actions.
- [ ] Badge system: first 20 badges implemented.
- [ ] Streak mechanics: freeze, milestone rewards.
- [ ] Weekly class leaderboard (for classes with a teacher).
- [ ] Level system: 10 levels, unlock rewards.
- [ ] Daily challenge: auto-generate from weak skills.
- [ ] Full study plan engine: priority scoring, calendar view.
- [ ] Study plan items: schedule practice and mock exam sessions.
- [ ] "Today's Focus" dashboard widget.

### Content
- [ ] Complete Grade 4, 5, 6 question banks (500 questions per grade).
- [ ] Add mock exams: 5 per subject per grade.

### Marketing
- [ ] Soft launch campaign: social media + teacher WhatsApp groups.
- [ ] Record 3 TikTok videos about the platform.
- [ ] Contact 5 parent influencers for reviews.

---

## Day 90: Status Check

### Target Metrics at Day 90
| Metric | Target |
|--------|--------|
| Registered students | 500+ |
| Active students (weekly) | 200+ |
| Paid subscribers | 50+ |
| Diagnostic completion rate | >75% |
| Day-30 retention | >25% |
| Average Readiness Score improvement (active users) | +8% |
| Teacher accounts | 10+ |
| Bug-free sessions | >98% |
| NPS score (beta users) | >35 |

### Day 90 Deliverables
- [ ] Production-ready MVP with Grade 4, 5, 6 Math + Arabic content.
- [ ] Working diagnostic → readiness score → adaptive practice loop.
- [ ] Parent portal + weekly reports.
- [ ] Basic gamification (streaks, XP, badges).
- [ ] 5 mock exams per subject per grade.
- [ ] BKT-based adaptive engine.
- [ ] 50+ paying subscribers (validation of commercial demand).
- [ ] Teacher portal v1 (class dashboard, student monitoring).
- [ ] Full Readiness Score v2 (CERE) in production.

---

## Days 91–120: AI Layer Sprint (Phase 4)

### Development
- [ ] OpenAI GPT-4o integration setup.
- [ ] AI Tutor: "Why was I wrong?" button.
- [ ] AI Tutor: "Explain this concept" micro-lesson.
- [ ] AI Tutor: "Give me a similar question" generator.
- [ ] AI Teacher Assistant: class performance summary.
- [ ] AI Parent Advisor: weekly summary generator.
- [ ] AI explanation caching (Redis).
- [ ] Content safety filter implementation.
- [ ] AI usage tracking + cost dashboard.

### Team
- Add: 1 AI/ML engineer (part-time or contractor).
- Add: 1 customer support person (to handle AI quality flags).

---

## Days 121–150: School Management Sprint (Phase 5)

### Development
- [ ] Teacher portal: full class dashboard, skill heatmap, assignment creation.
- [ ] School admin portal: school readiness index, class rankings, teacher analytics.
- [ ] Student roster: CSV import, SIS integration (basic).
- [ ] School onboarding flow.
- [ ] Monthly school report (PDF generation).
- [ ] School billing: per-student pricing, invoice generation.

### Sales
- [ ] Contact 20 target schools (private, Riyadh/Jeddah).
- [ ] Run demo sessions with 10 schools.
- [ ] Close 3 pilot school agreements.
- [ ] Hire: 1 education sales representative (dedicated schools).

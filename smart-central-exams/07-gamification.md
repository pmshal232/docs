# 7. Gamification System

## Philosophy

Gamification in Smart Central Exams Platform is designed around one principle: **every game mechanic must reinforce learning behavior, not replace it.** Points, badges, and leaderboards are tied exclusively to educationally valuable actions — not to simply opening the app or watching ads.

The system is designed for 8–12 year olds, inspired by engagement patterns of successful platforms like Duolingo, Khan Academy, and Minecraft Education.

---

## 7.1 XP Points System

### How XP is Earned

| Action | XP Earned | Notes |
|--------|-----------|-------|
| Complete daily challenge | 50 XP | Base award |
| Answer question correctly (first attempt) | 5 XP | |
| Answer question correctly (after hint) | 2 XP | Reduced to incentivize first-attempt |
| Complete a full practice session | 25 XP | Completion bonus |
| Complete a mock exam | 100 XP | |
| Master a new skill (score crosses 80%) | 150 XP | |
| 7-day streak milestone | 200 XP | Bonus |
| Perfect session (100% correct) | 75 XP | Bonus |
| Review mistake notebook item | 10 XP | |
| Complete micro-lesson | 30 XP | |
| Refer a friend who registers | 250 XP | Social mechanic |

### XP Multipliers
- **Streak Multiplier:** Active streaks multiply XP earned: 7-day streak = 1.1×, 30-day = 1.25×, 60-day = 1.5×.
- **Challenge Mode:** Questions in Challenge Mode award 2× XP.
- **Weekend Warrior:** Saturday–Friday bonus challenges earn 1.5× XP.

### XP Display
- Total XP shown on student profile and dashboard.
- XP progress bar toward next level.
- Recent XP earned shown as floating "+50 XP!" animation after actions.
- Weekly XP leaderboard (class-level).

---

## 7.2 Levels

Students advance through levels as XP accumulates:

| Level | XP Required | Title (Arabic) | Reward |
|-------|-------------|----------------|--------|
| 1 | 0 | مبتدئ (Beginner) | Account activation |
| 2 | 500 | متعلم (Learner) | Unlock AI Tutor |
| 3 | 1,500 | مجتهد (Diligent) | Unlock Challenge Mode |
| 4 | 3,500 | ذكي (Smart) | Profile avatar options |
| 5 | 7,000 | متفوق (Outstanding) | Unlock Mistake Notebook insights |
| 6 | 12,000 | نجم (Star) | Leaderboard ranking visible to class |
| 7 | 20,000 | بطل (Champion) | Exclusive "Champion" badge + profile frame |
| 8 | 30,000 | أسطورة (Legend) | "Legend" title + access to exclusive practice sets |
| 9 | 45,000 | خبير (Expert) | Expert-level challenge questions unlocked |
| 10 | 65,000 | أبطال الاختبارات (Exam Hero) | Permanent Exam Hero badge |

Level progression is permanent — levels cannot decrease.

---

## 7.3 Badges

### Category: Consistency Badges
| Badge | Trigger |
|-------|---------|
| First Spark | Complete first practice session |
| Week Warrior | 7-day streak |
| Monthly Champion | 30-day streak |
| Iron Will | 60-day streak |
| Unstoppable | 100-day streak |

### Category: Skill Badges
| Badge | Trigger |
|-------|---------|
| Math Wizard | Master all Math skills for the grade |
| Arabic Ace | Master all Arabic skills |
| Science Star | Master all Science skills |
| Social Studies Scholar | Master all Social Studies skills |
| All-Rounder | Master all skills across all subjects |

### Category: Exam Badges
| Badge | Trigger |
|-------|---------|
| First Mock | Complete first mock exam |
| Mock Master | Complete 5 mock exams |
| Perfect Exam | Score 100% on any mock exam |
| Exam Ready | Readiness Score > 85% |
| Exam Legend | Readiness Score > 95% |

### Category: Improvement Badges
| Badge | Trigger |
|-------|---------|
| Bouncer Back | Improve Readiness Score by 10% in one week |
| Quick Learner | Master a skill within 3 sessions |
| Mistake Slayer | Clear entire Mistake Notebook |
| Skill Climber | Improve 5 skills in one week |

### Category: Social Badges
| Badge | Trigger |
|-------|---------|
| Team Player | Participate in class challenge |
| Shining Star | Rank #1 in weekly class leaderboard |
| School Pride | Help class reach top school ranking |
| Inspire Others | Refer 3 friends |

Badges are displayed on the student profile page and shared via parent notifications.

---

## 7.4 Leaderboards

### 7.4.1 Weekly Class Leaderboard
- Ranked by XP earned in the current week.
- Resets every Monday at 00:00.
- Shows top 10 students with names and XP.
- Current student's rank always visible (even if outside top 10).
- Teacher can view and announce results.

### 7.4.2 Monthly Class Leaderboard
- Ranked by total XP earned in the month.
- Winner receives "Monthly Star" badge.

### 7.4.3 School Leaderboard
- School vs. school competition (anonymized by school name).
- Ranked by average student Readiness Score (not XP, to keep it educationally grounded).
- Visible to school admins and teachers.

### 7.4.4 Skill Leaderboard
- "Who is best at Fractions in your class this week?"
- Per-skill rankings drive targeted practice on that skill.
- Refreshed weekly.

### Privacy Controls
- Parents can opt-out of their child appearing in public leaderboards.
- Children can choose a display name/avatar instead of their real name.
- School admin can disable inter-school leaderboard visibility.

---

## 7.5 Challenges

### 7.5.1 Daily Challenges
- 15 curated questions, 20-minute time limit.
- Refreshed daily at 06:00 local time.
- Earns base XP + streak preservation.
- Difficulty increases with student level.

### 7.5.2 Weekly Skill Challenges
- Special challenge focused on one skill (different each week).
- Available Monday–Friday.
- Top 3 scorers in each class earn special challenge badge.

### 7.5.3 Class Challenges (Teacher-Assigned)
- Teacher sets a challenge for the entire class:
  - Skill target, question count, time limit.
  - Deadline: 24–72 hours.
- Class leaderboard tracks real-time participation.
- Completion rate shown to teacher.

### 7.5.4 School-wide Competitions
- Monthly school-wide event (e.g., "Math Week," "Science Sprint").
- Every student's daily sessions during the competition week count double XP.
- School admin creates event, sets theme (subject), duration.
- Prize: digital certificates for top 3 students per grade.
- School vs. school variant available for district competitions.

### 7.5.5 Central Exam Countdown Challenge
- Activates 30 days before the Central Exam.
- Special 30-day challenge campaign:
  - Daily missions aligned to the highest-impact exam skills.
  - Bonus XP for completing missions.
  - Visual countdown to exam day.
  - "Mission Control" dashboard replacing the normal dashboard.

---

## 7.6 Streak Rewards

| Streak Length | Reward |
|---------------|--------|
| 3 days | +25 bonus XP |
| 7 days | +100 bonus XP + Week Warrior badge |
| 14 days | +200 bonus XP + XP multiplier 1.1× |
| 30 days | +500 bonus XP + Monthly Champion badge + 1.25× multiplier |
| 60 days | +1000 bonus XP + Iron Will badge + 1.5× multiplier |
| 100 days | +2000 bonus XP + Unstoppable badge + 2× multiplier |

**Streak Freeze:**
- Each student gets 1 free streak freeze per week.
- Additional streak freezes available for purchase (or earned via XP milestone).
- Streak freeze must be activated before midnight on the day it's needed.

**Streak Restoration:**
- If a student breaks a long streak (>30 days) due to illness or emergency, parent can request a one-time streak restoration from the support team (reviewed within 24 hours).

---

## 7.7 Progression Mechanics Summary

The gamification system is designed to create four types of engagement loops:

### Loop 1: Daily Hook (Micro-Loop)
```
Morning notification → Daily Challenge → XP earned → Streak maintained → 
Badge progress → Leaderboard rank update → Satisfaction
```
Duration: 15–20 minutes, daily.

### Loop 2: Skill Mastery Loop (Mid-Loop)
```
Weak skill identified → Targeted practice → Skill mastery improves → 
Skill badge earned → Study plan advances → Readiness Score increases
```
Duration: 3–7 days per skill.

### Loop 3: Readiness Milestone Loop (Long-Loop)
```
Diagnostic → Study plan → Daily practice → Mock exam → 
Readiness Score milestone → Achievement → Renewed motivation
```
Duration: 2–4 weeks.

### Loop 4: Social Competition Loop (Social Loop)
```
Class leaderboard visible → Competitive motivation → 
Extra practice sessions → Higher weekly XP → Leaderboard rank rise → 
Social recognition → Continued motivation
```
Duration: Weekly cycle.

These four loops operate simultaneously and reinforce each other, creating a multi-layered engagement architecture that keeps students returning daily for months.

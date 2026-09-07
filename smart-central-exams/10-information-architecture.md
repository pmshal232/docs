# 10. Information Architecture & Complete Sitemap

## Design Principles

The platform's information architecture follows three principles:
1. **Role-segregated portals:** Each user type (Student, Parent, Teacher, School Admin, Platform Admin) has a dedicated portal with appropriately scoped features.
2. **Progressive disclosure:** Advanced features are surfaced as users gain familiarity; new users see a simplified interface.
3. **Mobile-first navigation:** Saudi users are predominantly mobile — all navigation is thumb-friendly on iOS/Android.

---

## Complete Sitemap

```
Smart Central Exams Platform
│
├── 🌐 Public Pages
│   ├── / Home
│   │   ├── Hero: "Know your exam readiness — before exam day"
│   │   ├── Social proof: schools using the platform
│   │   ├── How it works (4-step flow)
│   │   ├── Feature highlights (Readiness Score, AI Coach, Mock Exams)
│   │   ├── Testimonials (students, parents, teachers)
│   │   └── CTA: Start Free / School Demo
│   │
│   ├── /features
│   │   ├── For Students
│   │   ├── For Parents
│   │   ├── For Teachers
│   │   └── For Schools
│   │
│   ├── /pricing
│   │   ├── Plan comparison table
│   │   ├── FAQ section
│   │   └── School contact form
│   │
│   ├── /blog
│   │   ├── Articles (SEO-targeted)
│   │   ├── Exam tips
│   │   ├── Parent guides
│   │   └── Teacher resources
│   │
│   ├── /faq
│   ├── /contact
│   ├── /about
│   ├── /privacy-policy
│   ├── /terms-of-service
│   └── /school-demo (lead capture form)
│
├── 🔐 Auth Pages
│   ├── /login
│   ├── /register
│   │   ├── Student registration
│   │   ├── Parent registration
│   │   └── Teacher/School registration
│   ├── /forgot-password
│   └── /verify-otp
│
├── 🎓 Student Portal (/student)
│   ├── /student/dashboard
│   │   ├── Readiness Score widget (prominent)
│   │   ├── Today's study plan
│   │   ├── Daily Challenge CTA
│   │   ├── Streak counter
│   │   ├── Recent activity feed
│   │   ├── Next recommended action
│   │   └── Upcoming events (mock exams, exam countdown)
│   │
│   ├── /student/diagnostic
│   │   ├── Baseline diagnostic (first-time)
│   │   └── Subject mini-diagnostics
│   │
│   ├── /student/practice
│   │   ├── /student/practice/daily-challenge
│   │   ├── /student/practice/skill/:skillId
│   │   ├── /student/practice/subject/:subjectId
│   │   ├── /student/practice/mixed
│   │   └── /student/practice/challenge-mode
│   │
│   ├── /student/exams
│   │   ├── /student/exams/mock
│   │   │   ├── Browse available mock exams
│   │   │   ├── /student/exams/mock/:examId (take exam)
│   │   │   └── /student/exams/mock/:examId/results
│   │   └── /student/exams/history (past attempts)
│   │
│   ├── /student/results/:attemptId
│   │   ├── Overall score
│   │   ├── Per-question review
│   │   ├── AI explanations
│   │   └── Impact on Readiness Score
│   │
│   ├── /student/mistakes
│   │   ├── All mistakes (filterable by subject/skill/date)
│   │   ├── Re-practice session launcher
│   │   └── Mistake trends
│   │
│   ├── /student/study-plan
│   │   ├── Calendar view
│   │   ├── Weekly plan view
│   │   ├── Progress vs. plan
│   │   └── Plan adjustment (change study hours/exam date)
│   │
│   ├── /student/skills
│   │   ├── Skill Map (visual grid)
│   │   ├── Per-skill drilldown
│   │   └── Skill training modules
│   │
│   ├── /student/ai-coach
│   │   └── Conversation history
│   │
│   ├── /student/analytics
│   │   ├── Readiness Score history
│   │   ├── Skill mastery trends
│   │   ├── Practice time analytics
│   │   └── Subject breakdown
│   │
│   ├── /student/achievements
│   │   ├── Badges earned
│   │   ├── XP history
│   │   ├── Level progress
│   │   └── Leaderboard position
│   │
│   └── /student/settings
│       ├── Profile (name, grade, school, exam date)
│       ├── Notifications preferences
│       ├── Study reminder time
│       ├── Language preference
│       └── Account/subscription
│
├── 👪 Parent Portal (/parent)
│   ├── /parent/dashboard
│   │   ├── Child selector (if multiple)
│   │   ├── Child Readiness Score
│   │   ├── Last 7 days summary
│   │   ├── AI Advisor message
│   │   └── Quick actions (view report, send encouragement)
│   │
│   ├── /parent/children
│   │   ├── Child profiles list
│   │   └── Add/manage children
│   │
│   ├── /parent/progress/:childId
│   │   ├── Readiness Score (detailed)
│   │   ├── Skill Map
│   │   ├── Weekly progress chart
│   │   ├── Subject breakdown
│   │   └── Mock exam history
│   │
│   ├── /parent/reports
│   │   ├── Weekly reports archive
│   │   └── Monthly reports (downloadable PDF)
│   │
│   ├── /parent/alerts
│   │   └── Alert history + settings
│   │
│   ├── /parent/ai-advisor
│   │   ├── Current week's advice
│   │   └── Advice history
│   │
│   └── /parent/settings
│       ├── Notification preferences
│       ├── WhatsApp integration
│       ├── Subscription management
│       └── Payment history
│
├── 👩‍🏫 Teacher Portal (/teacher)
│   ├── /teacher/dashboard
│   │   ├── Class overview (all classes)
│   │   ├── AI insights summary
│   │   ├── Pending assignments
│   │   └── At-risk student alerts
│   │
│   ├── /teacher/classes
│   │   ├── Class list
│   │   └── /teacher/classes/:classId
│   │       ├── Class Dashboard
│   │       ├── Skill Heatmap
│   │       ├── Student list + readiness scores
│   │       └── Assignment history
│   │
│   ├── /teacher/students/:studentId
│   │   ├── Student profile
│   │   ├── Readiness Score history
│   │   ├── Skill Map
│   │   ├── Activity log
│   │   └── Downloadable report
│   │
│   ├── /teacher/assignments
│   │   ├── Active assignments
│   │   ├── /teacher/assignments/create
│   │   ├── /teacher/assignments/:assignmentId (results)
│   │   └── Assignment history
│   │
│   ├── /teacher/worksheets
│   │   ├── AI Worksheet Generator
│   │   └── Generated worksheet library
│   │
│   ├── /teacher/analytics
│   │   ├── Class performance trends
│   │   ├── Skill gap analysis
│   │   └── Comparative reports
│   │
│   └── /teacher/settings
│       ├── Profile
│       ├── Class management
│       └── Notification preferences
│
├── 🏫 School Portal (/school)
│   ├── /school/dashboard
│   │   ├── School Readiness Index
│   │   ├── Grade-level breakdown
│   │   ├── Class rankings
│   │   └── At-risk summary
│   │
│   ├── /school/grades
│   │   └── /school/grades/:gradeId
│   │       ├── Grade readiness score
│   │       ├── Subject breakdown
│   │       └── Class comparison within grade
│   │
│   ├── /school/classes
│   │   └── /school/classes/:classId
│   │       (same as teacher class view + teacher analytics)
│   │
│   ├── /school/teachers
│   │   ├── Teacher list + performance metrics
│   │   └── /school/teachers/:teacherId
│   │
│   ├── /school/reports
│   │   ├── Monthly School Report (PDF)
│   │   ├── Custom report builder
│   │   └── Report archive
│   │
│   ├── /school/management
│   │   ├── Student roster management
│   │   ├── Teacher account management
│   │   ├── Class assignments
│   │   └── SIS sync status
│   │
│   └── /school/settings
│       ├── School profile
│       ├── Subscription details
│       └── Integration settings
│
└── ⚙️ Admin Portal (/admin)
    ├── /admin/dashboard
    │   ├── Platform KPIs
    │   ├── Today's activity
    │   └── Alert center
    │
    ├── /admin/questions
    │   ├── Question Bank browser
    │   ├── Add/edit questions
    │   ├── Bulk import
    │   └── Quality review queue
    │
    ├── /admin/content
    │   ├── Subjects / Grades / Skills management
    │   ├── Exam templates
    │   └── Study plan templates
    │
    ├── /admin/users
    │   ├── Student management
    │   ├── Parent management
    │   ├── Teacher management
    │   └── School account management
    │
    ├── /admin/subscriptions
    │   ├── Active subscriptions
    │   ├── Revenue dashboard
    │   ├── Coupon management
    │   └── Refund queue
    │
    ├── /admin/analytics
    │   ├── Platform usage stats
    │   ├── Funnel analysis
    │   ├── Cohort retention
    │   └── Feature adoption
    │
    ├── /admin/ai
    │   ├── AI usage monitoring
    │   ├── Flagged AI outputs review
    │   └── Model performance metrics
    │
    └── /admin/settings
        ├── Platform configuration
        ├── Email/SMS templates
        ├── Feature flags
        └── API keys
```

---

## Navigation Design

### Student Portal Navigation (Mobile Bottom Bar)
```
[Dashboard] [Practice] [Exams] [My Progress] [Profile]
```

### Parent Portal Navigation
```
[My Child] [Reports] [AI Advisor] [Alerts] [Settings]
```

### Teacher Portal Navigation
```
[Dashboard] [My Classes] [Assignments] [Analytics] [AI Tools]
```

### School Portal Navigation (Sidebar on Desktop)
```
School Dashboard
├── Grades
├── Classes
├── Teachers
├── Reports
├── Management
└── Settings
```

---

## Key UX Design Decisions

| Decision | Rationale |
|----------|-----------|
| Separate portals per user type | Reduces cognitive load; each user only sees what's relevant |
| Student portal is mobile-first | 85%+ of student usage is on mobile |
| Parent portal works on WhatsApp | Most Saudi parents prefer WhatsApp communication |
| Teacher portal is desktop-optimized | Teachers primarily use laptops/tablets |
| Readiness Score on every dashboard entry | It is the platform's core value proposition — must be immediately visible |
| Arabic RTL as default | The platform is Arabic-first; English version is an option |
| Bottom navigation for student app | Thumb-friendly on smartphones |
| Sidebar navigation for admin/school | More navigation items; desktop context |

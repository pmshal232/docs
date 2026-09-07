# 11. Database Design

## Technology Stack
- **Primary Database:** PostgreSQL 16 (JSONB for flexible AI metadata)
- **Cache Layer:** Redis 7 (session cache, real-time leaderboards, rate limiting)
- **Search:** PostgreSQL full-text search (initial); Elasticsearch (Year 2 scale)
- **File Storage:** S3-compatible (question media, reports, worksheets)

---

## 11.1 Core Schema

### Table: `users`
```sql
CREATE TABLE users (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email           VARCHAR(255) UNIQUE,
  phone           VARCHAR(20) UNIQUE,
  password_hash   VARCHAR(255),
  role            user_role NOT NULL,  -- ENUM
  is_active       BOOLEAN DEFAULT TRUE,
  is_verified     BOOLEAN DEFAULT FALSE,
  auth_provider   VARCHAR(50),         -- 'local', 'google', 'apple'
  auth_provider_id VARCHAR(255),
  last_login_at   TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE user_role AS ENUM (
  'student', 'parent', 'teacher', 'school_admin', 'platform_admin'
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_role ON users(role);
```

---

### Table: `student_profiles`
```sql
CREATE TABLE student_profiles (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  first_name      VARCHAR(100) NOT NULL,
  last_name       VARCHAR(100),
  arabic_name     VARCHAR(200),
  grade_id        INTEGER REFERENCES grades(id),
  school_id       UUID REFERENCES schools(id),
  exam_date       DATE,
  target_score    SMALLINT,           -- target readiness % (0-100)
  study_hours_day SMALLINT DEFAULT 30, -- minutes per day
  gender          CHAR(1),
  avatar_url      VARCHAR(500),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_student_profiles_user_id ON student_profiles(user_id);
CREATE INDEX idx_student_profiles_school_id ON student_profiles(school_id);
CREATE INDEX idx_student_profiles_grade_id ON student_profiles(grade_id);
```

---

### Table: `parent_profiles`
```sql
CREATE TABLE parent_profiles (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  first_name      VARCHAR(100) NOT NULL,
  last_name       VARCHAR(100),
  arabic_name     VARCHAR(200),
  whatsapp_number VARCHAR(20),
  preferred_lang  CHAR(2) DEFAULT 'ar',
  report_day      SMALLINT DEFAULT 0, -- 0=Sunday
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

---

### Table: `parent_student_links`
```sql
CREATE TABLE parent_student_links (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  parent_id   UUID REFERENCES parent_profiles(id),
  student_id  UUID REFERENCES student_profiles(id),
  relationship VARCHAR(50) DEFAULT 'parent',
  is_primary  BOOLEAN DEFAULT TRUE,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(parent_id, student_id)
);
```

---

### Table: `teacher_profiles`
```sql
CREATE TABLE teacher_profiles (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
  first_name      VARCHAR(100) NOT NULL,
  last_name       VARCHAR(100),
  arabic_name     VARCHAR(200),
  school_id       UUID REFERENCES schools(id),
  subjects        INTEGER[],           -- array of subject IDs they teach
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

---

### Table: `schools`
```sql
CREATE TABLE schools (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name_ar         VARCHAR(300) NOT NULL,
  name_en         VARCHAR(300),
  code            VARCHAR(50) UNIQUE,  -- Ministry school code
  region          VARCHAR(100),
  city            VARCHAR(100),
  type            school_type,
  gender          school_gender,
  admin_user_id   UUID REFERENCES users(id),
  logo_url        VARCHAR(500),
  subscription_id UUID REFERENCES subscriptions(id),
  is_active       BOOLEAN DEFAULT TRUE,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE school_type AS ENUM ('government', 'private', 'international', 'training_center');
CREATE TYPE school_gender AS ENUM ('boys', 'girls', 'mixed');

CREATE INDEX idx_schools_region ON schools(region);
CREATE INDEX idx_schools_city ON schools(city);
```

---

### Table: `classes`
```sql
CREATE TABLE classes (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id   UUID REFERENCES schools(id),
  teacher_id  UUID REFERENCES teacher_profiles(id),
  name        VARCHAR(100) NOT NULL,
  grade_id    INTEGER REFERENCES grades(id),
  academic_year CHAR(9),              -- e.g., '2025-2026'
  is_active   BOOLEAN DEFAULT TRUE,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE class_students (
  class_id    UUID REFERENCES classes(id),
  student_id  UUID REFERENCES student_profiles(id),
  joined_at   TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (class_id, student_id)
);
```

---

### Table: `subjects`
```sql
CREATE TABLE subjects (
  id          SERIAL PRIMARY KEY,
  name_ar     VARCHAR(200) NOT NULL,
  name_en     VARCHAR(200),
  code        VARCHAR(50) UNIQUE,
  icon        VARCHAR(100),
  color       VARCHAR(7),             -- hex color
  is_active   BOOLEAN DEFAULT TRUE
);
```

---

### Table: `grades`
```sql
CREATE TABLE grades (
  id          SERIAL PRIMARY KEY,
  name_ar     VARCHAR(100) NOT NULL,
  name_en     VARCHAR(100),
  level       SMALLINT NOT NULL,     -- 1-6 for elementary
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

---

### Table: `skills`
```sql
CREATE TABLE skills (
  id              SERIAL PRIMARY KEY,
  subject_id      INTEGER REFERENCES subjects(id),
  grade_id        INTEGER REFERENCES grades(id),
  parent_skill_id INTEGER REFERENCES skills(id),  -- for skill hierarchy
  name_ar         VARCHAR(300) NOT NULL,
  name_en         VARCHAR(300),
  description_ar  TEXT,
  exam_weight     DECIMAL(5,4),       -- fraction of exam (e.g., 0.12 = 12%)
  difficulty_level SMALLINT DEFAULT 3, -- 1-5
  is_prerequisite BOOLEAN DEFAULT FALSE,
  is_active       BOOLEAN DEFAULT TRUE,
  sort_order      SMALLINT,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_skills_subject_grade ON skills(subject_id, grade_id);
CREATE INDEX idx_skills_parent ON skills(parent_skill_id);
```

---

### Table: `skill_prerequisites`
```sql
CREATE TABLE skill_prerequisites (
  skill_id        INTEGER REFERENCES skills(id),
  prerequisite_id INTEGER REFERENCES skills(id),
  PRIMARY KEY (skill_id, prerequisite_id)
);
```

---

### Table: `questions`
```sql
CREATE TABLE questions (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  skill_id        INTEGER REFERENCES skills(id),
  subject_id      INTEGER REFERENCES subjects(id),
  grade_id        INTEGER REFERENCES grades(id),
  type            question_type NOT NULL,
  difficulty      SMALLINT NOT NULL,  -- 1-5
  content_ar      TEXT NOT NULL,
  content_en      TEXT,
  media_url       VARCHAR(500),       -- image/diagram if any
  explanation_ar  TEXT,               -- shown after attempt
  explanation_en  TEXT,
  hint_1          TEXT,
  hint_2          TEXT,
  hint_3          TEXT,               -- full solution walkthrough
  irt_a           DECIMAL(6,4),       -- IRT discrimination
  irt_b           DECIMAL(6,4),       -- IRT difficulty (theta)
  irt_c           DECIMAL(6,4),       -- IRT guessing parameter
  error_rate      DECIMAL(5,4),       -- calculated from attempts
  is_active       BOOLEAN DEFAULT TRUE,
  is_ai_generated BOOLEAN DEFAULT FALSE,
  reviewed_by     UUID REFERENCES users(id),
  reviewed_at     TIMESTAMPTZ,
  source          VARCHAR(100),       -- 'internal', 'ministry', 'teacher'
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE question_type AS ENUM (
  'multiple_choice', 'fill_blank', 'true_false', 'matching', 'short_answer'
);

CREATE INDEX idx_questions_skill ON questions(skill_id);
CREATE INDEX idx_questions_grade_subject ON questions(grade_id, subject_id);
CREATE INDEX idx_questions_difficulty ON questions(difficulty);
CREATE INDEX idx_questions_active ON questions(is_active) WHERE is_active = TRUE;
```

---

### Table: `question_options`
```sql
CREATE TABLE question_options (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  question_id UUID REFERENCES questions(id) ON DELETE CASCADE,
  content_ar  TEXT NOT NULL,
  content_en  TEXT,
  is_correct  BOOLEAN NOT NULL DEFAULT FALSE,
  sort_order  SMALLINT,
  media_url   VARCHAR(500)
);

CREATE INDEX idx_question_options_question ON question_options(question_id);
```

---

### Table: `exams`
```sql
CREATE TABLE exams (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title_ar        VARCHAR(300) NOT NULL,
  title_en        VARCHAR(300),
  type            exam_type NOT NULL,
  subject_id      INTEGER REFERENCES subjects(id),
  grade_id        INTEGER REFERENCES grades(id),
  duration_minutes SMALLINT NOT NULL,
  total_marks     SMALLINT NOT NULL,
  passing_marks   SMALLINT,
  question_count  SMALLINT NOT NULL,
  instructions_ar TEXT,
  is_adaptive     BOOLEAN DEFAULT FALSE,
  is_published    BOOLEAN DEFAULT FALSE,
  created_by      UUID REFERENCES users(id),
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE exam_type AS ENUM (
  'diagnostic', 'mini_diagnostic', 'mock', 'practice', 'teacher_assigned'
);

CREATE TABLE exam_questions (
  exam_id     UUID REFERENCES exams(id),
  question_id UUID REFERENCES questions(id),
  sort_order  SMALLINT,
  marks       SMALLINT DEFAULT 1,
  PRIMARY KEY (exam_id, question_id)
);
```

---

### Table: `exam_attempts`
```sql
CREATE TABLE exam_attempts (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  exam_id         UUID REFERENCES exams(id),
  student_id      UUID REFERENCES student_profiles(id),
  status          attempt_status DEFAULT 'in_progress',
  started_at      TIMESTAMPTZ DEFAULT NOW(),
  completed_at    TIMESTAMPTZ,
  time_spent_sec  INTEGER,
  raw_score       SMALLINT,
  percentage      DECIMAL(5,2),
  readiness_impact DECIMAL(5,2),      -- readiness score delta after this attempt
  ai_analysis     JSONB,              -- AI-generated post-exam analysis
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE attempt_status AS ENUM ('in_progress', 'completed', 'abandoned', 'timed_out');

CREATE INDEX idx_attempts_student ON exam_attempts(student_id);
CREATE INDEX idx_attempts_exam ON exam_attempts(exam_id);
CREATE INDEX idx_attempts_status ON exam_attempts(status);
CREATE INDEX idx_attempts_completed_at ON exam_attempts(completed_at);
```

---

### Table: `attempt_answers`
```sql
CREATE TABLE attempt_answers (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  attempt_id      UUID REFERENCES exam_attempts(id) ON DELETE CASCADE,
  question_id     UUID REFERENCES questions(id),
  selected_option UUID REFERENCES question_options(id),
  text_answer     TEXT,               -- for fill-in-the-blank
  is_correct      BOOLEAN,
  marks_awarded   SMALLINT DEFAULT 0,
  time_spent_sec  INTEGER,
  hint_used       SMALLINT DEFAULT 0, -- 0-3
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_answers_attempt ON attempt_answers(attempt_id);
CREATE INDEX idx_answers_question ON attempt_answers(question_id);
CREATE INDEX idx_answers_correct ON attempt_answers(is_correct);
```

---

### Table: `student_skill_mastery`
```sql
CREATE TABLE student_skill_mastery (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id        UUID REFERENCES student_profiles(id),
  skill_id          INTEGER REFERENCES skills(id),
  mastery_score     DECIMAL(5,2) DEFAULT 0,  -- 0-100
  bkt_learned       DECIMAL(5,4),             -- BKT P(learned)
  bkt_transit       DECIMAL(5,4),             -- BKT P(transit)
  bkt_slip          DECIMAL(5,4),             -- BKT P(slip)
  bkt_guess         DECIMAL(5,4),             -- BKT P(guess)
  attempts_count    INTEGER DEFAULT 0,
  correct_count     INTEGER DEFAULT 0,
  last_practiced_at TIMESTAMPTZ,
  next_review_at    TIMESTAMPTZ,              -- spaced repetition
  tier              mastery_tier,
  updated_at        TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(student_id, skill_id)
);

CREATE TYPE mastery_tier AS ENUM ('critical', 'developing', 'near_mastery', 'mastered');

CREATE INDEX idx_mastery_student ON student_skill_mastery(student_id);
CREATE INDEX idx_mastery_skill ON student_skill_mastery(skill_id);
CREATE INDEX idx_mastery_tier ON student_skill_mastery(tier);
CREATE INDEX idx_mastery_next_review ON student_skill_mastery(next_review_at);
```

---

### Table: `readiness_scores`
```sql
CREATE TABLE readiness_scores (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id          UUID REFERENCES student_profiles(id),
  subject_id          INTEGER REFERENCES subjects(id),  -- NULL = overall
  score               DECIMAL(5,2) NOT NULL,
  predicted_exam_score DECIMAL(5,2),
  confidence_level    DECIMAL(5,2),
  improvement_potential DECIMAL(5,2),
  days_to_target      INTEGER,
  components          JSONB,              -- breakdown of score components
  calculated_at       TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_readiness_student ON readiness_scores(student_id);
CREATE INDEX idx_readiness_calculated_at ON readiness_scores(calculated_at DESC);
```

---

### Table: `study_plans`
```sql
CREATE TABLE study_plans (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id      UUID REFERENCES student_profiles(id),
  start_date      DATE NOT NULL,
  end_date        DATE NOT NULL,       -- exam date
  target_score    SMALLINT,
  daily_minutes   SMALLINT,
  is_active       BOOLEAN DEFAULT TRUE,
  generated_at    TIMESTAMPTZ DEFAULT NOW(),
  last_revised_at TIMESTAMPTZ
);

CREATE TABLE study_plan_items (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  plan_id         UUID REFERENCES study_plans(id),
  scheduled_date  DATE NOT NULL,
  activity_type   VARCHAR(50),         -- 'practice', 'mock_exam', 'review'
  skill_id        INTEGER REFERENCES skills(id),
  exam_id         UUID REFERENCES exams(id),
  duration_minutes SMALLINT,
  priority_score  DECIMAL(6,4),
  is_completed    BOOLEAN DEFAULT FALSE,
  completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_plan_items_plan ON study_plan_items(plan_id);
CREATE INDEX idx_plan_items_date ON study_plan_items(scheduled_date);
```

---

### Table: `recommendations`
```sql
CREATE TABLE recommendations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id      UUID REFERENCES student_profiles(id),
  type            VARCHAR(50),
  priority        SMALLINT,
  title_ar        TEXT,
  description_ar  TEXT,
  action_type     VARCHAR(50),        -- 'practice_skill', 'mock_exam', 'review_mistakes'
  action_payload  JSONB,
  expected_impact DECIMAL(5,2),       -- expected readiness % increase
  est_minutes     SMALLINT,
  is_dismissed    BOOLEAN DEFAULT FALSE,
  generated_at    TIMESTAMPTZ DEFAULT NOW(),
  expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_recommendations_student ON recommendations(student_id);
CREATE INDEX idx_recommendations_priority ON recommendations(student_id, priority);
```

---

### Table: `ai_insights`
```sql
CREATE TABLE ai_insights (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  target_type     VARCHAR(50),        -- 'student', 'class', 'school'
  target_id       UUID NOT NULL,
  insight_type    VARCHAR(100),       -- 'weekly_summary', 'at_risk_alert', etc.
  content_ar      TEXT,
  content_en      TEXT,
  metadata        JSONB,
  model_used      VARCHAR(100),
  tokens_used     INTEGER,
  generated_at    TIMESTAMPTZ DEFAULT NOW(),
  expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_ai_insights_target ON ai_insights(target_type, target_id);
CREATE INDEX idx_ai_insights_type ON ai_insights(insight_type);
```

---

### Table: `badges`
```sql
CREATE TABLE badges (
  id          SERIAL PRIMARY KEY,
  code        VARCHAR(100) UNIQUE NOT NULL,
  name_ar     VARCHAR(200) NOT NULL,
  name_en     VARCHAR(200),
  description_ar TEXT,
  icon_url    VARCHAR(500),
  xp_reward   INTEGER DEFAULT 0,
  category    VARCHAR(100),
  rarity      VARCHAR(50)            -- 'common', 'rare', 'epic', 'legendary'
);

CREATE TABLE student_badges (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id  UUID REFERENCES student_profiles(id),
  badge_id    INTEGER REFERENCES badges(id),
  earned_at   TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(student_id, badge_id)
);

CREATE TABLE student_xp (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id  UUID REFERENCES student_profiles(id),
  amount      INTEGER NOT NULL,
  source      VARCHAR(100),          -- 'session', 'badge', 'streak', etc.
  metadata    JSONB,
  earned_at   TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_xp_student ON student_xp(student_id);

-- Materialized view for leaderboard (refreshed every 5 min)
CREATE MATERIALIZED VIEW weekly_xp_leaderboard AS
SELECT 
  student_id,
  SUM(amount) as weekly_xp,
  class_id,
  school_id
FROM student_xp sx
JOIN student_profiles sp ON sx.student_id = sp.id
JOIN class_students cs ON sp.id = cs.student_id
WHERE sx.earned_at >= date_trunc('week', NOW())
GROUP BY student_id, class_id, school_id;
```

---

### Table: `subscriptions`
```sql
CREATE TABLE subscriptions (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subscriber_type   VARCHAR(50),      -- 'student', 'parent', 'teacher', 'school'
  subscriber_id     UUID NOT NULL,
  plan_id           VARCHAR(50) NOT NULL,
  status            subscription_status DEFAULT 'active',
  payment_gateway   VARCHAR(50),      -- 'moyasar', 'stripe'
  gateway_sub_id    VARCHAR(255),     -- external subscription ID
  current_period_start TIMESTAMPTZ,
  current_period_end   TIMESTAMPTZ,
  trial_end         TIMESTAMPTZ,
  cancel_at         TIMESTAMPTZ,
  canceled_at       TIMESTAMPTZ,
  metadata          JSONB,
  created_at        TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE subscription_status AS ENUM (
  'trialing', 'active', 'past_due', 'canceled', 'expired'
);

CREATE INDEX idx_subscriptions_subscriber ON subscriptions(subscriber_type, subscriber_id);
CREATE INDEX idx_subscriptions_status ON subscriptions(status);
```

---

### Table: `payments`
```sql
CREATE TABLE payments (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subscription_id UUID REFERENCES subscriptions(id),
  amount          DECIMAL(10,2) NOT NULL,
  currency        CHAR(3) DEFAULT 'SAR',
  status          payment_status,
  gateway         VARCHAR(50),
  gateway_tx_id   VARCHAR(255),
  invoice_url     VARCHAR(500),
  paid_at         TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE payment_status AS ENUM ('pending', 'succeeded', 'failed', 'refunded');
```

---

### Table: `notifications`
```sql
CREATE TABLE notifications (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id),
  type            VARCHAR(100) NOT NULL,
  title_ar        VARCHAR(300),
  body_ar         TEXT,
  data            JSONB,
  channel         notification_channel,
  is_read         BOOLEAN DEFAULT FALSE,
  sent_at         TIMESTAMPTZ,
  read_at         TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TYPE notification_channel AS ENUM ('push', 'whatsapp', 'email', 'in_app');

CREATE INDEX idx_notifications_user ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_created ON notifications(created_at DESC);
```

---

### Table: `audit_logs`
```sql
CREATE TABLE audit_logs (
  id          BIGSERIAL PRIMARY KEY,
  actor_id    UUID REFERENCES users(id),
  actor_role  user_role,
  action      VARCHAR(200) NOT NULL,
  entity_type VARCHAR(100),
  entity_id   UUID,
  changes     JSONB,
  ip_address  INET,
  user_agent  TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_audit_actor ON audit_logs(actor_id);
CREATE INDEX idx_audit_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_created ON audit_logs(created_at DESC);
```

---

## 11.2 Entity Relationship Diagram (ERD)

```
users ──────────── student_profiles ────── parent_student_links ──── parent_profiles
  │                       │                                                │
  │              grade_id │ school_id                              parent_profiles
  │                  │    │
  │              grades  schools ──── classes ──── class_students
  │                              │
  │                    teacher_profiles
  │
  ├── student_skill_mastery ──── skills ──── skill_prerequisites
  │          │                      │
  │     skill_id               subjects
  │
  ├── exam_attempts ──── exams ──── exam_questions ──── questions
  │         │                                                │
  │   attempt_answers                              question_options
  │
  ├── readiness_scores
  ├── study_plans ──── study_plan_items
  ├── recommendations
  ├── ai_insights
  ├── student_badges ──── badges
  ├── student_xp
  ├── subscriptions ──── payments
  ├── notifications
  └── audit_logs
```

---

## 11.3 Indexing Strategy

### Performance-Critical Indexes
```sql
-- Frequent query: "get all skill mastery for student"
CREATE INDEX idx_mastery_student_coverage ON student_skill_mastery(student_id) INCLUDE (skill_id, mastery_score, tier);

-- Frequent query: "get latest readiness score for student"
CREATE INDEX idx_readiness_student_latest ON readiness_scores(student_id, calculated_at DESC);

-- Frequent query: "get questions for skill at difficulty range"
CREATE INDEX idx_questions_skill_difficulty ON questions(skill_id, difficulty) WHERE is_active = TRUE;

-- Frequent query: "get active study plan items for today"
CREATE INDEX idx_plan_items_today ON study_plan_items(plan_id, scheduled_date) WHERE is_completed = FALSE;
```

---

## 11.4 Scalability Considerations

| Concern | Solution |
|---------|---------|
| High-frequency skill mastery updates | Queue updates; batch-write every 30 seconds |
| Leaderboard queries | Redis sorted sets for real-time; PostgreSQL materialized view for historical |
| AI insights storage | JSONB with GIN index; archive to cold storage after 90 days |
| Exam attempt throughput | Partition `exam_attempts` by month |
| Notification delivery | Async queue (BullMQ) with Redis |
| Large school imports | Background job with progress tracking |
| Report generation | Pre-generated nightly; served from S3 cache |
| Multi-tenant isolation | Row-level security (RLS) on all user-scoped tables |

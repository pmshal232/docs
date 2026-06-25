# Rukhsati — Technical Design Document
**Phase 3: Database Schema, Backend Logic & Learning Analytics**
**Project:** teacher-license-flow | **Stack:** Next.js · TypeScript · Supabase · PostgreSQL

---

## 1. System Data Strategy

Data in Rukhsati flows through three distinct layers:

**Layer 1 — Content Layer** (static, admin-managed)
`subjects → domains → skills → questions → question_choices`
This layer is written by admins and content editors. It is read-only for learners. All question selection logic pulls from here.

**Layer 2 — Activity Layer** (dynamic, learner-generated)
`attempts → attempt_questions → attempt_answers`
Every interaction a learner has with a question is recorded here. This is the raw material for all analytics.

**Layer 3 — Analytics Layer** (computed, system-maintained)
`mastery_records → readiness_snapshots → mistake_bank → study_plans → study_plan_tasks`
This layer is never written directly by the learner. It is calculated from Layer 2 data by server-side logic after each session submission. It is what the UI reads and displays.

**Data Flow on Session Submit:**
```
attempt_answers inserted
        ↓
mastery_records updated (per domain, per user)
        ↓
readiness_score recalculated
        ↓
readiness_snapshot saved
        ↓
profiles.current_readiness_score updated
        ↓
mistake_bank updated (wrong answers added/updated)
        ↓
study_plan_tasks updated (completed tasks marked)
        ↓
activity_events logged
```

This sequence runs inside a single database transaction on the server. If any step fails, the entire submission is rolled back.

---

## 2. Core Database Principles

1. **UUIDs for user-facing entities.** `profiles`, `questions`, `attempts`, `attempt_answers`, `mistake_bank`, `study_plans`, `readiness_snapshots` all use `uuid` primary keys. Serial integers are used only for admin-managed lookup tables (`domains`, `skills`, `subjects`, `centers`, `exams`).

2. **No soft deletes for learner data.** Deleting a profile cascades everywhere. Attempts and answers are never deleted — they are the audit trail. Questions are archived, not deleted.

3. **JSONB for structured aggregates only.** `domain_scores` on attempts, `domain_config` on exams, and `domain_allocations` on study plans use JSONB. Individual relational records are not replaced with JSONB objects.

4. **All timestamps in UTC with timezone.** Every `TIMESTAMPTZ` column defaults to `NOW()`. The frontend converts to the user's local timezone.

5. **Diagnostic gate enforced in two places.** At the database level, the `profiles.diagnostic_completed` column is the source of truth. At the application level, Next.js middleware checks this flag on every authenticated route before rendering the learner dashboard.

6. **Domain taxonomy is fully admin-configurable.** No domain names, weights, or question counts are hardcoded in application code. Everything reads from the `domains` table.

7. **One active study plan per user at all times.** A partial unique index on `study_plans(user_id) WHERE is_current = TRUE` enforces this. Generating a new plan deactivates the previous one in the same transaction.

---

## 3. ERD in Text Format

```
auth.users (Supabase managed)
    │ 1:1
    ▼
profiles ──────────────────────── subjects (subject_id)
    │                                    
    │ 1:N                        domains
    ├── user_roles                   │ 1:N
    │                             skills
    │ N:1                            │ 1:N
    ├── centers (via center_members) questions ── question_choices (1:4)
    │                                   │
    │ 1:N                               │
    ├── attempts ───────────────── attempt_questions (N:N via join)
    │       │                          │
    │       └── attempt_answers ───────┘
    │                │
    │                ▼
    ├── mistake_bank (question_id FK)
    │
    ├── mastery_records (domain_id FK)
    │
    ├── readiness_snapshots (attempt_id FK)
    │
    ├── study_plans
    │       │ 1:N
    │       └── study_plan_tasks (domain_id FK, attempt_id FK)
    │
    └── activity_events

exams ── attempts (exam_id FK, nullable for practice)
```

**Cardinalities:**
- `profiles` → `attempts`: 1:N
- `attempts` → `attempt_questions`: 1:N
- `attempts` → `attempt_answers`: 1:N
- `questions` → `question_choices`: 1:4 (enforced by trigger)
- `profiles` → `mastery_records`: 1:N (one per domain)
- `profiles` → `mistake_bank`: 1:N (one active entry per question)
- `profiles` → `study_plans`: 1:1 (one active plan, via partial unique index)

---

## 4. Table-by-Table Specification

| Table | Purpose | Written by | Read by |
|---|---|---|---|
| `subjects` | Exam subjects (math, Arabic, science) | Admin | All |
| `domains` | Exam domains with weights | Admin | All |
| `skills` | Sub-areas within domains | Admin | All |
| `questions` | Question bank | Admin/Editor | All (published only) |
| `question_choices` | 4 choices per question | Admin/Editor | All (published only) |
| `exams` | Diagnostic/mock exam templates | Admin | System (not UI) |
| `profiles` | Extended user profile | System/User | Owner + Admin |
| `roles` | Role definitions | Seed | System |
| `user_roles` | User-to-role assignments | Admin/System | System |
| `centers` | Training centers | Admin | Center admin |
| `center_members` | Center-to-user assignments | Admin | Center admin |
| `attempts` | Every session a user starts | System | Owner + Admin |
| `attempt_questions` | Questions in each attempt | System | Owner |
| `attempt_answers` | Individual answers | System | Owner |
| `mistake_bank` | Unresolved wrong answers | System | Owner |
| `mastery_records` | Per-domain rolling score | System | Owner |
| `readiness_snapshots` | Historical readiness score | System | Owner |
| `study_plans` | Generated preparation plan | System | Owner |
| `study_plan_tasks` | Daily tasks in the plan | System | Owner |
| `activity_events` | Audit log of learning actions | System | Owner + Admin |

---

## 5. PostgreSQL SQL Schema

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";

-- ============================================================
-- ENUMS
-- ============================================================
CREATE TYPE user_role_enum AS ENUM (
  'learner', 'admin', 'center_admin', 'content_editor'
);

CREATE TYPE question_status_enum AS ENUM (
  'draft', 'published', 'archived'
);

CREATE TYPE question_difficulty_enum AS ENUM (
  'easy', 'medium', 'hard'
);

CREATE TYPE attempt_type_enum AS ENUM (
  'diagnostic', 'practice', 'mock', 'mistake_retry'
);

CREATE TYPE attempt_status_enum AS ENUM (
  'in_progress', 'submitted', 'expired'
);

CREATE TYPE task_status_enum AS ENUM (
  'pending', 'completed', 'skipped'
);

CREATE TYPE center_member_role_enum AS ENUM (
  'trainee', 'supervisor'
);

CREATE TYPE readiness_trigger_enum AS ENUM (
  'diagnostic', 'practice', 'mock'
);

-- ============================================================
-- SHARED TRIGGER FUNCTION: updated_at
-- ============================================================
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- ============================================================
-- SUBJECTS
-- ============================================================
CREATE TABLE subjects (
  id          SERIAL PRIMARY KEY,
  name_ar     TEXT NOT NULL,
  name_en     TEXT,
  code        TEXT UNIQUE,
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  sort_order  INTEGER NOT NULL DEFAULT 0,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- DOMAINS
-- ============================================================
CREATE TABLE domains (
  id                        SERIAL PRIMARY KEY,
  name_ar                   TEXT NOT NULL,
  name_en                   TEXT,
  description_ar            TEXT,
  exam_weight_percent       NUMERIC(5,2) NOT NULL DEFAULT 0
                              CHECK (exam_weight_percent >= 0 AND exam_weight_percent <= 100),
  diagnostic_question_count INTEGER NOT NULL DEFAULT 10
                              CHECK (diagnostic_question_count > 0),
  sort_order                INTEGER NOT NULL DEFAULT 0,
  is_active                 BOOLEAN NOT NULL DEFAULT TRUE,
  created_at                TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at                TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- SKILLS
-- ============================================================
CREATE TABLE skills (
  id           SERIAL PRIMARY KEY,
  domain_id    INTEGER NOT NULL REFERENCES domains(id) ON DELETE RESTRICT,
  name_ar      TEXT NOT NULL,
  name_en      TEXT,
  description_ar TEXT,
  sort_order   INTEGER NOT NULL DEFAULT 0,
  is_active    BOOLEAN NOT NULL DEFAULT TRUE,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- CENTERS
-- ============================================================
CREATE TABLE centers (
  id         SERIAL PRIMARY KEY,
  name       TEXT NOT NULL,
  code       TEXT UNIQUE,
  is_active  BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- PROFILES (extends auth.users)
-- diagnostic_attempt_id FK added via ALTER TABLE after attempts
-- ============================================================
CREATE TABLE profiles (
  id                       UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  full_name                TEXT NOT NULL,
  email                    TEXT NOT NULL,
  subject_id               INTEGER REFERENCES subjects(id),
  exam_date                DATE,
  diagnostic_completed     BOOLEAN NOT NULL DEFAULT FALSE,
  diagnostic_attempt_id    UUID,  -- FK to attempts added below
  current_readiness_score  NUMERIC(5,2) NOT NULL DEFAULT 0
                             CHECK (current_readiness_score >= 0 AND current_readiness_score <= 100),
  is_active                BOOLEAN NOT NULL DEFAULT TRUE,
  created_at               TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at               TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- ROLES
-- ============================================================
CREATE TABLE roles (
  id          SERIAL PRIMARY KEY,
  name        user_role_enum NOT NULL UNIQUE,
  description TEXT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- USER ROLES
-- ============================================================
CREATE TABLE user_roles (
  id         SERIAL PRIMARY KEY,
  user_id    UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  role       user_role_enum NOT NULL,
  granted_by UUID REFERENCES profiles(id),
  granted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, role)
);

-- ============================================================
-- CENTER MEMBERS
-- ============================================================
CREATE TABLE center_members (
  id         SERIAL PRIMARY KEY,
  center_id  INTEGER NOT NULL REFERENCES centers(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  role       center_member_role_enum NOT NULL DEFAULT 'trainee',
  joined_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (center_id, user_id)
);

-- ============================================================
-- QUESTIONS
-- ============================================================
CREATE TABLE questions (
  id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  subject_id    INTEGER REFERENCES subjects(id),
  domain_id     INTEGER NOT NULL REFERENCES domains(id) ON DELETE RESTRICT,
  skill_id      INTEGER NOT NULL REFERENCES skills(id) ON DELETE RESTRICT,
  question_text TEXT NOT NULL,
  explanation   TEXT,
  source_note   TEXT,
  difficulty    question_difficulty_enum NOT NULL DEFAULT 'medium',
  status        question_status_enum NOT NULL DEFAULT 'draft',
  created_by    UUID NOT NULL REFERENCES profiles(id),
  reviewed_by   UUID REFERENCES profiles(id),
  published_at  TIMESTAMPTZ,
  archived_at   TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- QUESTION CHOICES
-- ============================================================
CREATE TABLE question_choices (
  id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  question_id  UUID NOT NULL REFERENCES questions(id) ON DELETE CASCADE,
  choice_index INTEGER NOT NULL CHECK (choice_index BETWEEN 1 AND 4),
  choice_text  TEXT NOT NULL,
  is_correct   BOOLEAN NOT NULL DEFAULT FALSE,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (question_id, choice_index)
);

-- ============================================================
-- EXAMS (diagnostic and mock exam templates)
-- ============================================================
CREATE TABLE exams (
  id                 SERIAL PRIMARY KEY,
  title_ar           TEXT NOT NULL,
  title_en           TEXT,
  exam_type          attempt_type_enum NOT NULL
                       CHECK (exam_type IN ('diagnostic', 'mock')),
  time_limit_minutes INTEGER NOT NULL CHECK (time_limit_minutes > 0),
  total_questions    INTEGER NOT NULL CHECK (total_questions > 0),
  is_active          BOOLEAN NOT NULL DEFAULT TRUE,
  instructions_ar    TEXT,
  -- [{domain_id: int, question_count: int}]
  domain_config      JSONB NOT NULL DEFAULT '[]',
  created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- ATTEMPTS
-- ============================================================
CREATE TABLE attempts (
  id                     UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id                UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  exam_id                INTEGER REFERENCES exams(id),
  domain_id              INTEGER REFERENCES domains(id),
  attempt_type           attempt_type_enum NOT NULL,
  status                 attempt_status_enum NOT NULL DEFAULT 'in_progress',
  started_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  submitted_at           TIMESTAMPTZ,
  expired_at             TIMESTAMPTZ,
  time_limit_minutes     INTEGER,
  total_questions        INTEGER NOT NULL DEFAULT 0,
  correct_answers        INTEGER NOT NULL DEFAULT 0,
  score_percent          NUMERIC(5,2) NOT NULL DEFAULT 0,
  -- {domain_id: {correct: int, total: int, percent: numeric}}
  domain_scores          JSONB NOT NULL DEFAULT '{}',
  readiness_score_before NUMERIC(5,2),
  readiness_score_after  NUMERIC(5,2),
  created_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT chk_submitted_requires_timestamp
    CHECK (status != 'submitted' OR submitted_at IS NOT NULL),
  CONSTRAINT chk_practice_requires_domain
    CHECK (attempt_type != 'practice' OR domain_id IS NOT NULL),
  CONSTRAINT chk_exam_requires_exam_id
    CHECK (attempt_type NOT IN ('diagnostic', 'mock') OR exam_id IS NOT NULL)
);

-- Now add the deferred FK from profiles to attempts
ALTER TABLE profiles
  ADD CONSTRAINT fk_profiles_diagnostic_attempt
  FOREIGN KEY (diagnostic_attempt_id) REFERENCES attempts(id);

-- ============================================================
-- ATTEMPT QUESTIONS (questions selected for this attempt)
-- ============================================================
CREATE TABLE attempt_questions (
  id             UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  attempt_id     UUID NOT NULL REFERENCES attempts(id) ON DELETE CASCADE,
  question_id    UUID NOT NULL REFERENCES questions(id) ON DELETE RESTRICT,
  question_order INTEGER NOT NULL,
  UNIQUE (attempt_id, question_id),
  UNIQUE (attempt_id, question_order)
);

-- ============================================================
-- ATTEMPT ANSWERS
-- ============================================================
CREATE TABLE attempt_answers (
  id                   UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  attempt_id           UUID NOT NULL REFERENCES attempts(id) ON DELETE CASCADE,
  question_id          UUID NOT NULL REFERENCES questions(id) ON DELETE RESTRICT,
  selected_choice_id   UUID REFERENCES question_choices(id),
  is_correct           BOOLEAN,
  time_spent_seconds   INTEGER CHECK (time_spent_seconds >= 0),
  answered_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (attempt_id, question_id)
);

-- ============================================================
-- MISTAKE BANK
-- ============================================================
CREATE TABLE mistake_bank (
  id                       UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id                  UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  question_id              UUID NOT NULL REFERENCES questions(id) ON DELETE CASCADE,
  first_attempt_id         UUID NOT NULL REFERENCES attempts(id),
  last_seen_attempt_id     UUID REFERENCES attempts(id),
  attempt_count            INTEGER NOT NULL DEFAULT 1 CHECK (attempt_count > 0),
  consecutive_correct_count INTEGER NOT NULL DEFAULT 0
                              CHECK (consecutive_correct_count >= 0),
  is_resolved              BOOLEAN NOT NULL DEFAULT FALSE,
  resolved_at              TIMESTAMPTZ,
  first_seen_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  last_seen_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT chk_resolved_requires_timestamp
    CHECK (is_resolved = FALSE OR resolved_at IS NOT NULL),
  UNIQUE (user_id, question_id)
);

-- ============================================================
-- MASTERY RECORDS (one row per user per domain)
-- ============================================================
CREATE TABLE mastery_records (
  id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id             UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  domain_id           INTEGER NOT NULL REFERENCES domains(id) ON DELETE RESTRICT,
  questions_attempted INTEGER NOT NULL DEFAULT 0 CHECK (questions_attempted >= 0),
  questions_correct   INTEGER NOT NULL DEFAULT 0 CHECK (questions_correct >= 0),
  score_percent       NUMERIC(5,2) NOT NULL DEFAULT 0
                        CHECK (score_percent >= 0 AND score_percent <= 100),
  easy_attempted      INTEGER NOT NULL DEFAULT 0,
  easy_correct        INTEGER NOT NULL DEFAULT 0,
  medium_attempted    INTEGER NOT NULL DEFAULT 0,
  medium_correct      INTEGER NOT NULL DEFAULT 0,
  hard_attempted      INTEGER NOT NULL DEFAULT 0,
  hard_correct        INTEGER NOT NULL DEFAULT 0,
  last_practice_at    TIMESTAMPTZ,
  last_updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, domain_id),
  CONSTRAINT chk_correct_lte_attempted
    CHECK (questions_correct <= questions_attempted)
);

-- ============================================================
-- READINESS SNAPSHOTS
-- ============================================================
CREATE TABLE readiness_snapshots (
  id                 UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id            UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  score              NUMERIC(5,2) NOT NULL
                       CHECK (score >= 0 AND score <= 100),
  trigger_type       readiness_trigger_enum NOT NULL,
  attempt_id         UUID REFERENCES attempts(id),
  -- {domain_id: score_percent}
  domain_scores      JSONB NOT NULL DEFAULT '{}',
  mistake_bank_count INTEGER NOT NULL DEFAULT 0,
  created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- STUDY PLANS
-- ============================================================
CREATE TABLE study_plans (
  id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id             UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  generated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  exam_date           DATE NOT NULL,
  days_remaining      INTEGER NOT NULL CHECK (days_remaining >= 0),
  is_current          BOOLEAN NOT NULL DEFAULT TRUE,
  generation_trigger  readiness_trigger_enum,
  -- {domain_id: allocated_session_count}
  domain_allocations  JSONB NOT NULL DEFAULT '{}',
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_study_plans_one_current
  ON study_plans(user_id)
  WHERE is_current = TRUE;

-- ============================================================
-- STUDY PLAN TASKS
-- ============================================================
CREATE TABLE study_plan_tasks (
  id                UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  study_plan_id     UUID NOT NULL REFERENCES study_plans(id) ON DELETE CASCADE,
  user_id           UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  domain_id         INTEGER REFERENCES domains(id),
  task_type         TEXT NOT NULL
                      CHECK (task_type IN ('practice', 'mock', 'mistake_review')),
  scheduled_date    DATE NOT NULL,
  scheduled_week    INTEGER NOT NULL CHECK (scheduled_week > 0),
  estimated_minutes INTEGER NOT NULL DEFAULT 15 CHECK (estimated_minutes > 0),
  status            task_status_enum NOT NULL DEFAULT 'pending',
  completed_at      TIMESTAMPTZ,
  attempt_id        UUID REFERENCES attempts(id),
  sort_order        INTEGER NOT NULL DEFAULT 0,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT chk_completed_requires_timestamp
    CHECK (status != 'completed' OR completed_at IS NOT NULL)
);

-- ============================================================
-- ACTIVITY EVENTS
-- ============================================================
CREATE TABLE activity_events (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id     UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  event_type  TEXT NOT NULL,
  entity_type TEXT,
  entity_id   TEXT,
  metadata    JSONB NOT NULL DEFAULT '{}',
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- VALIDATION TRIGGERS
-- ============================================================

-- Prevent more than 4 choices per question
CREATE OR REPLACE FUNCTION check_max_choices()
RETURNS TRIGGER AS $$
DECLARE v_count INTEGER;
BEGIN
  SELECT COUNT(*) INTO v_count
  FROM question_choices
  WHERE question_id = NEW.question_id;
  IF v_count >= 4 THEN
    RAISE EXCEPTION 'Question % already has 4 choices.', NEW.question_id;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_max_choices
  BEFORE INSERT ON question_choices
  FOR EACH ROW EXECUTE FUNCTION check_max_choices();

-- Prevent more than one correct choice per question
CREATE OR REPLACE FUNCTION check_single_correct_choice()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.is_correct = TRUE THEN
    IF EXISTS (
      SELECT 1 FROM question_choices
      WHERE question_id = NEW.question_id
        AND is_correct = TRUE
        AND id IS DISTINCT FROM NEW.id
    ) THEN
      RAISE EXCEPTION 'Question % already has a correct choice.', NEW.question_id;
    END IF;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_single_correct
  BEFORE INSERT OR UPDATE ON question_choices
  FOR EACH ROW EXECUTE FUNCTION check_single_correct_choice();

-- Validate question has exactly 4 choices and 1 correct before publishing
CREATE OR REPLACE FUNCTION validate_before_publish()
RETURNS TRIGGER AS $$
DECLARE
  v_choice_count  INTEGER;
  v_correct_count INTEGER;
BEGIN
  IF NEW.status = 'published' AND OLD.status != 'published' THEN
    SELECT COUNT(*),
           COUNT(*) FILTER (WHERE is_correct = TRUE)
    INTO v_choice_count, v_correct_count
    FROM question_choices
    WHERE question_id = NEW.id;

    IF v_choice_count != 4 THEN
      RAISE EXCEPTION 'Cannot publish: question needs exactly 4 choices, has %.', v_choice_count;
    END IF;
    IF v_correct_count != 1 THEN
      RAISE EXCEPTION 'Cannot publish: question needs exactly 1 correct choice, has %.', v_correct_count;
    END IF;
    NEW.published_at = NOW();
  END IF;
  IF NEW.status = 'archived' AND OLD.status != 'archived' THEN
    NEW.archived_at = NOW();
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_before_publish
  BEFORE UPDATE ON questions
  FOR EACH ROW EXECUTE FUNCTION validate_before_publish();

-- ============================================================
-- UPDATED_AT TRIGGERS
-- ============================================================
CREATE TRIGGER trg_profiles_updated_at
  BEFORE UPDATE ON profiles
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_domains_updated_at
  BEFORE UPDATE ON domains
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_skills_updated_at
  BEFORE UPDATE ON skills
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_centers_updated_at
  BEFORE UPDATE ON centers
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_questions_updated_at
  BEFORE UPDATE ON questions
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_exams_updated_at
  BEFORE UPDATE ON exams
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_attempts_updated_at
  BEFORE UPDATE ON attempts
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_study_plan_tasks_updated_at
  BEFORE UPDATE ON study_plan_tasks
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

## 6. Supabase Auth Integration

**Profile creation on signup** is handled by a Supabase database function triggered on `auth.users` insert. This runs server-side immediately after registration, before any client code executes.

```sql
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, full_name, email)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data->>'full_name', ''),
    NEW.email
  );

  INSERT INTO user_roles (user_id, role)
  VALUES (NEW.id, 'learner');

  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

**Registration metadata** — the client passes `full_name`, `exam_date`, and `subject_id` in `options.data` during `supabase.auth.signUp()`. A second API call updates the profile immediately after signup completes.

**Session validation** — every server action reads the authenticated user via `supabase.auth.getUser()`. Tokens are validated server-side. The client never receives raw session checks.

**Password reset** — handled entirely by Supabase's built-in email reset flow. No custom implementation needed at MVP.

---

## 7. Row Level Security Policies

```sql
-- ============================================================
-- ENABLE RLS
-- ============================================================
ALTER TABLE profiles          ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_roles        ENABLE ROW LEVEL SECURITY;
ALTER TABLE center_members    ENABLE ROW LEVEL SECURITY;
ALTER TABLE questions         ENABLE ROW LEVEL SECURITY;
ALTER TABLE question_choices  ENABLE ROW LEVEL SECURITY;
ALTER TABLE attempts          ENABLE ROW LEVEL SECURITY;
ALTER TABLE attempt_questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE attempt_answers   ENABLE ROW LEVEL SECURITY;
ALTER TABLE mistake_bank      ENABLE ROW LEVEL SECURITY;
ALTER TABLE mastery_records   ENABLE ROW LEVEL SECURITY;
ALTER TABLE readiness_snapshots ENABLE ROW LEVEL SECURITY;
ALTER TABLE study_plans       ENABLE ROW LEVEL SECURITY;
ALTER TABLE study_plan_tasks  ENABLE ROW LEVEL SECURITY;
ALTER TABLE activity_events   ENABLE ROW LEVEL SECURITY;

-- Public lookup tables: no RLS needed
-- domains, skills, subjects, exams are readable by all authenticated users
-- These tables use GRANT statements instead

GRANT SELECT ON domains, skills, subjects, exams, roles
  TO authenticated;

-- ============================================================
-- HELPER FUNCTION: check role
-- ============================================================
CREATE OR REPLACE FUNCTION auth_has_role(check_role user_role_enum)
RETURNS BOOLEAN
LANGUAGE SQL SECURITY DEFINER STABLE AS $$
  SELECT EXISTS (
    SELECT 1 FROM user_roles
    WHERE user_id = auth.uid() AND role = check_role
  );
$$;

-- ============================================================
-- PROFILES
-- ============================================================
CREATE POLICY "profiles: owner read"
  ON profiles FOR SELECT
  USING (id = auth.uid());

CREATE POLICY "profiles: owner update"
  ON profiles FOR UPDATE
  USING (id = auth.uid())
  WITH CHECK (
    id = auth.uid()
    -- Prevent self-promotion: diagnostic_completed and current_readiness_score
    -- are system-managed columns. Enforced at API layer, not RLS.
  );

CREATE POLICY "profiles: admin all"
  ON profiles FOR ALL
  USING (auth_has_role('admin'));

-- ============================================================
-- QUESTIONS
-- ============================================================
CREATE POLICY "questions: read published"
  ON questions FOR SELECT
  USING (status = 'published' AND auth.uid() IS NOT NULL);

CREATE POLICY "questions: editor write"
  ON questions FOR INSERT
  WITH CHECK (auth_has_role('content_editor') OR auth_has_role('admin'));

CREATE POLICY "questions: editor update"
  ON questions FOR UPDATE
  USING (auth_has_role('content_editor') OR auth_has_role('admin'));

CREATE POLICY "questions: admin all"
  ON questions FOR ALL
  USING (auth_has_role('admin'));

-- ============================================================
-- QUESTION CHOICES
-- ============================================================
CREATE POLICY "choices: read for published questions"
  ON question_choices FOR SELECT
  USING (
    auth.uid() IS NOT NULL AND
    EXISTS (
      SELECT 1 FROM questions q
      WHERE q.id = question_choices.question_id
        AND q.status = 'published'
    )
  );

CREATE POLICY "choices: editor write"
  ON question_choices FOR ALL
  USING (auth_has_role('content_editor') OR auth_has_role('admin'));

-- ============================================================
-- ATTEMPTS
-- ============================================================
CREATE POLICY "attempts: owner all"
  ON attempts FOR ALL
  USING (user_id = auth.uid());

CREATE POLICY "attempts: admin read"
  ON attempts FOR SELECT
  USING (auth_has_role('admin'));

-- ============================================================
-- ATTEMPT QUESTIONS
-- ============================================================
CREATE POLICY "attempt_questions: owner all"
  ON attempt_questions FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM attempts a
      WHERE a.id = attempt_questions.attempt_id
        AND a.user_id = auth.uid()
    )
  );

-- ============================================================
-- ATTEMPT ANSWERS
-- ============================================================
CREATE POLICY "attempt_answers: owner all"
  ON attempt_answers FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM attempts a
      WHERE a.id = attempt_answers.attempt_id
        AND a.user_id = auth.uid()
    )
  );

-- ============================================================
-- MISTAKE BANK
-- ============================================================
CREATE POLICY "mistake_bank: owner all"
  ON mistake_bank FOR ALL
  USING (user_id = auth.uid());

-- ============================================================
-- MASTERY RECORDS
-- ============================================================
CREATE POLICY "mastery_records: owner read"
  ON mastery_records FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "mastery_records: system write"
  ON mastery_records FOR ALL
  USING (user_id = auth.uid());

-- ============================================================
-- READINESS SNAPSHOTS
-- ============================================================
CREATE POLICY "readiness_snapshots: owner read"
  ON readiness_snapshots FOR SELECT
  USING (user_id = auth.uid());

-- ============================================================
-- STUDY PLANS + TASKS
-- ============================================================
CREATE POLICY "study_plans: owner all"
  ON study_plans FOR ALL
  USING (user_id = auth.uid());

CREATE POLICY "study_plan_tasks: owner all"
  ON study_plan_tasks FOR ALL
  USING (user_id = auth.uid());

-- ============================================================
-- ACTIVITY EVENTS
-- ============================================================
CREATE POLICY "activity_events: owner read"
  ON activity_events FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "activity_events: system insert"
  ON activity_events FOR INSERT
  WITH CHECK (user_id = auth.uid());

-- ============================================================
-- CENTER MEMBERS
-- ============================================================
CREATE POLICY "center_members: own membership"
  ON center_members FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "center_members: supervisor reads center"
  ON center_members FOR SELECT
  USING (
    auth_has_role('center_admin') AND
    EXISTS (
      SELECT 1 FROM center_members cm
      WHERE cm.center_id = center_members.center_id
        AND cm.user_id = auth.uid()
        AND cm.role = 'supervisor'
    )
  );
```

---

## 8. Indexing Strategy

```sql
-- ============================================================
-- QUESTIONS
-- ============================================================
CREATE INDEX idx_questions_domain_status
  ON questions(domain_id, status);

CREATE INDEX idx_questions_skill_id
  ON questions(skill_id);

CREATE INDEX idx_questions_difficulty
  ON questions(difficulty);

CREATE INDEX idx_questions_status
  ON questions(status);

-- Text search on question content (admin search)
CREATE INDEX idx_questions_text_search
  ON questions USING GIN (to_tsvector('arabic', question_text));

-- ============================================================
-- ATTEMPTS
-- ============================================================
CREATE INDEX idx_attempts_user_type
  ON attempts(user_id, attempt_type);

CREATE INDEX idx_attempts_user_status
  ON attempts(user_id, status);

CREATE INDEX idx_attempts_started_at
  ON attempts(user_id, started_at DESC);

-- Fast lookup for in-progress attempts (diagnostic gate enforcement)
CREATE INDEX idx_attempts_in_progress
  ON attempts(user_id, attempt_type)
  WHERE status = 'in_progress';

-- ============================================================
-- ATTEMPT QUESTIONS
-- ============================================================
CREATE INDEX idx_attempt_questions_attempt_id
  ON attempt_questions(attempt_id);

-- ============================================================
-- ATTEMPT ANSWERS
-- ============================================================
CREATE INDEX idx_attempt_answers_attempt_id
  ON attempt_answers(attempt_id);

-- Used in practice question selection (exclude recently correct)
CREATE INDEX idx_attempt_answers_correct
  ON attempt_answers(attempt_id, question_id)
  WHERE is_correct = TRUE;

-- ============================================================
-- MISTAKE BANK
-- ============================================================
-- Primary lookup: user's unresolved mistakes
CREATE INDEX idx_mistake_bank_user_unresolved
  ON mistake_bank(user_id)
  WHERE is_resolved = FALSE;

CREATE INDEX idx_mistake_bank_user_question
  ON mistake_bank(user_id, question_id);

-- ============================================================
-- MASTERY RECORDS
-- ============================================================
-- Ordered by score for weakness detection
CREATE INDEX idx_mastery_records_user_score
  ON mastery_records(user_id, score_percent ASC);

-- ============================================================
-- READINESS SNAPSHOTS
-- ============================================================
CREATE INDEX idx_readiness_snapshots_user_time
  ON readiness_snapshots(user_id, created_at DESC);

-- ============================================================
-- STUDY PLAN TASKS
-- ============================================================
-- Daily task lookup
CREATE INDEX idx_study_plan_tasks_user_date
  ON study_plan_tasks(user_id, scheduled_date);

-- Pending tasks for a plan
CREATE INDEX idx_study_plan_tasks_pending
  ON study_plan_tasks(study_plan_id)
  WHERE status = 'pending';

-- ============================================================
-- ACTIVITY EVENTS
-- ============================================================
CREATE INDEX idx_activity_events_user_time
  ON activity_events(user_id, created_at DESC);

CREATE INDEX idx_activity_events_type
  ON activity_events(event_type);
```

---

## 9. Diagnostic Test Logic

### Question Selection

```typescript
async function selectDiagnosticQuestions(
  userId: string,
  examId: number
): Promise<string[]> {
  // 1. Fetch exam domain_config
  const exam = await db.exams.findById(examId);
  const domainConfig: { domain_id: number; question_count: number }[] =
    exam.domain_config;

  // 2. For each domain, fetch random published questions
  //    excluding any previously seen in a prior diagnostic
  const previouslySeen = await db.attempt_answers.getQuestionIdsByUserAndType(
    userId, 'diagnostic'
  );

  const selectedQuestions: string[] = [];

  for (const { domain_id, question_count } of domainConfig) {
    const questions = await db.questions.findRandom({
      domain_id,
      status: 'published',
      excludeIds: previouslySeen,
      limit: question_count,
    });
    selectedQuestions.push(...questions.map(q => q.id));
  }

  // 3. Shuffle the combined set (Fisher-Yates)
  return shuffle(selectedQuestions);
}
```

**SQL for question selection per domain:**
```sql
SELECT id FROM questions
WHERE domain_id = $1
  AND status = 'published'
  AND id != ALL($2::uuid[])   -- exclude previously seen
ORDER BY RANDOM()
LIMIT $3;
```

### Diagnostic Scoring (on submit)

```typescript
async function scoreDiagnosticAttempt(attemptId: string): Promise<void> {
  // All runs inside a single DB transaction
  const answers = await db.attempt_answers.findByAttempt(attemptId);
  const attempt = await db.attempts.findById(attemptId);

  // 1. Compute per-domain scores
  const domainMap: Record<number, { correct: number; total: number }> = {};
  for (const answer of answers) {
    const q = await db.questions.findById(answer.question_id);
    if (!domainMap[q.domain_id]) domainMap[q.domain_id] = { correct: 0, total: 0 };
    domainMap[q.domain_id].total++;
    if (answer.is_correct) domainMap[q.domain_id].correct++;
  }

  const domainScores: Record<number, { correct: number; total: number; percent: number }> = {};
  for (const [domainId, counts] of Object.entries(domainMap)) {
    const percent = (counts.correct / counts.total) * 100;
    domainScores[Number(domainId)] = { ...counts, percent };
  }

  // 2. Compute weighted overall score
  const domains = await db.domains.findAll({ is_active: true });
  let weightedSum = 0;
  let totalWeight = 0;
  for (const domain of domains) {
    if (domainScores[domain.id]) {
      weightedSum += domainScores[domain.id].percent * domain.exam_weight_percent;
      totalWeight += domain.exam_weight_percent;
    }
  }
  const overallScore = totalWeight > 0 ? weightedSum / totalWeight : 0;

  // 3. Count correct answers
  const correctCount = answers.filter(a => a.is_correct).length;

  // 4. Update attempt record
  await db.attempts.update(attemptId, {
    status: 'submitted',
    submitted_at: new Date(),
    total_questions: answers.length,
    correct_answers: correctCount,
    score_percent: overallScore,
    domain_scores: domainScores,
  });

  // 5. Upsert mastery_records for each domain
  for (const [domainId, scores] of Object.entries(domainScores)) {
    await upsertMasteryRecord(attempt.user_id, Number(domainId), {
      easy: countByDifficulty(answers, Number(domainId), 'easy'),
      medium: countByDifficulty(answers, Number(domainId), 'medium'),
      hard: countByDifficulty(answers, Number(domainId), 'hard'),
      sessionScore: scores.percent,
      isFirstRecord: true, // diagnostic sets initial mastery directly (no blending)
    });
  }

  // 6. Mark profile diagnostic_completed
  await db.profiles.update(attempt.user_id, {
    diagnostic_completed: true,
    diagnostic_attempt_id: attemptId,
  });

  // 7. Calculate and store first readiness snapshot
  const readinessScore = await calculateReadinessScore(attempt.user_id);
  await db.profiles.update(attempt.user_id, { current_readiness_score: readinessScore });
  await saveReadinessSnapshot(attempt.user_id, readinessScore, 'diagnostic', attemptId);

  // 8. Generate initial study plan
  await generateStudyPlan(attempt.user_id);

  // 9. Log activity event
  await logEvent(attempt.user_id, 'diagnostic_completed', 'attempt', attemptId, {
    score: overallScore,
  });
}
```

---

## 10. Practice Session Logic

### Question Selection (weakness-first with difficulty scaling)

```typescript
async function selectPracticeQuestions(
  userId: string,
  domainId: number,
  sessionSize: number = 15
): Promise<string[]> {
  // 1. Get mastery score for this domain
  const mastery = await db.mastery_records.findByUserDomain(userId, domainId);
  const masteryScore = mastery?.score_percent ?? 0;

  // 2. Determine difficulty distribution based on mastery
  let distribution: { easy: number; medium: number; hard: number };
  if (masteryScore < 40) {
    distribution = {
      easy: Math.round(sessionSize * 0.6),
      medium: Math.round(sessionSize * 0.35),
      hard: sessionSize - Math.round(sessionSize * 0.6) - Math.round(sessionSize * 0.35),
    };
  } else if (masteryScore < 65) {
    distribution = {
      easy: Math.round(sessionSize * 0.25),
      medium: Math.round(sessionSize * 0.50),
      hard: sessionSize - Math.round(sessionSize * 0.25) - Math.round(sessionSize * 0.50),
    };
  } else {
    distribution = {
      easy: Math.round(sessionSize * 0.10),
      medium: Math.round(sessionSize * 0.40),
      hard: sessionSize - Math.round(sessionSize * 0.10) - Math.round(sessionSize * 0.40),
    };
  }

  // 3. Recently correct questions to exclude (last 7 days)
  const recentlyCorrect = await db.attempt_answers.getRecentlyCorrectQuestionIds(
    userId, domainId, 7
  );

  // 4. Active mistake bank questions to exclude (handled in separate retry sessions)
  const inMistakeBank = await db.mistake_bank.getActiveQuestionIds(userId, domainId);
  const excludeIds = [...new Set([...recentlyCorrect, ...inMistakeBank])];

  // 5. Select per difficulty
  const selected: string[] = [];
  for (const [difficulty, count] of Object.entries(distribution)) {
    if (count <= 0) continue;
    const qs = await db.questions.findRandom({
      domain_id: domainId,
      difficulty: difficulty as question_difficulty_enum,
      status: 'published',
      excludeIds,
      limit: count,
    });
    selected.push(...qs.map(q => q.id));
  }

  return shuffle(selected);
}
```

**SQL for difficulty-filtered selection:**
```sql
SELECT id FROM questions
WHERE domain_id = $1
  AND difficulty = $2
  AND status = 'published'
  AND id != ALL($3::uuid[])
ORDER BY RANDOM()
LIMIT $4;
```

### Immediate Feedback on Answer Submit

```typescript
async function submitPracticeAnswer(
  attemptId: string,
  questionId: string,
  selectedChoiceId: string,
  timeSpentSeconds: number
): Promise<{
  is_correct: boolean;
  correct_choice_id: string;
  explanation: string | null;
}> {
  // 1. Validate attempt is in_progress and belongs to this user
  const attempt = await db.attempts.findById(attemptId);
  if (attempt.status !== 'in_progress') throw new Error('ATTEMPT_NOT_ACTIVE');

  // 2. Find correct choice
  const correctChoice = await db.question_choices.findCorrectForQuestion(questionId);
  const isCorrect = correctChoice.id === selectedChoiceId;

  // 3. Save answer
  await db.attempt_answers.upsert({
    attempt_id: attemptId,
    question_id: questionId,
    selected_choice_id: selectedChoiceId,
    is_correct: isCorrect,
    time_spent_seconds: timeSpentSeconds,
  });

  // 4. Fetch explanation for feedback (returns immediately to client)
  const question = await db.questions.findById(questionId);

  return {
    is_correct: isCorrect,
    correct_choice_id: correctChoice.id,
    explanation: question.explanation,
  };
}
```

### Session Completion

On practice session completion, the server runs: mastery update → mistake bank update → readiness score update → readiness snapshot → task completion marking. This runs in a single transaction. See Section 14 for the readiness formula.

---

## 11. Mistake Bank Logic

### Auto-Insert on Wrong Answer

```typescript
async function processMistakeBankEntry(
  userId: string,
  questionId: string,
  attemptId: string,
  isCorrect: boolean,
  attemptType: attempt_type_enum
): Promise<void> {
  // Only track mistakes from practice and mock (not diagnostic or mistake_retry here)
  if (!['practice', 'mock'].includes(attemptType)) return;

  if (!isCorrect) {
    // Upsert: insert if not exists, or increment attempt_count and reset consecutive_correct
    await db.mistake_bank.upsert({
      user_id: userId,
      question_id: questionId,
      first_attempt_id: attemptId, // only used on insert
      last_seen_attempt_id: attemptId,
      attempt_count_increment: 1,
      reset_consecutive_correct: true,
      is_resolved: false,
    });
  }
}
```

**SQL for the upsert:**
```sql
INSERT INTO mistake_bank (
  user_id, question_id, first_attempt_id,
  last_seen_attempt_id, attempt_count,
  consecutive_correct_count, is_resolved, first_seen_at, last_seen_at
)
VALUES ($1, $2, $3, $3, 1, 0, FALSE, NOW(), NOW())
ON CONFLICT (user_id, question_id) DO UPDATE
  SET attempt_count            = mistake_bank.attempt_count + 1,
      consecutive_correct_count = 0,
      last_seen_attempt_id     = EXCLUDED.last_seen_attempt_id,
      last_seen_at             = NOW(),
      is_resolved              = FALSE,
      resolved_at              = NULL
WHERE mistake_bank.is_resolved = FALSE;
```

### Retry Answer Processing

```typescript
async function processMistakeRetryAnswer(
  userId: string,
  questionId: string,
  attemptId: string,
  isCorrect: boolean
): Promise<void> {
  const entry = await db.mistake_bank.findActiveByUserQuestion(userId, questionId);
  if (!entry) return;

  if (isCorrect) {
    const newConsecutive = entry.consecutive_correct_count + 1;
    const isResolved = newConsecutive >= 2;

    await db.mistake_bank.update(entry.id, {
      consecutive_correct_count: newConsecutive,
      last_seen_attempt_id: attemptId,
      last_seen_at: new Date(),
      is_resolved: isResolved,
      resolved_at: isResolved ? new Date() : null,
    });
  } else {
    // Wrong again — reset consecutive count, do not remove
    await db.mistake_bank.update(entry.id, {
      attempt_count: entry.attempt_count + 1,
      consecutive_correct_count: 0,
      last_seen_attempt_id: attemptId,
      last_seen_at: new Date(),
    });
  }
}
```

**Mastery threshold for removal:** Two consecutive correct answers on separate retry sessions. This is enforced at the application layer, not via DB trigger, to keep the logic explicit and testable.

---

## 12. Mock Exam Logic

### Question Selection

```typescript
async function selectMockExamQuestions(examId: number): Promise<string[]> {
  const exam = await db.exams.findById(examId);
  const config: { domain_id: number; question_count: number }[] = exam.domain_config;

  const selected: string[] = [];
  for (const { domain_id, question_count } of config) {
    const qs = await db.questions.findRandom({
      domain_id,
      status: 'published',
      limit: question_count,
    });
    // No exclusion list for mock exam — any published question can appear
    selected.push(...qs.map(q => q.id));
  }

  return shuffle(selected);
}
```

### Auto-Submit on Timer Expiry

The `expired_at` timestamp is set when the attempt is created:

```typescript
const expiredAt = new Date(startedAt.getTime() + exam.time_limit_minutes * 60_000);
```

A scheduled check runs on every mock answer submission and on every page load of the exam session:

```typescript
async function checkAndExpireMockExam(attemptId: string): Promise<boolean> {
  const attempt = await db.attempts.findById(attemptId);
  if (attempt.status !== 'in_progress') return false;
  if (!attempt.expired_at) return false;

  if (new Date() >= attempt.expired_at) {
    await submitMockExam(attemptId, { autoSubmitted: true });
    return true;
  }
  return false;
}
```

This means the client-side timer is cosmetic. The authoritative expiry is always server-side via `expired_at`. Even if the client never calls auto-submit, the next server interaction will expire the attempt.

### Mock Exam Scoring

Mock exams use the same scoring logic as the diagnostic (Section 9). The key difference: no feedback is returned per answer during the session. The full results are returned only after submission.

---

## 13. Study Plan Logic

### Generation Algorithm

```typescript
async function generateStudyPlan(userId: string): Promise<void> {
  const profile = await db.profiles.findById(userId);
  if (!profile.exam_date) return;

  const today = new Date();
  const examDate = new Date(profile.exam_date);
  const daysRemaining = Math.max(0, Math.ceil((examDate.getTime() - today.getTime()) / 86_400_000));

  // 1. Get all domains ordered by mastery (weakest first)
  const masteryRecords = await db.mastery_records.findByUser(userId);
  const domains = await db.domains.findAll({ is_active: true });

  // For domains with no mastery record yet, assume score = 0
  const domainScores = domains.map(d => ({
    ...d,
    score: masteryRecords.find(m => m.domain_id === d.id)?.score_percent ?? 0,
  }));

  // 2. Emergency mode: ≤ 7 days remaining
  if (daysRemaining <= 7) {
    return generateEmergencyPlan(userId, examDate, daysRemaining, domainScores);
  }

  // 3. Calculate session allocation using inverse-weakness weighting
  // Reserve 1 mock exam every 7 study days
  const totalStudyDays = Math.floor(daysRemaining * (6 / 7)); // ~6 days/week
  const mockExamCount = Math.max(1, Math.floor(totalStudyDays / 7));
  const practicedays = totalStudyDays - mockExamCount;

  const totalWeakness = domainScores.reduce((s, d) => s + (100 - d.score), 0);
  const domainAllocations: Record<number, number> = {};

  for (const domain of domainScores) {
    const inverseScore = 100 - domain.score;
    const raw = totalWeakness > 0
      ? (inverseScore / totalWeakness) * practicedays
      : practicedays / domainScores.length;
    domainAllocations[domain.id] = Math.max(1, Math.round(raw));
  }

  // 4. Deactivate existing plan
  await db.study_plans.deactivateAll(userId);

  // 5. Create new plan
  const plan = await db.study_plans.create({
    user_id: userId,
    exam_date: profile.exam_date,
    days_remaining: daysRemaining,
    is_current: true,
    generation_trigger: null, // set to 'mock' when triggered by mock exam
    domain_allocations: domainAllocations,
  });

  // 6. Generate daily tasks
  const tasks = buildDailyTasks(
    plan.id,
    userId,
    today,
    examDate,
    domainAllocations,
    mockExamCount
  );

  await db.study_plan_tasks.bulkCreate(tasks);
}

function buildDailyTasks(
  planId: string,
  userId: string,
  startDate: Date,
  examDate: Date,
  domainAllocations: Record<number, number>,
  mockExamCount: number
): StudyPlanTask[] {
  const tasks: StudyPlanTask[] = [];
  const allocations = { ...domainAllocations };
  const domainQueue = Object.keys(allocations)
    .map(Number)
    .sort((a, b) => allocations[b] - allocations[a]);

  let currentDate = new Date(startDate);
  let weekNumber = 1;
  let dayInWeek = 0;
  let sessionNumber = 0;

  while (currentDate < examDate) {
    const dayOfWeek = currentDate.getDay();

    // Skip Fridays (index 5) as a recommended rest day in Saudi context
    if (dayOfWeek === 5) {
      currentDate.setDate(currentDate.getDate() + 1);
      if (dayOfWeek === 6) weekNumber++;
      continue;
    }

    sessionNumber++;
    dayInWeek++;

    // Every 7th session: insert mock exam task
    if (sessionNumber % 7 === 0 && mockExamCount > 0) {
      tasks.push({
        study_plan_id: planId,
        user_id: userId,
        domain_id: null,
        task_type: 'mock',
        scheduled_date: new Date(currentDate),
        scheduled_week: weekNumber,
        estimated_minutes: 120,
        status: 'pending',
        sort_order: tasks.length,
      });
    } else {
      // Pick domain with highest remaining allocation
      const topDomainId = domainQueue[0];
      if (topDomainId !== undefined && allocations[topDomainId] > 0) {
        tasks.push({
          study_plan_id: planId,
          user_id: userId,
          domain_id: topDomainId,
          task_type: 'practice',
          scheduled_date: new Date(currentDate),
          scheduled_week: weekNumber,
          estimated_minutes: 15,
          status: 'pending',
          sort_order: tasks.length,
        });
        allocations[topDomainId]--;
        // Re-sort queue
        domainQueue.sort((a, b) => allocations[b] - allocations[a]);
      }
    }

    currentDate.setDate(currentDate.getDate() + 1);
    if (dayInWeek === 6) {
      weekNumber++;
      dayInWeek = 0;
    }
  }

  return tasks;
}
```

**Study Plan Recalculation Trigger:**
After every mock exam submission, call `generateStudyPlan(userId)` with `generation_trigger = 'mock'`. The function deactivates the old plan and rebuilds it using updated mastery scores.

---

## 14. Readiness Score Logic

The readiness score is a single 0–100 number that acts as a confidence indicator, not a pass/fail prediction. It updates after every practice session and mock exam.

### Formula

```
INPUTS:
  diagnostic_score     — score from the first diagnostic attempt (fixed baseline)
  weighted_mastery     — domain mastery scores weighted by exam domain weights
  recent_mock_avg      — average of last 2 mock exam scores (if any taken)
  open_mistake_count   — count of unresolved mistakes in mistake_bank
  mock_exams_taken     — total number of submitted mock exams

STEP 1: Weighted mastery score
  weighted_mastery = Σ (mastery_records[d].score_percent × domains[d].exam_weight_percent / 100)
  for each active domain d

STEP 2: Raw readiness
  IF mock_exams_taken = 0:
    raw = 0.30 × diagnostic_score + 0.70 × weighted_mastery
  ELSE:
    raw = 0.15 × diagnostic_score
          + 0.45 × weighted_mastery
          + 0.40 × recent_mock_avg

STEP 3: Mistake bank penalty
  penalty = MIN(8, open_mistake_count × 0.2)
  -- 5 unresolved mistakes = -1 point; capped at -8 points total

STEP 4: Final score
  final_readiness = ROUND(CLAMP(raw - penalty, 0, 100), 2)

THRESHOLDS:
  < 50   → "low"    (red)   — needs significant work
  50–70  → "medium" (amber) — on the right track
  > 70   → "high"   (green) — approaching readiness
```

### TypeScript Implementation

```typescript
async function calculateReadinessScore(userId: string): Promise<number> {
  const [masteryRecords, domains, diagnosticAttempt, mockAttempts, mistakeCount] =
    await Promise.all([
      db.mastery_records.findByUser(userId),
      db.domains.findAll({ is_active: true }),
      db.attempts.findDiagnosticAttempt(userId),
      db.attempts.findByUserAndType(userId, 'mock', { status: 'submitted' }),
      db.mistake_bank.countActive(userId),
    ]);

  // Step 1: Weighted mastery
  let weightedMastery = 0;
  let totalWeight = 0;
  for (const domain of domains) {
    const record = masteryRecords.find(m => m.domain_id === domain.id);
    if (record && domain.exam_weight_percent > 0) {
      weightedMastery += record.score_percent * (domain.exam_weight_percent / 100);
      totalWeight += domain.exam_weight_percent;
    }
  }
  if (totalWeight > 0) weightedMastery = weightedMastery / (totalWeight / 100);

  const diagnosticScore = diagnosticAttempt?.score_percent ?? 0;

  // Step 2: Raw readiness
  let raw: number;
  if (mockAttempts.length === 0) {
    raw = 0.30 * diagnosticScore + 0.70 * weightedMastery;
  } else {
    const recentMocks = mockAttempts
      .sort((a, b) => new Date(b.submitted_at!).getTime() - new Date(a.submitted_at!).getTime())
      .slice(0, 2);
    const recentMockAvg = recentMocks.reduce((s, a) => s + a.score_percent, 0) / recentMocks.length;
    raw = 0.15 * diagnosticScore + 0.45 * weightedMastery + 0.40 * recentMockAvg;
  }

  // Step 3: Mistake penalty
  const penalty = Math.min(8, mistakeCount * 0.2);

  // Step 4: Clamp and round
  return Math.round(Math.max(0, Math.min(100, raw - penalty)) * 100) / 100;
}
```

---

## 15. Mastery Score Logic

Mastery is tracked per domain per user. It uses an exponential moving average to be responsive to recent performance without being volatile.

```typescript
async function upsertMasteryRecord(
  userId: string,
  domainId: number,
  session: {
    easy: { attempted: number; correct: number };
    medium: { attempted: number; correct: number };
    hard: { attempted: number; correct: number };
    sessionScore: number;
    isFirstRecord?: boolean;
  }
): Promise<void> {
  const existing = await db.mastery_records.findByUserDomain(userId, domainId);

  const totalAttempted =
    session.easy.attempted + session.medium.attempted + session.hard.attempted;
  const totalCorrect =
    session.easy.correct + session.medium.correct + session.hard.correct;

  let newScore: number;
  if (!existing || existing.questions_attempted === 0 || session.isFirstRecord) {
    // First record: set directly from session score
    newScore = session.sessionScore;
  } else {
    // Exponential moving average: 70% existing, 30% new session
    newScore = 0.70 * existing.score_percent + 0.30 * session.sessionScore;
  }

  await db.mastery_records.upsert({
    user_id: userId,
    domain_id: domainId,
    questions_attempted: (existing?.questions_attempted ?? 0) + totalAttempted,
    questions_correct: (existing?.questions_correct ?? 0) + totalCorrect,
    score_percent: Math.round(newScore * 100) / 100,
    easy_attempted: (existing?.easy_attempted ?? 0) + session.easy.attempted,
    easy_correct: (existing?.easy_correct ?? 0) + session.easy.correct,
    medium_attempted: (existing?.medium_attempted ?? 0) + session.medium.attempted,
    medium_correct: (existing?.medium_correct ?? 0) + session.medium.correct,
    hard_attempted: (existing?.hard_attempted ?? 0) + session.hard.attempted,
    hard_correct: (existing?.hard_correct ?? 0) + session.hard.correct,
    last_practice_at: new Date(),
    last_updated_at: new Date(),
  });
}
```

**SQL upsert:**
```sql
INSERT INTO mastery_records (
  user_id, domain_id, questions_attempted, questions_correct, score_percent,
  easy_attempted, easy_correct, medium_attempted, medium_correct,
  hard_attempted, hard_correct, last_practice_at, last_updated_at
)
VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, NOW(), NOW())
ON CONFLICT (user_id, domain_id) DO UPDATE
  SET questions_attempted = EXCLUDED.questions_attempted,
      questions_correct   = EXCLUDED.questions_correct,
      score_percent       = EXCLUDED.score_percent,
      easy_attempted      = EXCLUDED.easy_attempted,
      easy_correct        = EXCLUDED.easy_correct,
      medium_attempted    = EXCLUDED.medium_attempted,
      medium_correct      = EXCLUDED.medium_correct,
      hard_attempted      = EXCLUDED.hard_attempted,
      hard_correct        = EXCLUDED.hard_correct,
      last_practice_at    = NOW(),
      last_updated_at     = NOW();
```

---

## 16. Weakness Detection Logic

```typescript
async function getWeaknessMap(userId: string): Promise<DomainWeakness[]> {
  const [masteryRecords, domains] = await Promise.all([
    db.mastery_records.findByUser(userId),
    db.domains.findAll({ is_active: true }),
  ]);

  const result = domains.map(domain => {
    const record = masteryRecords.find(m => m.domain_id === domain.id);
    const score = record?.score_percent ?? 0;

    return {
      domain_id: domain.id,
      domain_name_ar: domain.name_ar,
      score_percent: score,
      status: score < 40 ? 'critical' : score < 60 ? 'weak' : score < 75 ? 'adequate' : 'strong',
      questions_attempted: record?.questions_attempted ?? 0,
      has_data: (record?.questions_attempted ?? 0) > 0,
    };
  });

  // Sort: weakest first, then no-data domains
  return result.sort((a, b) => {
    if (!a.has_data && b.has_data) return 1;
    if (a.has_data && !b.has_data) return -1;
    return a.score_percent - b.score_percent;
  });
}
```

**Weakness classification thresholds:**

| Score Range | Status | Color | Priority in Study Plan |
|---|---|---|---|
| 0–39 | `critical` | Red | Highest — first in study plan |
| 40–59 | `weak` | Amber | High |
| 60–74 | `adequate` | Yellow | Medium |
| 75–100 | `strong` | Green | Low (minimum 1 session per week) |

**Trigger for study plan recalculation:** When a mock exam completion causes any domain to drop from `adequate` or `strong` to `weak` or `critical`, the study plan regenerates automatically in the same transaction as mock exam scoring.

---

## 17. Admin Content Management Logic

### Question Lifecycle

```
draft → published → archived
         ↑
  (can return to draft from published if no attempt_answers reference it)
```

**Archiving rule:** A question with `attempt_answers` referencing it cannot be deleted — only archived. Archived questions are excluded from new sessions but their historical answers remain intact.

**Preview mode:** The admin receives the question exactly as a learner would see it (choices shuffled, no `is_correct` flag, no `explanation` visible). This is a client-side transformation — the API returns the full question object only to admin roles.

### Domain Weight Validation

When admin updates `exam_weight_percent` on domains:

```sql
-- After any update to domains.exam_weight_percent,
-- verify total weight doesn't exceed 100% (advisory check, not blocking)
CREATE OR REPLACE FUNCTION check_domain_weight_total()
RETURNS TRIGGER AS $$
DECLARE v_total NUMERIC;
BEGIN
  SELECT SUM(exam_weight_percent) INTO v_total
  FROM domains WHERE is_active = TRUE;

  IF v_total > 100.01 THEN
    RAISE EXCEPTION 'Active domain weights total % exceeds 100%%', v_total;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_check_domain_weights
  AFTER INSERT OR UPDATE ON domains
  FOR EACH ROW EXECUTE FUNCTION check_domain_weight_total();
```

---

## 18. Required API Routes / Server Actions

All routes use Next.js App Router. Routes in `/app/api/` are HTTP endpoints for compatibility. Server Actions in `actions/` are called directly from Server Components.

### Auth / Profile

```
POST   /api/profile                → create profile after signup (called by webhook or client)
GET    /api/profile                → get authenticated user's profile
PATCH  /api/profile                → update name, exam_date, subject_id
GET    /api/profile/diagnostic-gate → returns { completed: boolean } — used by middleware
```

### Diagnostic

```
POST   /api/diagnostic/start       → validate no in-progress diagnostic, create attempt, return questions
POST   /api/diagnostic/answer      → save single answer (no feedback returned)
POST   /api/diagnostic/submit      → score attempt, update mastery, generate plan, return results
GET    /api/diagnostic/results     → fetch results of completed diagnostic attempt
```

### Practice

```
POST   /api/practice/start         → { domain_id } → create attempt, return questions
POST   /api/practice/answer        → { attempt_id, question_id, choice_id, time_spent }
                                     → returns { is_correct, correct_choice_id, explanation }
POST   /api/practice/complete      → { attempt_id } → score session, update mastery + readiness
GET    /api/practice/domains       → list domains ordered by user's mastery score (weakest first)
```

### Mistake Bank

```
GET    /api/mistakes               → list active mistakes with filters (domain, difficulty)
GET    /api/mistakes/count         → count of active mistakes (for dashboard chip)
POST   /api/mistakes/retry/start   → { domain_id? } → create mistake_retry attempt
POST   /api/mistakes/retry/answer  → same interface as practice answer
POST   /api/mistakes/retry/complete → score session, update mistake entries
```

### Mock Exam

```
POST   /api/mock/start             → { exam_id } → validate no active mock, create attempt
POST   /api/mock/answer            → { attempt_id, question_id, choice_id } → save, no feedback
POST   /api/mock/submit            → score attempt, update mastery + readiness, trigger plan recalc
POST   /api/mock/expire            → auto-submit expired exams (called on each mock page load)
GET    /api/mock/:attemptId/results → full results with domain breakdown
GET    /api/mock/:attemptId/review  → all questions with correct answers + explanations (post-submit only)
```

### Study Plan

```
POST   /api/study-plan/generate    → generate or regenerate plan (idempotent)
GET    /api/study-plan             → current plan with summary
GET    /api/study-plan/week        → tasks for current week
PATCH  /api/study-plan/tasks/:id   → { status: 'completed' | 'skipped' }
```

### Weakness Analysis

```
GET    /api/weakness               → domain weakness map for current user
GET    /api/weakness/history       → mastery_records + readiness_snapshots for chart
```

### Admin

```
GET    /api/admin/questions        → list with filters (status, domain, difficulty)
POST   /api/admin/questions        → create question (status: draft)
GET    /api/admin/questions/:id    → get single question (all fields, including choices)
PATCH  /api/admin/questions/:id    → update question fields
PATCH  /api/admin/questions/:id/publish   → change status to published (triggers DB validation)
PATCH  /api/admin/questions/:id/archive   → change status to archived
DELETE /api/admin/questions/:id    → only if status = draft and no attempt_answers

GET    /api/admin/domains          → list all domains
POST   /api/admin/domains          → create domain
PATCH  /api/admin/domains/:id      → update domain (name, weight, question_count)

GET    /api/admin/skills           → list with domain filter
POST   /api/admin/skills           → create skill
PATCH  /api/admin/skills/:id       → update skill

GET    /api/admin/users            → list profiles with filters
PATCH  /api/admin/users/:id        → activate/deactivate
GET    /api/admin/users/:id/progress → mastery records + readiness for a specific user

GET    /api/admin/exams            → list exam templates
PATCH  /api/admin/exams/:id        → update exam configuration

GET    /api/admin/metrics          → platform-wide stats (counts, averages)
```

---

## 19. Validation Rules

### At the Database Layer (enforced by triggers or constraints)

| Rule | Enforcement |
|---|---|
| Max 4 choices per question | `trg_max_choices` trigger |
| Exactly 1 correct choice | `trg_single_correct` trigger |
| Question needs 4 choices and 1 correct before publish | `trg_validate_before_publish` trigger |
| `submitted_at` required when status = 'submitted' | CHECK constraint on `attempts` |
| Practice attempts must have `domain_id` | CHECK constraint on `attempts` |
| Diagnostic/mock attempts must have `exam_id` | CHECK constraint on `attempts` |
| `consecutive_correct_count >= 0` | CHECK constraint on `mistake_bank` |
| `questions_correct <= questions_attempted` | CHECK constraint on `mastery_records` |
| Domain weight sum ≤ 100 | `trg_check_domain_weights` trigger |
| One active study plan per user | Partial unique index on `study_plans` |
| Score percent: 0–100 range | CHECK constraints on all score columns |

### At the API Layer (enforced by server-side validation using Zod)

| Rule | Location |
|---|---|
| `exam_date` must be a future date at registration | `POST /api/profile` |
| Only one in-progress diagnostic at a time | `POST /api/diagnostic/start` |
| Cannot submit answers to a non-`in_progress` attempt | All answer endpoints |
| Cannot access dashboard until `diagnostic_completed = true` | Next.js middleware |
| Mock exam cannot start if another mock is `in_progress` | `POST /api/mock/start` |
| `selected_choice_id` must belong to the referenced `question_id` | All answer endpoints |
| Admin-only endpoints check `user_roles` for admin or content_editor role | All `/api/admin/` routes |
| `exam_date` is required before study plan generation | `POST /api/study-plan/generate` |

### Zod Schema Examples

```typescript
// Practice answer submission
const practiceAnswerSchema = z.object({
  attempt_id: z.string().uuid(),
  question_id: z.string().uuid(),
  selected_choice_id: z.string().uuid(),
  time_spent_seconds: z.number().int().min(0).max(3600),
});

// Profile update
const profileUpdateSchema = z.object({
  full_name: z.string().min(2).max(100).optional(),
  exam_date: z.string().date().refine(
    d => new Date(d) > new Date(),
    { message: 'exam_date must be a future date' }
  ).optional(),
  subject_id: z.number().int().positive().optional(),
});

// New question (admin)
const createQuestionSchema = z.object({
  domain_id: z.number().int().positive(),
  skill_id: z.number().int().positive(),
  subject_id: z.number().int().positive().optional(),
  question_text: z.string().min(10).max(2000),
  explanation: z.string().max(2000).optional(),
  source_note: z.string().max(500).optional(),
  difficulty: z.enum(['easy', 'medium', 'hard']),
  choices: z.array(z.object({
    choice_index: z.number().int().min(1).max(4),
    choice_text: z.string().min(1).max(500),
    is_correct: z.boolean(),
  })).length(4),
});
```

---

## 20. Seed Data

```sql
-- ============================================================
-- ROLES
-- ============================================================
INSERT INTO roles (name, description) VALUES
  ('learner',        'Teacher or graduate preparing for the license exam'),
  ('admin',          'Full platform administrator'),
  ('center_admin',   'Training center manager'),
  ('content_editor', 'Creates and reviews questions');

-- ============================================================
-- SUBJECTS
-- ============================================================
INSERT INTO subjects (name_ar, name_en, code, sort_order) VALUES
  ('رياضيات',        'Mathematics',           'MATH', 1),
  ('لغة عربية',     'Arabic Language',       'ARAB', 2),
  ('علوم',           'Science',               'SCI',  3),
  ('اجتماعيات',     'Social Studies',        'SOC',  4),
  ('تربية إسلامية', 'Islamic Education',     'ISL',  5),
  ('حاسب آلي',      'Computer Science',      'CS',   6),
  ('لغة إنجليزية',  'English Language',      'ENG',  7),
  ('تربية بدنية',   'Physical Education',    'PE',   8);

-- ============================================================
-- DOMAINS (Professional Teacher License Exam)
-- Weights sum to 100%
-- ============================================================
INSERT INTO domains (name_ar, name_en, description_ar, exam_weight_percent, diagnostic_question_count, sort_order) VALUES
  (
    'التخطيط للتدريس',
    'Lesson Planning',
    'يشمل صياغة الأهداف التعليمية واختيار الاستراتيجيات والمواد التعليمية وبناء خطط الدروس',
    20.00, 10, 1
  ),
  (
    'تنفيذ التدريس وإدارة الصف',
    'Teaching Implementation & Classroom Management',
    'يشمل تطبيق الاستراتيجيات التدريسية وإدارة بيئة التعلم وضبط السلوك الصفي',
    25.00, 12, 2
  ),
  (
    'التقييم والقياس التربوي',
    'Educational Assessment & Measurement',
    'يشمل أساليب التقييم وأدواته وتفسير النتائج واستخدامها في تطوير التعلم',
    20.00, 10, 3
  ),
  (
    'البيئة التعليمية والمشاركة المجتمعية',
    'Learning Environment & Community Engagement',
    'يشمل تهيئة البيئة الصفية الإيجابية والتواصل مع أولياء الأمور والمجتمع',
    15.00, 8, 4
  ),
  (
    'التطوير المهني والإبداع التربوي',
    'Professional Development & Educational Innovation',
    'يشمل التطوير المهني المستمر والبحث التربوي والإبداع في التدريس',
    20.00, 10, 5
  );

-- ============================================================
-- SKILLS (sample — 2 per domain)
-- ============================================================
INSERT INTO skills (domain_id, name_ar, name_en, sort_order) VALUES
  -- Domain 1: Lesson Planning
  (1, 'صياغة الأهداف التعليمية', 'Writing Learning Objectives', 1),
  (1, 'اختيار الاستراتيجيات التدريسية', 'Selecting Teaching Strategies', 2),
  -- Domain 2: Teaching & Classroom Management
  (2, 'إدارة وقت الحصة', 'Time Management in Class', 1),
  (2, 'أساليب ضبط السلوك', 'Behavior Management Techniques', 2),
  -- Domain 3: Assessment
  (3, 'بناء أدوات التقييم', 'Building Assessment Tools', 1),
  (3, 'تفسير نتائج التقييم', 'Interpreting Assessment Results', 2),
  -- Domain 4: Learning Environment
  (4, 'تهيئة بيئة التعلم', 'Preparing the Learning Environment', 1),
  (4, 'التواصل مع أولياء الأمور', 'Parent Communication', 2),
  -- Domain 5: Professional Development
  (5, 'التأمل التربوي', 'Educational Reflection', 1),
  (5, 'تطبيق نظريات التعلم', 'Applying Learning Theories', 2);

-- ============================================================
-- EXAM TEMPLATES
-- ============================================================
INSERT INTO exams (title_ar, title_en, exam_type, time_limit_minutes, total_questions, domain_config) VALUES
  (
    'الاختبار التشخيصي',
    'Diagnostic Assessment',
    'diagnostic',
    60,
    50,
    '[
      {"domain_id": 1, "question_count": 10},
      {"domain_id": 2, "question_count": 12},
      {"domain_id": 3, "question_count": 10},
      {"domain_id": 4, "question_count": 8},
      {"domain_id": 5, "question_count": 10}
    ]'::jsonb
  ),
  (
    'الاختبار التجريبي الكامل',
    'Full Mock Exam',
    'mock',
    120,
    100,
    '[
      {"domain_id": 1, "question_count": 20},
      {"domain_id": 2, "question_count": 25},
      {"domain_id": 3, "question_count": 20},
      {"domain_id": 4, "question_count": 15},
      {"domain_id": 5, "question_count": 20}
    ]'::jsonb
  );

-- ============================================================
-- SAMPLE QUESTIONS (10 questions with full choices + explanations)
-- Note: created_by references a real admin UUID at migration time.
-- In seed scripts, use the seeded admin user's UUID.
-- Below uses a placeholder UUID; replace with actual admin profile ID.
-- ============================================================

-- For seed purposes, we create questions with status = 'published'
-- and bypass the trigger by setting all 4 choices first.
-- In production, choices are inserted before status is changed to published.

-- Q1: التخطيط — Easy
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    1, 1,
    'ما المقصود بالأهداف السلوكية في التخطيط للتدريس؟',
    'الأهداف السلوكية هي أهداف تعليمية محددة وقابلة للقياس والملاحظة، تصف ما يُتوقع أن يكون الطالب قادراً على أدائه بعد انتهاء الدرس. تتميز بالتحديد والقابلية للقياس والواقعية والارتباط بالزمن.',
    'easy',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'الأهداف التي تصف سلوك المعلم داخل الفصل', FALSE),
  (2, 'الأهداف التي تصف الأداء المتوقع من الطالب بصورة قابلة للقياس', TRUE),
  (3, 'الأهداف التي تركز على محتوى الكتاب المدرسي فقط', FALSE),
  (4, 'الأهداف العامة بعيدة المدى للمنهج الدراسي', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q2: التقييم — Medium
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    3, 5,
    'أيٌّ من الأدوات التالية يُعدّ أداة تقييم أصيل (Authentic Assessment)؟',
    'التقييم الأصيل يقيس قدرات الطالب في سياقات حقيقية وذات معنى. ملف الإنجاز يوثّق تطور أداء الطالب عبر الزمن ويتضمن أعمالاً حقيقية، وهو من أبرز أدوات التقييم الأصيل على عكس الاختبارات التقليدية.',
    'medium',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'اختبار الخيارات المتعددة التقليدي', FALSE),
  (2, 'الاختبار التحريري في نهاية الفصل', FALSE),
  (3, 'ملف إنجاز الطالب (Portfolio)', TRUE),
  (4, 'الاختبار الشفهي القصير', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q3: إدارة الصف — Easy
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    2, 4,
    'ما أفضل استراتيجية للتعامل مع طالب يُعطّل سير الدرس باستمرار؟',
    'التواصل الخاص مع الطالب بعد انتهاء الدرس يمنحه مساحة للتعبير دون إحراج أمام زملائه، ويساعد المعلم على فهم الأسباب الكامنة وراء السلوك المزعج، مما يمكّن من إيجاد حلول فعّالة ومستدامة.',
    'easy',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'إخراجه من الفصل فوراً وإرسال تقرير للإدارة', FALSE),
  (2, 'مناقشته بشكل خاص بعد انتهاء الدرس لفهم سبب سلوكه', TRUE),
  (3, 'تجاهله تماماً والاستمرار في الشرح', FALSE),
  (4, 'مكافأة بقية الطلاب أمامه لإشعاره بالذنب', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q4: التطوير المهني — Medium
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    5, 9,
    'أيٌّ من الممارسات التالية يُعدّ من أساليب التطوير المهني التأملي للمعلم؟',
    'التطوير المهني التأملي يعني قيام المعلم بتحليل ممارساته التدريسية بصورة نقدية ومنهجية. كتابة اليوميات التأملية من أبرز الأدوات التي تعزز هذا النوع من التطوير لأنها تُوثّق التجارب وتحلّلها بغرض التحسين.',
    'medium',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'حضور ورش العمل الرسمية الإجبارية فقط', FALSE),
  (2, 'كتابة اليوميات التأملية وتحليل التجارب الصفية', TRUE),
  (3, 'الاطلاع على نتائج الطلاب في الاختبارات الدورية', FALSE),
  (4, 'تطبيق خطط الدراسة المقررة من الإدارة حرفياً', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q5: البيئة التعليمية — Easy
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    4, 7,
    'ما المقصود بمبدأ التعلم الفارق (Differentiated Learning)؟',
    'التعلم الفارق استراتيجية تعليمية تهدف إلى تلبية الاحتياجات التعليمية المتنوعة للطلاب من خلال تنويع أساليب التدريس والمحتوى وأدوات التقييم داخل نفس بيئة التعلم، مع مراعاة الفروق الفردية.',
    'easy',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'تعليم كل طالب بمنهج مختلف تماماً عن الآخرين', FALSE),
  (2, 'التكيّف مع احتياجات الطلاب المتنوعة داخل نفس الصف', TRUE),
  (3, 'تقسيم الطلاب إلى مجموعات دائمة حسب مستوى الذكاء', FALSE),
  (4, 'تبسيط المحتوى بالقدر نفسه لجميع الطلاب', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q6: التخطيط — Medium
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    1, 1,
    'ما الفرق الجوهري بين الهدف العام والهدف الإجرائي في التخطيط للتدريس؟',
    'الهدف العام هو توجه تعليمي واسع وبعيد المدى مثل "تنمية التفكير الناقد"، بينما الهدف الإجرائي محدد وقابل للقياس مثل "أن يحلّ الطالب ثلاث مسائل رياضية خلال عشر دقائق بدقة 80%".',
    'medium',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'الهدف العام أكثر تفصيلاً وقابلية للقياس من الهدف الإجرائي', FALSE),
  (2, 'الهدف الإجرائي قابل للقياس والملاحظة بينما الهدف العام بعيد المدى وشامل', TRUE),
  (3, 'الهدف الإجرائي يُحدده المشرف التربوي فقط', FALSE),
  (4, 'لا يوجد فرق حقيقي بين المصطلحين في التطبيق الفعلي', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q7: التقييم — Hard
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    3, 5,
    'ما الفرق بين الصدق والثبات في القياس التربوي؟',
    'الصدق (Validity) يعني أن الاختبار يقيس فعلاً ما أُعدّ لقياسه. الثبات (Reliability) يعني أن النتائج مستقرة ومتسقة عند تكرار الاختبار في ظروف مماثلة. يمكن أن يكون الاختبار ثابتاً دون أن يكون صادقاً، لكن الاختبار الصادق لا بد أن يكون ثابتاً.',
    'hard',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'الصدق يقيس الاتساق والثبات يقيس الدقة', FALSE),
  (2, 'الصدق يعني قياس ما صُمم القياس لقياسه، والثبات يعني الحصول على نتائج متسقة عند التكرار', TRUE),
  (3, 'الصدق والثبات مفهوم واحد بمسميين مختلفين', FALSE),
  (4, 'الثبات أهم من الصدق في جميع حالات القياس التربوي', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q8: إدارة الصف — Medium
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    2, 3,
    'ما أنسب ترتيب لمقاعد الطلاب لتعزيز التعلم التعاوني؟',
    'ترتيب المقاعد في مجموعات صغيرة (4–6 طلاب) يسهّل التفاعل المباشر والعمل الجماعي، وهو الأكثر ملاءمةً لاستراتيجيات التعلم التعاوني لأنه يُتيح لكل طالب الرؤية والتواصل المباشر مع زملاء المجموعة.',
    'medium',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'صفوف متوازية تقليدية تواجه السبورة', FALSE),
  (2, 'الشكل الحدوي (U-shape) حول المعلم', FALSE),
  (3, 'مجموعات صغيرة متجاورة (4–6 طلاب)', TRUE),
  (4, 'دائرة واحدة كبيرة تضم جميع طلاب الفصل', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q9: التطوير المهني — Hard
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    5, 10,
    'وفقاً لنظرية فيغوتسكي، ما دور المعلم الأساسي في منطقة التطور المحتمل (ZPD)؟',
    'منطقة التطور المحتمل (Zone of Proximal Development) هي الفجوة بين ما يستطيع الطالب فعله بمفرده وما يستطيع تحقيقه بمساعدة خبير. دور المعلم هو تقديم الدعم المؤقت (السقالات التعليمية – Scaffolding) الذي يمكّن الطالب من التطور حتى يصبح مستقلاً تدريجياً.',
    'hard',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'تقديم المعرفة النهائية المكتملة للطالب مباشرةً', FALSE),
  (2, 'توفير الدعم المؤقت (Scaffolding) حتى يتمكن الطالب من الأداء بمفرده', TRUE),
  (3, 'اختبار الطالب حصراً في حدود ما تعلّمه مسبقاً', FALSE),
  (4, 'إتاحة الحرية الكاملة للطالب دون أي تدخل', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Q10: البيئة التعليمية — Medium
WITH q AS (
  INSERT INTO questions (domain_id, skill_id, question_text, explanation, difficulty, status, created_by)
  VALUES (
    4, 7,
    'ما أبرز تطبيقات نظرية الذكاءات المتعددة لهوارد غاردنر داخل الفصل الدراسي؟',
    'نظرية غاردنر تقترح أن الذكاء ليس موحداً بل يشمل أنماطاً متعددة (لغوي، منطقي رياضي، بصري مكاني، حركي، موسيقي، اجتماعي، ذاتي، طبيعي). تطبيقها يعني تنويع الأنشطة والتقييمات لمخاطبة هذه الأنماط المختلفة وعدم الاقتصار على نمط واحد.',
    'medium',
    'draft',
    (SELECT id FROM profiles WHERE email = 'admin@rukhsati.sa' LIMIT 1)
  ) RETURNING id
)
INSERT INTO question_choices (question_id, choice_index, choice_text, is_correct)
SELECT q.id, c.choice_index, c.choice_text, c.is_correct FROM q,
(VALUES
  (1, 'التركيز على الذكاء اللغوي والرياضي لأنهما الأساس', FALSE),
  (2, 'تنويع الأنشطة والتقييمات لمخاطبة الأنماط المتعددة للذكاء', TRUE),
  (3, 'تصنيف الطلاب وفق نتائجهم في اختبارات IQ المعيارية', FALSE),
  (4, 'التخلي عن التقييم القياسي والاعتماد على الملاحظة فقط', FALSE)
) AS c(choice_index, choice_text, is_correct);

-- Now publish all seeded questions (triggers will validate)
UPDATE questions SET status = 'published' WHERE status = 'draft'
  AND created_at > NOW() - INTERVAL '1 minute';
```

---

## 21. Security Considerations

**1. Diagnostic gate — defense in depth.**
The `diagnostic_completed` flag is checked at three independent layers: Next.js middleware (before page render), server action entry point (before any data access), and RLS policy on `mastery_records` and `study_plans`. All three must pass. Bypassing one does not bypass the others.

**2. Score manipulation prevention.**
`score_percent`, `correct_answers`, `mastery_records.score_percent`, and `profiles.current_readiness_score` are never accepted as client inputs. They are always calculated server-side after the attempt is submitted. The client submits only `question_id`, `selected_choice_id`, and `time_spent_seconds`. Everything else is computed.

**3. Answer leakage prevention.**
The `is_correct` field on `question_choices` is not returned in any learner-facing API response. The question selection query returns only `id`, `question_text`, and for choices: `choice_index` and `choice_text`. The correct answer is determined server-side by querying `is_correct = TRUE`.

**4. Attempt ownership validation.**
Every answer submission endpoint verifies that the `attempt_id` belongs to the authenticated user before accepting the answer. This check happens via a JOIN in the server query, not a separate lookup that could race.

**5. Mock exam timer authority.**
The server calculates `expired_at` at attempt creation and persists it. The client timer is display-only. The server re-checks `expired_at` on every answer submission. A client that sends answers after `expired_at` receives an error and the attempt is auto-submitted with answers received up to that point.

**6. Admin role isolation.**
Admin and content_editor roles are never set by the user. They are only set via direct database operation (during setup) or via an admin API call that itself requires an existing admin role. The `handle_new_user` trigger only assigns the `learner` role.

**7. SQL injection.**
All queries use parameterized statements via the Supabase client or Drizzle ORM. No raw string interpolation in any query path.

**8. JSONB column sanitization.**
`domain_scores`, `domain_config`, and `domain_allocations` are only written by server-side calculation functions, never directly from client input. Incoming JSONB from admin is validated against Zod schemas before insertion.

---

## 22. Scalability Considerations

**Phase 1 (0–1,000 users):** Supabase free tier is sufficient. All computation is synchronous in server actions. No queues needed.

**Phase 2 (1,000–10,000 users):**
- Move readiness score calculation to a Supabase Edge Function or a Next.js API route with background processing
- Add a `pg_cron` job to expire in-progress mock exams that have passed their `expired_at` timestamp and were never explicitly submitted
- Consider connection pooling via Supabase's built-in pooler (PgBouncer is included)

**Phase 3 (10,000+ users):**
- Question bank grows: partition `attempt_answers` by `created_at` range
- `activity_events` table will become very large — add a retention policy (90 days) and archive older records
- Separate read replica for analytics queries (weakness analysis, admin metrics) from write replica for active sessions
- Cache `domains` and `skills` tables in application memory (they change rarely — admin only)

**Schema choices that support scale:**
- `domain_scores` JSONB on `attempts` means domain breakdown reads never need to join `attempt_answers` for result display
- `current_readiness_score` on `profiles` means the dashboard reads a single column, not a computed aggregate
- Partial indexes on frequently filtered subsets (`status = 'in_progress'`, `is_resolved = FALSE`) keep index size small

---

## 23. Final Build Order for Backend

Ordered strictly. Each item must be complete and tested before starting the next.

**Stage 1 — Database Foundation**

| Step | Task |
|---|---|
| 1 | Run schema SQL: all enums, tables, constraints, triggers |
| 2 | Run seed SQL: roles, subjects, domains, skills, exam templates |
| 3 | Run seed questions (10 questions with choices) |
| 4 | Configure RLS: enable RLS and add all policies |
| 5 | Configure indexes |
| 6 | Verify `trg_validate_before_publish` and `trg_single_correct` triggers manually |

**Stage 2 — Auth & Profile Layer**

| Step | Task |
|---|---|
| 7 | Configure Supabase Auth (email/password, disable OAuth for MVP) |
| 8 | Deploy `handle_new_user` trigger on `auth.users` |
| 9 | Implement `POST /api/profile` — complete profile with exam_date, subject_id |
| 10 | Implement `GET /api/profile` |
| 11 | Implement `PATCH /api/profile` |
| 12 | Implement Next.js middleware: check `diagnostic_completed`, redirect to `/diagnostic/start` |

**Stage 3 — Diagnostic Engine**

| Step | Task |
|---|---|
| 13 | Implement `POST /api/diagnostic/start` — question selection algorithm |
| 14 | Implement `POST /api/diagnostic/answer` — save answer, no feedback |
| 15 | Implement `POST /api/diagnostic/submit` — scoring, mastery update, profile update, plan generation, readiness snapshot |
| 16 | Implement `GET /api/diagnostic/results` |
| 17 | Test full diagnostic flow end-to-end with seed questions |

**Stage 4 — Mastery & Readiness Engines**

| Step | Task |
|---|---|
| 18 | Implement `upsertMasteryRecord()` utility |
| 19 | Implement `calculateReadinessScore()` utility |
| 20 | Implement `saveReadinessSnapshot()` utility |
| 21 | Integrate these into diagnostic submit (Step 15 depends on them) |
| 22 | Implement `GET /api/weakness` |

**Stage 5 — Practice Sessions**

| Step | Task |
|---|---|
| 23 | Implement `GET /api/practice/domains` |
| 24 | Implement `POST /api/practice/start` with difficulty distribution logic |
| 25 | Implement `POST /api/practice/answer` with immediate feedback return |
| 26 | Implement `POST /api/practice/complete` — mastery update, mistake bank update, readiness update |

**Stage 6 — Mistake Bank**

| Step | Task |
|---|---|
| 27 | Integrate `processMistakeBankEntry()` into `POST /api/practice/answer` |
| 28 | Implement `GET /api/mistakes` and `GET /api/mistakes/count` |
| 29 | Implement `POST /api/mistakes/retry/start` |
| 30 | Implement `POST /api/mistakes/retry/answer` with `processMistakeRetryAnswer()` |
| 31 | Implement `POST /api/mistakes/retry/complete` |

**Stage 7 — Study Plan**

| Step | Task |
|---|---|
| 32 | Implement `generateStudyPlan()` utility |
| 33 | Integrate plan generation into diagnostic submit (Step 15) |
| 34 | Implement `GET /api/study-plan` |
| 35 | Implement `GET /api/study-plan/week` |
| 36 | Implement `PATCH /api/study-plan/tasks/:id` |

**Stage 8 — Mock Exam**

| Step | Task |
|---|---|
| 37 | Implement `POST /api/mock/start` |
| 38 | Implement `POST /api/mock/answer` |
| 39 | Implement `POST /api/mock/submit` with mastery update, readiness update, study plan recalculation |
| 40 | Implement `POST /api/mock/expire` auto-submit logic |
| 41 | Implement `GET /api/mock/:id/results` |
| 42 | Implement `GET /api/mock/:id/review` |

**Stage 9 — Admin APIs**

| Step | Task |
|---|---|
| 43 | Implement admin role middleware check |
| 44 | Implement question CRUD (`GET`, `POST`, `PATCH`, publish, archive) |
| 45 | Implement domain and skill management APIs |
| 46 | Implement user management APIs |
| 47 | Implement `GET /api/admin/metrics` |

**Stage 10 — Hardening**

| Step | Task |
|---|---|
| 48 | Add Zod validation to every API route input |
| 49 | Add `pg_cron` job for expired mock exam auto-submit (runs every 5 minutes) |
| 50 | Audit all RLS policies with a non-admin test account |
| 51 | Confirm `diagnostic_completed = false` blocks all learner data routes |
| 52 | Load test diagnostic submit with 50 concurrent users |

---

*End of Phase 3 Technical Design Document. Ready for Phase 4: Frontend implementation.*

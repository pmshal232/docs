# 6. AI Features

## AI Architecture Overview

The platform integrates AI across three user-facing personas and one platform-internal layer:

```
┌─────────────────────────────────────────────────────────┐
│                    AI Orchestration Layer                │
│  (OpenAI GPT-4o API + Custom Fine-tuned Models)         │
├───────────────┬──────────────────┬──────────────────────┤
│ AI Student    │  AI Teacher      │  AI Parent           │
│ Coach         │  Assistant       │  Advisor             │
├───────────────┴──────────────────┴──────────────────────┤
│              CERE Engine (Central Exam Readiness)        │
│         (Custom ML Models + BKT + IRT algorithms)       │
└─────────────────────────────────────────────────────────┘
```

All AI features are:
- **Arabic-first:** Responses generated in Arabic (MSA with Saudi colloquial fallback).
- **Age-appropriate:** Language calibrated for Grades 3–6 (8–12 years old).
- **Contextually aware:** Each AI persona accesses only the data relevant to its role.
- **Safe by design:** Content filtered through an education-safe guardrail layer.

---

## 6.1 AI Student Coach

### Purpose
An always-available AI learning companion that helps students understand why they got a question wrong, explains concepts in simple language, and guides them to the next learning step — without doing the work for them.

### Interface
- Embedded chat widget in all practice and exam screens.
- Activated manually (by student clicking "Ask Coach") or automatically (after 2 incorrect attempts on the same question).
- Text-based responses with optional math formula rendering.
- Optional text-to-speech (Arabic audio) for accessibility.

### Core Capabilities

#### 6.1.1 Explain Mistakes
**Trigger:** Student answers incorrectly and clicks "Why was I wrong?"

**Process:**
1. System sends to AI: `{question_text, student_answer, correct_answer, skill_tag, student_grade_level}`
2. AI generates a 3-part explanation:
   - What the correct answer is.
   - Why the student's answer is incorrect (identifies the specific misconception).
   - The concept or rule they need to remember.
3. Response is limited to 100 words, using simple Arabic vocabulary.

**Example Response:**
> "الإجابة الصحيحة هي 48. قسمت 144 على 4 وليس على 3 — لاحظ أن المسألة تقول 'تقسم على 3 مجموعات'. في المرة القادمة، اقرأ المسألة مرتين للتأكد من الرقم الصحيح للقسمة."

---

#### 6.1.2 Simplify Concepts
**Trigger:** Student clicks "Explain this concept" on any topic.

**Process:**
1. AI retrieves the skill tag and associated concept summary.
2. Generates a grade-appropriate explanation using one of: analogy, real-world example, step-by-step breakdown.
3. Includes a worked example.

**Personalization:** If the student has made the same type of error before, the AI references it: "You've struggled with this a few times — let me explain it differently."

---

#### 6.1.3 Generate Similar Questions
**Trigger:** Student clicks "Give me another question like this."

**Process:**
1. AI receives the question template and skill tag.
2. Generates a structurally identical question with different numbers/names/context.
3. Question is validated against curriculum standards before serving.
4. Answer and explanation pre-generated for instant feedback.

**Quality Control:** All AI-generated questions pass through a rule-based validator that checks:
- Numerical consistency (no impossible math).
- Grade-appropriate vocabulary.
- Correct answer format.

---

#### 6.1.4 Create Micro-Lessons
**Trigger:** Student says "Teach me [topic]" or the system detects 3+ consecutive wrong answers on a skill.

**Process:**
1. AI assembles a 5-slide micro-lesson:
   - Slide 1: What is this concept? (definition + real-world hook)
   - Slide 2: The rule or formula.
   - Slide 3: Worked example (step-by-step).
   - Slide 4: Common mistakes to avoid.
   - Slide 5: Practice question with hints.
2. Lesson rendered as interactive cards within the app.
3. Completion tracked and credited to the student's study plan.

---

#### 6.1.5 Recommend Next Steps
**Trigger:** End of every practice session.

**Process:**
1. AI reviews the session performance data.
2. Generates a personalized "What to do next" recommendation:
   - If session was strong: advance to next skill in study plan.
   - If session was weak: repeat with different questions, or invoke a micro-lesson.
   - If student is near a milestone: motivate with streak/badge information.

**Output Example:**
> "أحسنت! حصلت على 8 من 10 في جلسة اليوم. الضرب المتعدد الأرقام أصبح أقوى الآن 🎉. غداً، جرب مهارة القسمة الطويلة — هي الأضعف الآن وتحتاج انتباهك."

---

## 6.2 AI Teacher Assistant

### Purpose
Gives teachers a multiplier — automatically surfacing the insights that would take hours of manual analysis, and generating ready-to-use instructional content.

### Interface
- Dedicated "AI Insights" panel in the Teacher Portal.
- Available in the Class Dashboard, Student Monitor, and Assignment Creator.
- Report format: numbered actionable recommendations.

### Core Capabilities

#### 6.2.1 Detect Struggling Students
**Data inputs:** Skill mastery scores, practice session frequency, mock exam scores, assignment completion rates.

**Algorithm:**
```
At-Risk Score = 
  (1 - Readiness_Score) × 0.40 +
  (1 - Practice_Frequency) × 0.30 +
  (1 - Assignment_Completion) × 0.20 +
  Score_Decline_Indicator × 0.10
```

Students with At-Risk Score > 0.65 are flagged as "Needs Immediate Attention."

**Output:** Weekly alert with student names, at-risk scores, and specific concerns.

---

#### 6.2.2 Recommend Interventions
For each at-risk student or class-wide skill gap, the AI generates specific, actionable recommendations:

- **Individual student:** "Ahmed has not practiced in 5 days and his Fractions mastery dropped from 71% to 58%. Recommended action: Send encouragement notification + assign 10-question Fractions drill."
- **Class-wide:** "17 of 28 students have < 60% mastery in Long Division. Recommended action: Teach a focused 30-minute lesson and assign 15-question practice before Friday."

One-click action buttons next to each recommendation execute the suggested action.

---

#### 6.2.3 Generate Worksheets
**Trigger:** Teacher selects skill(s), student group, and difficulty level.

**Process:**
1. AI selects 10–20 appropriate questions from the question bank.
2. Generates a printable PDF worksheet with:
   - Header: School name, class, date, teacher name.
   - 10–20 questions in exam format.
   - Answer key on the last page.
3. PDF available for download and printing within 30 seconds.

**Customization options:** Include Arabic instructions, add logo, adjust font size for printing, specify question types.

---

#### 6.2.4 Generate Quizzes
Same as worksheets but optimized for digital delivery:
- Assigned directly to students on the platform.
- Auto-graded upon student submission.
- Results visible to teacher in real-time.
- Results included in student's skill mastery tracking.

---

#### 6.2.5 Summarize Class Performance
**Trigger:** Teacher clicks "Get AI Class Summary" from dashboard.

**Output:** A 200-word narrative summary in Arabic covering:
- Current class readiness level and trend.
- Top 3 performing students.
- Top 3 students needing attention.
- Class-wide weakest 3 skills.
- Recommended teaching priorities for the next week.

**Example:**
> "الصف الخامس 'أ' يحقق تقدماً جيداً هذا الأسبوع. بلغ متوسط نقاط الاستعداد 74%، بارتفاع 3% عن الأسبوع الماضي. أداء الطالب خالد ونوف وريم متميز جداً. في المقابل، يحتاج كل من محمد وسارة وعبدالله دعماً عاجلاً في الكسور. المهارات الأضعف على مستوى الصف هي: الضرب المتعدد الأرقام، القسمة الطويلة، وفهم المقروء."

---

## 6.3 AI Parent Advisor

### Purpose
Translates complex learning data into simple, warm, actionable language that parents can understand and act on — building trust and engagement without requiring educational expertise.

### Interface
- Dedicated "AI Advisor" section in Parent Portal.
- Weekly automated report (in-app + email).
- Push notifications for urgent alerts.
- WhatsApp integration for weekly digest.

### Core Capabilities

#### 6.3.1 Weekly Summaries
Automated every Sunday. Content structure:
1. **Greeting:** Personalized with child's name.
2. **Progress Highlight:** Best achievement of the week.
3. **Readiness Update:** Score change with context.
4. **Focus Area:** Top 1–2 skills to focus on next week, explained in plain language.
5. **Home Tip:** One specific thing the parent can do to help at home.
6. **Motivational Close:** Encouragement based on child's effort metrics.

**Example:**
> "مرحباً أم خالد! كانت هذه أسبوعاً رائعاً لخالد. أكمل 5 جلسات تدريب وحصل على وسامة 'جلسة مثالية' لأول مرة. نقطة استعداده ارتفعت من 71% إلى 75%. الأسبوع القادم، يحتاج خالد التركيز على 'القسمة الطويلة' — يمكنك مساعدته بمراجعة جدول الضرب معه 5 دقائق كل ليلة."

---

#### 6.3.2 Home Study Suggestions
Specific, practical recommendations parents can implement without any teaching expertise:

- "Ask your child to explain their homework to you — teaching is the best form of learning."
- "Practice multiplication tables during car rides this week."
- "Watch the 5-minute video on Fractions together using the 'Micro-Lesson' button in the app."
- "Reward your child for completing their daily challenge — consistency matters more than intensity."

---

#### 6.3.3 Risk Alerts
Immediate notifications triggered by:
- Readiness Score drops >5% in a week.
- Child has not practiced in >3 days.
- Mock exam score significantly below readiness score (indicates exam anxiety).
- Less than 21 days until exam with Readiness Score < 70%.
- Sudden spike in session errors (may indicate conceptual breakdown).

**Alert format:** Short, calm, action-oriented:
> "تنبيه: لم يتدرب خالد منذ 4 أيام، ونقطة استعداده بدأت في الانخفاض. اضغط هنا لتشجيعه على إكمال تحديه اليومي الآن."

---

## 6.4 Platform AI Infrastructure

### Models Used
| Purpose | Model | Notes |
|---------|-------|-------|
| Explanations & Coaching | GPT-4o | High quality Arabic output |
| Question Generation | GPT-4o + custom prompt | With rule-based validation |
| Worksheet Generation | GPT-4o | Structured output |
| Summaries & Reports | GPT-4o | Arabic language tuned |
| Skill Mastery (BKT) | Custom ML (Python/scikit) | Deployed on backend |
| Readiness Score (CERE) | Custom weighted model | Rules-based + ML hybrid |
| Adaptive Difficulty | IRT model | Psychometric standard |

### Cost Management
- AI Tutor interactions: cached by question ID (same question asked twice reuses cached explanation).
- Batch processing for weekly reports (generated overnight, not real-time).
- Token limits enforced per user tier (Free plan: limited AI interactions).
- Rate limiting per user session to prevent abuse.

### Safety and Quality
- All AI outputs pass through an education-safety filter before delivery.
- Human review queue for any AI output flagged as potentially inappropriate.
- Prohibited: any content that is not directly related to the educational topic at hand.
- Student data used for personalization is never sent to external AI APIs (anonymized skill vectors only).

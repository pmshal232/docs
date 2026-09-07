# 12. Technical Architecture

## Architecture Overview

The platform uses a modern, cloud-native architecture designed for:
- **Scalability:** Handle 100K+ concurrent students during exam season peaks.
- **Reliability:** 99.9% uptime SLA with zero-downtime deployments.
- **Security:** Saudi PDPL compliance, data residency in Saudi Arabia.
- **Developer velocity:** Monorepo with shared types, consistent tooling.

---

## 12.1 System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENTS                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │  Web App     │  │  Mobile App  │  │  School Portal      │   │
│  │  (Next.js)   │  │  (React      │  │  (Next.js)          │   │
│  │              │  │  Native)     │  │                     │   │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬──────────┘   │
└─────────┼────────────────┼─────────────────────┼───────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CDN / Edge (Cloudflare)                     │
│                Static Assets + DDoS Protection                   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                  API Gateway (Kong / AWS API Gateway)            │
│          Rate Limiting + Auth Header Validation + Routing        │
└──────┬────────────┬─────────────────────────────────────────────┘
       │            │
       ▼            ▼
┌──────────┐  ┌────────────────────────────────────────────────┐
│  Auth    │  │              NestJS Backend Services            │
│  Service │  │                                                 │
│  (JWT +  │  │  ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  OAuth)  │  │  │ Student  │ │  Exam    │ │    CERE      │  │
└──────────┘  │  │ Service  │ │  Service │ │  Engine      │  │
              │  └──────────┘ └──────────┘ └──────────────┘  │
              │  ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
              │  │Analytics │ │   AI     │ │Notification  │  │
              │  │ Service  │ │  Service │ │   Service    │  │
              │  └──────────┘ └──────────┘ └──────────────┘  │
              └──────────────┬──────────────────────────────────┘
                             │
          ┌──────────────────┼──────────────────────┐
          ▼                  ▼                       ▼
   ┌────────────┐   ┌────────────────┐   ┌─────────────────┐
   │ PostgreSQL │   │     Redis      │   │   S3 Storage    │
   │   (RDS)    │   │  (ElastiCache) │   │  (Media/Reports)│
   └────────────┘   └────────────────┘   └─────────────────┘
          │
          ▼
   ┌────────────────────────────────────┐
   │       External Services            │
   │  OpenAI API │ Moyasar │ PostHog    │
   │  Twilio     │ SendGrid│ Sentry     │
   └────────────────────────────────────┘
```

---

## 12.2 Frontend Architecture

### Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Framework | Next.js 15 (App Router) | SSR for SEO on public pages; RSC for performance |
| Language | TypeScript 5 | Type safety across the codebase |
| Styling | Tailwind CSS 4 | Utility-first, RTL-friendly with `dir="rtl"` |
| State Management | Zustand + TanStack Query | Lightweight global state + server state caching |
| Forms | React Hook Form + Zod | Performant forms with runtime validation |
| Charts | Recharts | Composable, accessible charts for analytics |
| UI Components | Radix UI primitives + custom design system | Accessible, headless components |
| Testing | Vitest + React Testing Library + Playwright | Unit + integration + E2E |
| Internationalization | next-intl | Arabic RTL + future English support |

### Repository Structure
```
apps/
├── web/                    # Main Next.js application
│   ├── app/
│   │   ├── (public)/       # Marketing pages
│   │   ├── (auth)/         # Login, register
│   │   ├── student/        # Student portal
│   │   ├── parent/         # Parent portal
│   │   ├── teacher/        # Teacher portal
│   │   ├── school/         # School portal
│   │   └── admin/          # Platform admin
│   ├── components/         # Shared UI components
│   ├── lib/                # Utilities, API client, hooks
│   └── public/             # Static assets
packages/
├── ui/                     # Shared design system (used by web + future mobile)
├── types/                  # Shared TypeScript types
├── validators/             # Shared Zod schemas
└── config/                 # ESLint, Tailwind, TypeScript configs
```

### Key Frontend Design Decisions

**Arabic RTL First:**
```tsx
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html lang="ar" dir="rtl">
      <body className="font-arabic">{children}</body>
    </html>
  );
}
```

**Progressive Web App (PWA):**
- Service worker for offline practice session caching.
- Push notification support (student daily reminders).
- Install-to-homescreen flow prominently prompted.

**Performance Targets:**
- Lighthouse score > 90 on mobile.
- Time to Interactive < 3s on 4G.
- Core Web Vitals: LCP < 2.5s, FID < 100ms, CLS < 0.1.

---

## 12.3 Backend Architecture

### Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Framework | NestJS 10 | Enterprise-grade, decorator-based, excellent TypeScript support |
| Language | TypeScript 5 | Type-safe API contracts shared with frontend |
| ORM | Prisma 5 | Type-safe DB access, excellent migration tooling |
| API Style | REST + WebSockets | REST for CRUD; WebSockets for real-time (exam timer, notifications) |
| Validation | class-validator + class-transformer | Robust DTO validation |
| Queue | BullMQ (Redis-backed) | Async processing (report generation, AI calls, notifications) |
| Testing | Jest + Supertest | Unit + integration tests |

### Module Structure (NestJS)
```
src/
├── modules/
│   ├── auth/               # JWT, OAuth, OTP
│   ├── users/              # User CRUD, role management
│   ├── students/           # Student profiles, mastery tracking
│   ├── parents/            # Parent profiles, child linking
│   ├── teachers/           # Teacher profiles, class management
│   ├── schools/            # School management, admin
│   ├── questions/          # Question bank CRUD, import
│   ├── exams/              # Exam creation, attempt lifecycle
│   ├── practice/           # Practice sessions, adaptive question serving
│   ├── skills/             # Skill graph, mastery updates
│   ├── study-plans/        # Plan generation, scheduling
│   ├── readiness/          # CERE engine, score calculation
│   ├── analytics/          # Reporting, aggregations
│   ├── ai/                 # OpenAI integration, AI features
│   ├── gamification/       # XP, badges, streaks, leaderboards
│   ├── notifications/      # Push, WhatsApp, email dispatch
│   ├── subscriptions/      # Payments, plan management
│   └── admin/              # Platform admin operations
├── shared/
│   ├── guards/             # Auth guards, role guards
│   ├── interceptors/       # Logging, transform, cache
│   ├── decorators/         # Custom decorators
│   ├── pipes/              # Validation pipes
│   └── filters/            # Exception filters
└── config/                 # Configuration modules
```

### API Design Principles

**RESTful Resource Design:**
```
GET    /api/v1/students/:id/readiness-score
POST   /api/v1/exams/:id/attempts
GET    /api/v1/students/:id/skill-mastery
PUT    /api/v1/study-plans/:id
DELETE /api/v1/students/:id/bookmarks/:questionId
```

**WebSocket Events:**
```typescript
// Exam timer sync
socket.emit('exam:timer:update', { attemptId, timeRemaining });

// Real-time leaderboard update
socket.emit('leaderboard:update', { classId, rankings });

// Notification push
socket.emit('notification:new', { userId, notification });
```

**Response Format:**
```typescript
interface ApiResponse<T> {
  success: boolean;
  data: T;
  meta?: {
    page?: number;
    total?: number;
    limit?: number;
  };
  error?: {
    code: string;
    message: string;
    details?: object;
  };
}
```

---

## 12.4 Authentication System

### Auth Flow
```
1. Registration
   Phone number → WhatsApp OTP (6-digit) → Account created → JWT issued

2. Login (Phone + Password)
   Phone → Password hash verification → JWT + Refresh Token issued

3. Login (Social OAuth)
   Google/Apple → OAuth callback → Account linked → JWT issued

4. Token Refresh
   Refresh token → Validated → New JWT issued (rotation)

5. Role-Based Access
   JWT includes: { userId, role, schoolId?, classId? }
   Guards validate role against endpoint requirements
```

### JWT Configuration
```typescript
// Access token: 15 minutes (short-lived)
// Refresh token: 30 days (long-lived, stored in HttpOnly cookie)
// School admin tokens: additional schoolId claim
```

---

## 12.5 CERE Engine (Technical)

The Central Exam Readiness Engine runs as a scheduled background job and on-demand calculation:

```typescript
// Runs after every exam attempt (queue-based, debounced per student)
@Processor('readiness-score-queue')
class ReadinessScoreProcessor {
  async process(job: Job<{ studentId: string }>) {
    const { studentId } = job.data;
    
    const [
      skillMasteryScores,
      mockExamHistory,
      practiceConsistency,
      formatFamiliarity,
      learningVelocity,
      timeManagement
    ] = await Promise.all([
      this.skillsService.getMasteryWeightedScore(studentId),
      this.examsService.getMockExamScore(studentId),
      this.analyticsService.getConsistencyScore(studentId),
      this.analyticsService.getFormatFamiliarityScore(studentId),
      this.analyticsService.getLearningVelocity(studentId),
      this.analyticsService.getTimeManagementScore(studentId)
    ]);

    const readinessScore = 
      skillMasteryScores * 0.40 +
      mockExamHistory * 0.25 +
      practiceConsistency * 0.15 +
      formatFamiliarity * 0.10 +
      learningVelocity * 0.05 +
      timeManagement * 0.05;

    await this.readinessService.saveScore({
      studentId,
      score: readinessScore,
      predictedExamScore: this.calibrate(readinessScore),
      components: { skillMasteryScores, mockExamHistory, ... }
    });

    // Invalidate cached score
    await this.redis.del(`readiness:${studentId}`);
  }
}
```

---

## 12.6 AI Integration Layer

```typescript
// Singleton service with rate limiting and caching
@Injectable()
class AiService {
  private readonly openai: OpenAI;
  private readonly cache: Redis;
  
  async explainMistake(params: ExplainMistakeParams): Promise<string> {
    const cacheKey = `ai:explain:${params.questionId}:${params.studentAnswer}`;
    
    // Cache hit: return cached explanation (same question + wrong answer)
    const cached = await this.cache.get(cacheKey);
    if (cached) return cached;
    
    const response = await this.openai.chat.completions.create({
      model: 'gpt-4o',
      messages: [
        { role: 'system', content: ARABIC_TUTOR_SYSTEM_PROMPT },
        { role: 'user', content: buildExplainPrompt(params) }
      ],
      max_tokens: 300,
      temperature: 0.3
    });
    
    const explanation = response.choices[0].message.content;
    
    // Cache for 24 hours
    await this.cache.setex(cacheKey, 86400, explanation);
    
    return explanation;
  }
}
```

---

## 12.7 Infrastructure

### Cloud Provider: AWS (with Saudi Arabia region - ap-southeast-3 proxy until ap-me-1 GA) or STC Cloud (Saudi-first option)

### Container Orchestration: Kubernetes (EKS)

```yaml
# Example: Student Service deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: student-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: student-service
  template:
    spec:
      containers:
      - name: student-service
        image: scep/student-service:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
```

### CI/CD Pipeline (GitHub Actions)

```yaml
name: Deploy Production
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Run tests
      run: pnpm test:ci
    - name: Type check
      run: pnpm type-check
    - name: Lint
      run: pnpm lint

  build:
    needs: test
    steps:
    - name: Build Docker image
      run: docker build -t scep/api:${{ github.sha }} .
    - name: Push to ECR
      run: docker push ...

  deploy:
    needs: build
    steps:
    - name: Deploy to EKS
      run: kubectl set image deployment/api api=scep/api:${{ github.sha }}
    - name: Wait for rollout
      run: kubectl rollout status deployment/api
```

---

## 12.8 Caching Strategy

| Data | Cache Layer | TTL | Invalidation |
|------|------------|-----|--------------|
| Current readiness score | Redis | 5 min | After score recalculation |
| Leaderboard rankings | Redis sorted set | 5 min | After XP award |
| Question bank queries | Redis | 1 hour | After question edit |
| AI explanations | Redis | 24 hours | Never (deterministic) |
| Weekly reports | S3 | Until next Sunday | On report regeneration |
| Session JWT | Redis blacklist | 15 min | On logout |
| Study plan | Redis | 30 min | After plan update |
| School dashboard | Redis | 15 min | After data change |

---

## 12.9 Security Architecture

### PDPL (Saudi Personal Data Protection Law) Compliance
- Data minimization: collect only what is needed.
- Purpose limitation: student data used only for educational improvement.
- Data residency: primary data stored in Saudi Arabia.
- Right to erasure: automated data deletion workflow.
- Parental consent: required for students under 15.

### Security Measures
- HTTPS only (TLS 1.3).
- Row-level security in PostgreSQL (multi-tenant isolation).
- API rate limiting (per user, per IP).
- Input sanitization on all user inputs.
- SQL injection prevention via Prisma (parameterized queries).
- XSS prevention via React's DOM escaping.
- CSRF protection on mutating endpoints.
- Secrets management via AWS Secrets Manager.
- Regular penetration testing (quarterly).
- Dependency vulnerability scanning (Snyk).

---

## 12.10 Monitoring & Observability

| Tool | Purpose |
|------|---------|
| Datadog / CloudWatch | Infrastructure metrics, APM |
| Sentry | Error tracking, performance monitoring |
| PostHog | Product analytics, user behavior, funnels |
| PagerDuty | On-call alerting, incident management |
| Grafana | Custom dashboards for business metrics |

### Key Alerts
- API response time > 500ms (P95) → immediate alert.
- Error rate > 1% → immediate alert.
- Database connection pool > 80% → warning.
- Redis memory > 80% → warning.
- Failed payment webhook → immediate alert.
- AI API error rate > 5% → immediate alert.

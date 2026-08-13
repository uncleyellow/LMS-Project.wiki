# System Architecture

## High-Level

```
┌─────────────────┐        HTTPS/JSON        ┌──────────────────────┐
│  Angular 20 SPA  │ ───────────────────────► │   NestJS REST API     │
│  (Marketing +    │ ◄─────────────────────── │   /api/*               │
│   Student/Teacher│                          │                        │
│   /Admin portals)│                          │  - Auth (JWT+refresh)  │
└─────────────────┘                          │  - RBAC guards         │
                                               │  - Modules per domain  │
                                               └──────────┬────────────┘
                                                          │
                     ┌────────────────────────────────────┼───────────────────────┐
                     ▼                                    ▼                        ▼
             ┌───────────────┐                   ┌────────────────┐      ┌────────────────┐
             │  PostgreSQL   │                   │  S3-compatible │      │  External APIs  │
             │ (TypeORM)     │                   │  storage (MinIO│      │  VNPay / Momo /  │
             │               │                   │  / AWS S3)     │      │  ZaloPay / PayPal│
             └───────────────┘                   └────────────────┘      │  SMTP / SMS /    │
                                                                          │  Zalo ZNS /       │
                                                                          │  Telegram Bot     │
                                                                          └────────────────┘
```

## Backend — Clean/Modular Architecture

Each business domain is a self-contained NestJS module under
`backend/src/modules/<domain>/`:

```
modules/<domain>/
  <domain>.module.ts       # wires controllers/providers/repositories
  <domain>.controller.ts   # HTTP layer — thin, delegates to service
  <domain>.service.ts      # business logic — the only layer that matters for rules
  dto/                     # request validation (class-validator)
  providers/                # (payments/notifications only) one class per external gateway
```

Cross-cutting concerns live in `common/`:
- `guards/jwt-auth.guard.ts`, `guards/roles.guard.ts`, `guards/enrollment.guard.ts`
- `decorators/roles.decorator.ts`, `decorators/current-user.decorator.ts`

Persistence is centralized in `database/entities/*.ts` (TypeORM), imported
by every module that needs a repository — this is the ERD in code form.

### Why the provider/strategy pattern for Payments & Notifications

Both `PaymentGatewayProvider` and `NotificationChannelProvider` are
interfaces with one implementation per external service (VNPay, Momo,
ZaloPay, PayPal, Bank Transfer / Email, SMS, Zalo, Telegram). This means:

- Adding a 6th payment gateway = one new provider class + one line in the
  service's provider map. Nothing else changes.
- Every provider exposes `isConfigured(config)`, so the dispatcher can
  decide **before** attempting to send/charge whether the channel is
  actually usable — the requested "add Zalo/Telegram, skip silently if
  not configured, admin can turn on later" behavior falls directly out of
  this interface rather than being special-cased per channel.
- Credentials live in the `system_settings` table (key/value + JSON config),
  editable at runtime from Admin > Settings, not `.env` — so enabling
  ZaloPay in production doesn't require a redeploy.

## Frontend — Feature-Sliced Angular

```
frontend/src/app/
  core/          # singletons: auth service, interceptors, guards
  state/         # NgRx: actions/reducers/effects per slice (auth, courses, ...)
  shared/        # reusable components/pipes/directives
  features/
    public/      # marketing site (home, courses, blog, contact)
    auth/        # login/register
    student/     # dashboard, course player (sequential lesson unlock UI)
    teacher/     # dashboard, content authoring
    admin/       # dashboard, leads (CRM), students, courses, settings/*
```

- **Standalone components + lazy-loaded routes** (`loadComponent`) — no
  NgModules needed, smaller initial bundle.
- **NgRx** owns cross-cutting state (auth session); local UI state stays in
  component-level services/signals to avoid over-centralizing.
- **Route guards** (`authGuard`, `roleGuard`) mirror the backend's RBAC —
  but the backend is the actual enforcement point; the frontend guard is
  UX (redirect before wasting a request), never the security boundary.

## Request Flow: Lesson → Quiz → Unlock (the core learning-flow rule)

1. Student opens `/student/courses/:id` → `CoursesService.getCourseForUser`
   checks an ACTIVE `Enrollment` exists, else 404.
2. Student submits a quiz → `QuizzesService.submitAttempt` grades it,
   writes a `QuizAttempt`, and — only if `scorePercent >= quiz.passScorePercent`
   — advances `Enrollment.currentLessonId` to the next lesson (or to `null`
   if it was the course's last lesson, which unlocks the final exam).
3. `ExamsService.startExam` refuses to start unless
   `Enrollment.currentLessonId === null`.
4. `ExamsService.submitExam` grades, computes strength/weakness tags, and
   (in the full build) emits an event that `CertificatesService.issue(...)`
   listens for to generate the PDF certificate.

## Deployment

`docker-compose.yml` at the repo root brings up Postgres, Redis, MinIO,
the NestJS API, and the built Angular app behind nginx — see
`README.md` for the exact commands.

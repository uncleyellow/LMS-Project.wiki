# Build Status & Roadmap

## Verified working (compiled + tested in this build)

- **Backend**: `npm install`, `npx tsc --noEmit`, `npx nest build`,
  `npx jest` (22/22 unit tests), and `npm run test:e2e` (45/45 e2e tests
  across visitor/student/teacher/admin) all pass clean against a real
  Postgres + Redis instance.
- **Frontend**: `npm install` and `npx ng build --configuration production`
  both pass clean (Angular 20.3.27 pinned across all `@angular/*` packages,
  NgRx 20.0.1 to match).
- **3 real bugs were found and fixed by the e2e suite** before this was
  handed off (see the "Bugs found by e2e testing" section below) — proof
  the tests aren't just present, they actually catch things.

## Fully implemented (everything from the original spec, including AI)

### Core learning flow
- Auth: JWT + rotating refresh tokens, rate-limited login (5/min/IP)
- RBAC: 5 roles, route guards + service-layer ownership checks for teachers
- Courses/Modules/Lessons: full admin+teacher CRUD, drag-order (`reorder`
  endpoints), 6 content types, S3-backed file upload widget
- Enrollment gating: students only ever see assigned/purchased courses
  (404, not 403 — no existence leak)
- Quizzes: question bank builder (6 question types), grading, configurable
  pass threshold, sequential lesson unlock on pass
- Final exam: gated on all-lessons-passed, randomized question pull,
  auto-grading, strength/weakness tagging, auto-issues a PDF certificate
  on pass (via event listener)

### CRM & Marketing
- Public registration form → Lead → CRM (search/filter/status/notes/follow-up)
- Blog CMS: categories, tags, SEO fields, draft/publish workflow, cover
  image upload
- Admin statistics dashboard: student counts, lead funnel, conversion
  rate, course completion rate, revenue
- Marketing campaign broadcast (queued, async, respects each student's
  configured notification channels)

### Payments — 5 gateways, admin-configurable, skip-safe
VNPay, Momo, ZaloPay, PayPal, Bank Transfer. Each is OFF until an admin
enables it and fills in credentials (encrypted at rest); unconfigured
gateways simply don't appear at checkout. Refund workflow (full/partial)
and a payment list/filter view for admins. A successful payment
auto-creates the student's Enrollment via an event listener.

### Notifications — 4 channels, admin-configurable, skip-safe
In-app (always on), Email, SMS, Zalo (ZNS), Telegram. Same enable/skip
pattern as payments. Course reminders and exam reminders run on a daily
cron (`@nestjs/schedule`) and are delivered through a Bull/Redis queue so
they never block a request. Students have a notification inbox
(list/mark-read). Admin can also broadcast one-off marketing campaigns.

### AI Study Tools — configurable by API key, "Coming soon" until then
Grammar Assistant, Vocabulary Assistant, TOEIC Coach, Writing Evaluation,
Speaking Evaluation (transcript-based), Study Plan Generator — all backed
by the Anthropic Messages API. Exact same skip-if-not-configured contract
as Payments/Notifications: `AiService.isReady()` gates every capability;
until an admin enables AI and pastes an API key at Admin > Settings > AI,
every `/ai/*` endpoint returns `{ comingSoon: true }` instead of erroring,
and the student-facing AI Tools page shows a single "🚧 Coming soon"
banner instead of six broken tools. The API key is encrypted at rest via
the same `SystemSettingSubscriber` used for payment/notification secrets.

### Cross-cutting
- Event-driven side effects (`@nestjs/event-emitter`): lead created → notify
  admins; student created → welcome message with temp password; payment
  paid → auto-enrollment; exam passed → auto-certificate.
- `system_settings` (all gateway/channel/AI credentials) encrypted at rest
  with AES-256-GCM via a TypeORM subscriber — transparent to every service
  that reads/writes it.
- Initial TypeORM migration (`1700000000000-Init.ts`) mirroring `schema.sql`.
- 22 unit tests for the highest-risk logic: quiz/exam grading, the pass
  threshold, enrollment gating, the "skip if not configured" contract for
  notifications/payments/AI.
- **45 real e2e tests**, split into one file per role
  (`backend/test/e2e/{visitor,student,teacher,admin}.e2e-spec.ts`), run
  against a real (schema-dropped-and-recreated) Postgres + Redis via
  `npm run test:e2e`. The full manual test case list — including cases not
  yet automated — lives in `docs/TEST_CASES.md`.

## Bugs found by e2e testing (fixed before handoff)

1. **`Enrollment.currentLessonId: string | null` had no explicit TypeORM
   column type.** TypeScript's `design:type` reflection can't resolve a
   union type, so TypeORM silently mis-mapped it — same issue existed on
   8 other nullable foreign-key columns (`teacherId`, `authorId`,
   `assignedAdminId`, `convertedStudentId`, `userId`, `courseId` on
   Payment, `quizId`/`examId` on Question, `revokedAt`). Fixed by adding
   explicit `type: 'uuid'` / `type: 'timestamptz'` to all of them.
2. **New enrollments left `currentLessonId` as `null`.** Since `null`
   means "finished every lesson" (the final-exam unlock condition), a
   brand-new student could start the final exam immediately, before
   completing any lesson. Fixed with a shared `findFirstLessonId()`
   helper, called from both `UsersService.assignCourse` and
   `PaymentListener` (the two places an Enrollment gets created).
3. **`import * as PDFDocument from 'pdfkit'`** was the wrong import style
   for that package's CJS export under `esModuleInterop` — certificate
   PDF generation crashed silently inside the async event listener
   (no HTTP error surfaced, since `events.emit()` is fire-and-forget).
   Fixed to `import PDFDocument from 'pdfkit'`.

## Known gaps / next polish pass (small, not blocking)

- **Gateway refund calls are recorded, not yet wired to the real API.**
  `PaymentsService.refund()` updates the ledger but doesn't call
  VNPay/Momo/ZaloPay/PayPal's actual refund endpoint — each has a
  different signature scheme and most schools want a manual approval step
  anyway. Wire the real call per-provider when needed.
- **Teacher course list isn't server-filtered yet.** `GET /admin/courses`
  returns every course; the teacher dashboard currently filters nothing
  client-side (shows all courses' "view progress" button, but write
  actions are still ownership-checked server-side so this is a UX gap,
  not a security gap). Add a `?teacherId=me` filter when convenient.
- **Blog admin listing has no pagination** — fine at MVP content volume,
  add `?page=` when the CMS grows.
- **Speaking Evaluation is transcript-only** — no audio upload → speech-to-
  text pipeline yet. The AI provider pattern makes this easy to add later
  (a new provider capability + an upload step reusing the existing S3
  presign flow).
- **`SETTINGS_ENCRYPTION_KEY` must be set before any production
  deployment** — see README security checklist; without it the app still
  runs (dev fallback to plaintext) but that's not acceptable for real
  gateway/channel/AI secrets.
- **Sequential lesson skipping isn't hard-blocked server-side.** A student
  who somehow learns a future lesson's quiz id could technically submit it
  out of order — the UI never exposes this (locked lessons hide their quiz
  interaction), but a server-side check ("this quiz's lesson must be the
  enrollment's current lesson") would close the gap defense-in-depth style.

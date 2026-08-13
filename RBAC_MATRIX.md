# RBAC Permission Matrix

Enforced via `RolesGuard` (route-level) + `EnrollmentGuard` (student
course-access) + service-layer ownership checks (teacher can only touch
their assigned courses).

| Capability | Visitor | Student | Teacher | Admin | Super Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| View homepage, public course list, blog, pricing | ✅ | ✅ | ✅ | ✅ | ✅ |
| Submit registration form (create Lead) | ✅ | – | – | – | – |
| View own dashboard / enrolled courses | – | ✅ | ✅ (assigned) | – | – |
| Access a course's lessons | – | ✅ own enrollments only | ✅ assigned courses | ✅ all | ✅ all |
| Take quiz / final exam | – | ✅ | – | – | – |
| View own quiz/exam results, certificates | – | ✅ | – | – | – |
| Use AI Study Tools (grammar/vocab/coach/writing/speaking/study plan) | – | ✅ | ✅ | ✅ | ✅ |
| Manage system settings (payment gateways, notification channels, AI API key) | – | – | ❌ | ✅ | ✅ |
| Upload lesson video/slides/PDF/audio | – | – | ✅ assigned | ✅ | ✅ |
| Create/edit quizzes & exams | – | – | ✅ assigned | ✅ | ✅ |
| View student progress/results | – | – | ✅ assigned course students | ✅ all | ✅ all |
| Manage payments / refunds | – | – | ❌ | ✅ | ✅ |
| View/search/update Leads (CRM) | – | – | – | ✅ | ✅ |
| Create student account, reset password, suspend | – | – | – | ✅ | ✅ |
| Assign course to student | – | – | – | ✅ | ✅ |
| Create/edit/delete course, assign teacher | – | – | – | ✅ | ✅ |
| Manage question bank, randomize exam questions | – | – | ✅ own courses | ✅ | ✅ |
| Blog CMS (create/edit/categories/tags/SEO) | – | – | – | ✅ | ✅ |
| Manage Roles & Permissions themselves | – | – | – | ❌ | ✅ |
| View admin statistics dashboard | – | – | – | ✅ | ✅ |

## Notes

- **Teacher cannot manage payments or system settings** — enforced by
  simply never granting the `teacher` role to those routes' `@Roles(...)`
  decorator (see `payments.controller.ts`, `notifications.controller.ts`).
- **Student course access** is enforced twice: (1) `EnrollmentGuard` /
  service check for API calls, and (2) the Angular `roleGuard` +
  server-driven UI (locked lessons) on the frontend. The server check is
  authoritative; the frontend check is UX only.
- **Super Admin vs Admin**: identical operational permissions in this MVP;
  Super Admin is reserved for role/permission management and is the only
  role that can create other Admin accounts (extend `UsersService` for this
  in a later iteration — see `docs/ROADMAP.md`).

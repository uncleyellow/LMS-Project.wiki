# Test Cases by Role

This file lists the manual/functional test cases for each role in the
system. Test cases marked **[e2e]** have an automated counterpart in
`backend/test/e2e/<role>.e2e-spec.ts` (same ID prefix) — run them with
`npm run test:e2e` (see `README.md` section 9). Cases without **[e2e]**
are documented here as the manual QA checklist for things not yet
automated (mostly frontend interaction and gateway-callback flows that
need a real sandbox account).

Run order for automated suites: `visitor` → `student` → `teacher` →
`admin` (each spec boots its own app instance against a freshly-dropped
test schema, so order between files doesn't matter — order *within* a
file does, since later cases build on state created by earlier ones).

---

## 1. Anonymous Visitor

| ID | Test case | Steps | Expected result |
|---|---|---|---|
| VIS-01 [e2e] | View public course list | `GET /api/courses/public` with no auth header | 200, only `published` courses returned |
| VIS-02 [e2e] | View published blog posts | `GET /api/public/blogs` with no auth header | 200, only `published` posts returned |
| VIS-03 [e2e] | Submit registration form | `POST /api/public/registrations` with valid full name/phone/email/level/target/course/notes | 201, `{ success: true, leadId }`, a Lead row is created with status `new`, all Admins receive a notification |
| VIS-04 [e2e] | Submit registration form with invalid email | Same as VIS-03 but `email: "not-an-email"` | 400 validation error, no Lead created |
| VIS-05 [e2e] | Cannot reach a student-only route | `GET /api/courses/my-courses` with no auth header | 401 |
| VIS-06 [e2e] | Cannot reach an admin-only route | `GET /api/admin/leads` with no auth header | 401 |
| VIS-07 [e2e] | Cannot reach course content without auth | `GET /api/courses/:id` with no auth header | 401 |
| VIS-08 | Browse the marketing site UI | Open `/`, `/courses`, `/blog`, `/contact` in the browser | Each page renders without console errors; course/blog cards show real data |
| VIS-09 | Submit the contact form from the UI | Fill in `/contact`, submit | Success message shown, form resets, Lead visible in Admin CRM afterward |
| VIS-10 | Pricing/testimonials sections render | Scroll the homepage | No broken layout, no missing images crash the page (image search / static assets) |

---

## 2. Student

| ID | Test case | Steps | Expected result |
|---|---|---|---|
| STU-01 [e2e] | Dashboard only lists own enrolled courses | Login as an enrolled student and a non-enrolled student, `GET /api/courses/my-courses` for each | Enrolled student's list contains the course; non-enrolled student's list is empty |
| STU-02 [e2e] | Enrolled student can open course content | `GET /api/courses/:id` as the enrolled student | 200, full module/lesson tree returned |
| STU-03 [e2e] | Non-enrolled student is blocked from course content | `GET /api/courses/:id` as the non-enrolled student, same course id | 404 (not 403 — course existence is not leaked) |
| STU-04 [e2e] | Final exam locked before finishing lessons | `POST /api/exams/:id/start` right after enrollment (no quiz passed yet) | 403 |
| STU-05 [e2e] | Failing a lesson quiz does not unlock progress | `POST /api/quizzes/:id/submit` with a wrong answer | `passed: false`; exam start still returns 403 afterward |
| STU-06 [e2e] | Passing a lesson quiz unlocks the next step | `POST /api/quizzes/:id/submit` with the correct answer (course has 1 lesson) | `passed: true`; `POST /api/exams/:id/start` now returns 201 with questions |
| STU-07 [e2e] | Passing the final exam issues a certificate | `POST /api/exams/:id/submit` with all-correct answers | `passed: true`, `scorePercent: 100`; a Certificate row appears for (student, course) within a few hundred ms (async event); `GET /api/certificates/my` includes it |
| STU-08 [e2e] | Welcome notification exists after account creation | `GET /api/notifications/my` | Includes one `account_created` notification |
| STU-09 [e2e] | RBAC blocks admin-only routes | `GET /api/admin/leads` as a student | 403 |
| STU-10 [e2e] | AI tools show "coming soon" when unconfigured | `GET /api/ai/status`, then `POST /api/ai/vocabulary` | `available: false`; endpoint returns `{ comingSoon: true }` instead of an error |
| STU-10 | Quiz review shows correct/wrong + explanation | Submit a quiz with a mix of correct/wrong answers via UI, view the result screen | Every question shows the student's answer, correctness, and its explanation |
| STU-11 | Sequential lesson lock in the UI | Open the course player before passing lesson 1's quiz | Lessons after the current one show a 🔒 locked indicator |
| STU-12 | Exam has a visible timer and random question order | Start a final exam with `randomizeQuestions: true` and `questionCount` less than the bank size | Exactly `questionCount` questions shown, order/subset differs across repeated `start` calls (not guaranteed on every run, but should vary over several attempts) |
| STU-13 | Checkout only shows configured payment gateways | As a student, open `/student/checkout/:courseId` when only Bank Transfer is enabled | Only "bank_transfer" appears as an option; ZaloPay/PayPal/etc are absent |
| STU-14 | Bank transfer checkout flow | Choose Bank Transfer at checkout | Bank details shown/recorded; course is NOT yet unlocked until an admin confirms the transfer |
| STU-15 | Gateway checkout redirect | Choose an enabled gateway (e.g. VNPay sandbox) | Browser is redirected to the gateway's hosted payment page with correct amount/order info |
| STU-16 | Payment confirmation auto-enrolls | Complete a sandbox payment and let the gateway call the callback URL | `Payment.status` becomes `paid`; an `Enrollment` is created/reactivated automatically; student sees the course in their dashboard without admin action |
| STU-17 | Notification inbox mark-as-read | Open `/student/notifications`, click a notification, click "mark all read" | Clicked notification's unread highlight disappears; after "mark all read" none are highlighted |
| STU-18 | Cannot skip a lesson via direct API call | Try to `POST /api/quizzes/:futureLessonQuizId/submit` for a quiz belonging to a not-yet-reached lesson | Grading still works technically (no explicit block today — see docs/ROADMAP.md gap), but the UI never exposes this quiz's id since locked lessons hide their quiz interaction. *(Note: server-side hard-block on skipping is a good next hardening item — currently enforced by UI + the fact unlocking is sequential, not by rejecting out-of-order submissions outright.)* |

---

## 3. Teacher

| ID | Test case | Steps | Expected result |
|---|---|---|---|
| TEA-01 [e2e] | Can edit an assigned course | `PATCH /api/admin/courses/:id` on a course where `teacherId` = this teacher | 200, change persisted |
| TEA-02 [e2e] | Cannot edit a non-assigned course | Same call on a course assigned to someone else (or unassigned) | 403 |
| TEA-03 [e2e] | Can add a lesson to their own course | `POST /api/admin/modules/:moduleId/lessons` where the module's course is assigned to this teacher | 201 |
| TEA-04 [e2e] | Cannot add a lesson to another course | Same call for a module belonging to a non-assigned course | 403 |
| TEA-05 [e2e] | Can view student progress for their course | `GET /api/courses/:id/progress` on an assigned course | 200, list of enrollments with progress % |
| TEA-06 [e2e] | Cannot manage payment gateway settings | `GET /api/payments/admin/settings` | 403 |
| TEA-07 [e2e] | Cannot manage notification channel settings | `GET /api/admin/settings/notifications` | 403 |
| TEA-08 [e2e] | Cannot access the Lead CRM | `GET /api/admin/leads` | 403 |
| TEA-09 | Can build a quiz end-to-end in the UI | Open `/admin/courses/:id` as the assigned teacher, add a module, lesson, quiz + questions | Everything saves and reloads correctly; a student assigned to the course can now take that quiz |
| TEA-10 | Can create the course's final exam | Same page, "Create final exam" form + add question-bank entries | Exam appears; unlocks correctly for students who finish all lessons |
| TEA-11 | Cannot delete a course (admin-only) | Attempt `DELETE /api/admin/courses/:id` as a teacher | 403 (only `admin`/`super_admin` are allowed on this route) |
| TEA-12 | Cannot assign a course to themselves or another teacher | Attempt `PATCH /api/admin/courses/:id/assign-teacher/:teacherId` | 403 (admin-only route) |

---

## 4. Admin / Super Admin

*(Operationally identical in this MVP — Super Admin is reserved for future role/permission management. All cases below apply to both roles unless noted.)*

| ID | Test case | Steps | Expected result |
|---|---|---|---|
| ADM-01 [e2e] | Sees and updates a lead's status | Search `GET /api/admin/leads?q=...`, then `PATCH /api/admin/leads/:id/status` | Lead appears in search; status updates and persists |
| ADM-02 [e2e] | Adds a follow-up note to a lead | `POST /api/admin/leads/:id/notes` | 201, note stored |
| ADM-03 [e2e] | Creates a course | `POST /api/admin/courses` | 201, course created with `status: draft` |
| ADM-04 [e2e] | Publishes a course | `PATCH /api/admin/courses/:id` with `status: published` | 200, `status` becomes `published`, now visible on `/courses/public` |
| ADM-05 [e2e] | Creates a student account | `POST /api/admin/students` | 201, returns a one-time `tempPassword`; welcome notification sent |
| ADM-06 [e2e] | Assigns a course to a student | `POST /api/admin/students/:id/assign-course/:courseId` | 201, Enrollment created, `currentLessonId` set to the course's first lesson |
| ADM-07 [e2e] | Resets a student's password | `PATCH /api/admin/students/:id/reset-password` | 200, new `tempPassword` returned; old password no longer works |
| ADM-08 [e2e] | Suspends a student account | `PATCH /api/admin/students/:id/suspend` | 200, `status: suspended`; suspended student's next login attempt is rejected |
| ADM-09 [e2e] | Unconfigured gateway hidden at checkout | `GET /api/payments/available-methods` before enabling ZaloPay | Response excludes `zalopay` |
| ADM-10 [e2e] | Partially-configured gateway still hidden | Enable ZaloPay with only `appId` set (missing `key1`/`key2`), re-check available methods | Still excluded — "enabled" alone isn't enough, credentials must be complete |
| ADM-11 [e2e] | Fully-configured gateway becomes available | Enable Bank Transfer with all 3 required fields | `bank_transfer` now appears in available methods |
| ADM-12 [e2e] | Unconfigured notification channel stays off | `GET /api/admin/settings/notifications` before enabling Telegram | `notifications.telegram.enabled === false` |
| ADM-13 [e2e] | Enabling a channel persists encrypted credentials | `PATCH /api/admin/settings/notifications/telegram` with a bot token, then re-`GET` | `enabled: true`, `config.botToken` readable back (decrypted transparently); underlying DB column is ciphertext, not plaintext |
| ADM-14 [e2e] | Dashboard summary reflects real data | `GET /api/admin/statistics/summary` after creating students/leads | Counts are ≥ the number created in this test run |
| ADM-15 [e2e] | Lead funnel groups by status | `GET /api/admin/statistics/lead-funnel` | Includes an entry for each status that has at least one lead |
| ADM-16 [e2e] | Blog CMS create/publish/delete | `POST` → `GET /api/public/blogs` → `DELETE` | Post appears publicly once `status: published`; disappears (soft-deleted) after delete |
| ADM-17 [e2e] | Marketing campaign broadcasts to active students | `POST /api/admin/campaigns/marketing` | `queued` count ≥ number of active students; suspended students excluded |
| ADM-18 | Confirms a bank-transfer payment manually | In `/admin/payments`, click "Confirm received" on a pending bank-transfer payment | `Payment.status → paid`; student is auto-enrolled in the course |
| ADM-19 | Issues a refund | Click "Refund" on a paid payment, enter a partial amount | `Payment.refundedAmount` increases; status becomes `refunded` once fully refunded |
| ADM-20 | Rejects a lead | Set a lead's status to `rejected` | Lead no longer counts toward the `enrolled` conversion numerator in the statistics summary |
| ADM-21 | Assigns a teacher to a course | `PATCH /api/admin/courses/:id/assign-teacher/:teacherId` | Teacher can now edit that course (see TEA-01); previously could not |
| ADM-22 | Course builder UI — full flow | In `/admin/courses/:id`, add module → lesson (with file upload) → quiz + question → final exam + bank question | Every piece persists and reloads correctly on page refresh |
| ADM-23 | Rate limiting on login | Attempt `POST /api/auth/login` with a wrong password 6+ times within a minute from the same IP | 6th+ attempt returns 429 before even checking credentials |
| ADM-24 | Cannot be locked out of their own settings | Disable every payment gateway and every notification channel | System stays fully usable — no route breaks; checkout just shows "no payment methods configured yet", notifications just create in-app rows |
| ADM-25 [e2e] | AI status is unavailable before configuration | `GET /api/ai/status` before any AI setup | `available: false` |
| ADM-26 [e2e] | AI endpoints return comingSoon, never an error, when unconfigured | `POST /api/ai/grammar` before any AI setup | 201, `{ comingSoon: true }` |
| ADM-27 [e2e] | Enabling AI with an API key flips status to available | `PATCH /api/admin/settings/ai` with `enabled: true` + `apiKey`, then re-check status | `available: true`; API key readable back decrypted on `GET /api/admin/settings/ai` (ciphertext in the DB column) |
| ADM-28 | Full AI Study Tools flow with a real key | With a valid Anthropic API key configured, use each of the 6 tools in `/student/ai-tools` | Each returns a real, non-empty completion; no tool errors out |

---

## Running the automated suite

```bash
cd backend
# Requires a disposable Postgres + Redis (docker compose up -d postgres redis
# works, or point DB_NAME at a throwaway database — schema is dropped and
# recreated on every run, see jest-e2e-setup.ts / app.module.ts dropSchema).
npm run test:e2e
```

Expected: **45/45 passing** across `visitor`, `student`, `teacher`, and
`admin` spec files (verified in this build — see `docs/ROADMAP.md`).

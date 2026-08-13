# REST API Specification (v0.3 — full MVP, including AI)

Base URL: `http://localhost:3000/api` — full interactive spec is auto-generated
at `GET /api/docs` (Swagger UI) once the backend is running.

All authenticated routes require `Authorization: Bearer <accessToken>`.
`/auth/login` is rate-limited to 5 requests/minute/IP.

## Auth
| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/auth/login` | – | `{ email, password }` → tokens + user |
| POST | `/auth/refresh` | – | `{ refreshToken }` → rotated tokens |
| POST | `/auth/logout` | – | `{ refreshToken }` → revokes it |

## Public Marketing Site
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/courses/public` | – | Published courses only |
| GET | `/public/blogs` | – | Published blog posts |
| GET | `/public/blogs/:slug` | – | Single post |
| POST | `/public/registrations` | – | Submit registration form → creates a Lead, notifies admins |

## Student
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/me` | student+ | Current profile |
| GET | `/courses/my-courses` | student | Only enrolled courses + progress |
| GET | `/courses/:id` | student | Full module/lesson tree — 404 if not enrolled |
| POST | `/quizzes/:id/submit` | student | Grades quiz, unlocks next lesson if passed |
| POST | `/exams/:id/start` | student | 403 unless all lessons passed |
| POST | `/exams/:id/submit` | student | Grades exam, strength/weakness analysis, issues certificate on pass |
| GET | `/payments/available-methods` | – | Which gateways are currently enabled+configured |
| POST | `/payments/checkout` | student | `{ courseId, method, returnUrl }` → redirect URL |
| GET | `/payments/my-payments` | student | Own payment history |
| GET | `/notifications/my` | any authenticated | Own notification inbox, newest first |
| PATCH | `/notifications/:id/read` | any authenticated | Mark one notification read |
| PATCH | `/notifications/read-all` | any authenticated | Mark all read |

## Teacher (and Admin/Super Admin — same endpoints, ownership-checked for teachers)
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/courses/:id` | teacher (assigned) | Same student endpoint, ownership-checked instead of enrollment-checked |
| GET | `/courses/:id/progress` | teacher/admin | Every enrolled student's progress % and status on this course |
| GET | `/admin/courses` | teacher/admin | List all courses (teacher UI filters client-side by assignment for now) |
| GET | `/admin/courses/:id/full` | teacher/admin | Full tree: modules → lessons → quiz → questions → options, + exam question bank |
| POST | `/admin/courses/:courseId/modules` | teacher (assigned)/admin | Add a module |
| PATCH | `/admin/courses/modules/:moduleId` | teacher (assigned)/admin | Edit a module |
| DELETE | `/admin/courses/modules/:moduleId` | teacher (assigned)/admin | Delete a module (cascades lessons) |
| PATCH | `/admin/courses/:courseId/modules/reorder` | teacher (assigned)/admin | `{ ids: [...] }` — set module order |
| POST | `/admin/modules/:moduleId/lessons` | teacher (assigned)/admin | Add a lesson |
| PATCH | `/admin/lessons/:id` | teacher (assigned)/admin | Edit a lesson (title, content, `contentUrl` from `/uploads/presign`) |
| DELETE | `/admin/lessons/:id` | teacher (assigned)/admin | Delete a lesson |
| PATCH | `/admin/modules/:moduleId/lessons/reorder` | teacher (assigned)/admin | `{ ids: [...] }` — set lesson order |
| POST | `/admin/lessons/:lessonId/quiz` | teacher (assigned)/admin | Create the lesson's quiz, optionally with nested `questions` |
| PATCH | `/admin/quizzes/:id` | teacher (assigned)/admin | Edit quiz title/pass score/time limit |
| DELETE | `/admin/quizzes/:id` | teacher (assigned)/admin | Delete a quiz |
| POST | `/admin/quizzes/:id/questions` | teacher (assigned)/admin | Add a question (+ options) to a quiz |
| PATCH | `/admin/questions/:id` | teacher (assigned)/admin | Edit a question (replaces options if provided) |
| DELETE | `/admin/questions/:id` | teacher (assigned)/admin | Delete a question |
| POST | `/admin/courses/:courseId/exam` | teacher (assigned)/admin | Create the course's final exam, optionally with nested `questionBank` |
| PATCH | `/admin/exams/:id` | teacher (assigned)/admin | Edit exam settings (time limit, question count, randomize) |
| DELETE | `/admin/exams/:id` | teacher (assigned)/admin | Delete an exam |
| POST | `/admin/exams/:id/questions` | teacher (assigned)/admin | Add a question to the exam's question bank |
| DELETE | `/admin/exam-questions/:id` | teacher (assigned)/admin | Delete a question from the question bank |
| POST | `/uploads/presign` | teacher/admin | `{ folder, filename, contentType }` → presigned S3/MinIO PUT URL + public URL |

## Admin — CRM
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/admin/leads?q=&status=&page=` | admin+ | Search leads |
| PATCH | `/admin/leads/:id/status` | admin+ | Update lead status |
| POST | `/admin/leads/:id/notes` | admin+ | Add a follow-up note |
| PATCH | `/admin/leads/:id/follow-up` | admin+ | Schedule follow-up date |

## Admin — Students
| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/admin/students` | admin+ | Create student, returns temp password, sends welcome notification |
| POST | `/admin/students/:id/assign-course/:courseId` | admin+ | Assign a course |
| PATCH | `/admin/students/:id/reset-password` | admin+ | New temp password |
| PATCH | `/admin/students/:id/suspend` | admin+ | Suspend account |

## Admin — Courses
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/admin/courses` | admin+ (+teacher, see above) | List all courses |
| POST | `/admin/courses` | admin+ | Create course |
| PATCH | `/admin/courses/:id` | admin+/teacher (assigned) | Edit course |
| DELETE | `/admin/courses/:id` | admin+ | Soft-delete course |
| PATCH | `/admin/courses/:id/assign-teacher/:teacherId` | admin+ | Assign a teacher to a course |
| *(+ module/lesson/quiz/exam endpoints listed above)* | | | |

## Admin — Payments
| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/payments/callback/:method` | – (signature-verified) | Gateway IPN/webhook |
| PATCH | `/payments/:id/confirm-bank-transfer` | admin+ | Manually mark a bank-transfer payment as paid → auto-enrolls student |
| POST | `/payments/:id/refund` | admin+ | `{ amount? }` — full or partial refund |
| GET | `/payments/admin/all?status=&page=` | admin+ | List/filter all payments |
| GET | `/payments/admin/settings` | admin+ | List gateway enable/config state |
| PATCH | `/payments/admin/settings/:method` | admin+ | `{ enabled, config }` — turn a gateway on/off, set credentials (encrypted at rest) |

## Admin — Notifications & Campaigns
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/admin/settings/notifications` | admin+ | List channel enable/config state |
| PATCH | `/admin/settings/notifications/:channel` | admin+ | `{ enabled, config }` — turn Email/SMS/Zalo/Telegram on/off (encrypted at rest) |
| POST | `/admin/campaigns/marketing` | admin+ | `{ title, body }` — queue a broadcast to all active students |

## Admin — Statistics
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/admin/statistics/summary` | admin+ | Total/active students, leads, conversion rate, course completion rate, revenue |
| GET | `/admin/statistics/lead-funnel` | admin+ | Lead counts grouped by status |
| GET | `/admin/statistics/course-completion` | admin+ | Per-course enrollment/completion counts |

## Admin — Blog CMS
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/admin/blogs` | admin+ | List all posts (draft + published) |
| POST | `/admin/blogs` | admin+ | Create post |
| PATCH | `/admin/blogs/:id` | admin+ | Edit post |
| DELETE | `/admin/blogs/:id` | admin+ | Soft-delete post |

## Student — AI Study Tools
All gated by auth only (any logged-in role). Every endpoint returns
`{ comingSoon: true }` instead of an error until an admin configures an
API key at `Admin > Settings > AI`.
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/ai/status` | any authenticated | `{ available: boolean }` |
| POST | `/ai/grammar` | any authenticated | `{ text }` → grammar corrections + explanation |
| POST | `/ai/vocabulary` | any authenticated | `{ word, context? }` → definition, examples, synonyms |
| POST | `/ai/toeic-coach` | any authenticated | `{ question }` → TOEIC strategy advice |
| POST | `/ai/writing-evaluation` | any authenticated | `{ essay, prompt? }` → score + structured feedback |
| POST | `/ai/speaking-evaluation` | any authenticated | `{ transcript, prompt? }` → score + feedback (transcript-based) |
| POST | `/ai/study-plan` | any authenticated | `{ currentLevel, targetScore, targetExam, weeklyHours }` → weekly plan |

## Admin — AI Settings
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/admin/settings/ai` | admin+ | Current enable state + config (API key decrypted transparently) |
| PATCH | `/admin/settings/ai` | admin+ | `{ enabled, config: { apiKey, model? } }` — encrypted at rest |

---

**Deferred**: none. Every feature in the original spec, including AI, now
has a working endpoint above.

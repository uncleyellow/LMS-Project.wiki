# Entity Relationship Diagram (Textual)

Source of truth for the schema is `backend/src/database/entities/*.ts` (TypeORM).
This file documents the relationships for quick reference.

```
Role 1───* User *───1 Enrollment *───1 Course 1───* CourseModule 1───* Lesson 1───1 Quiz 1───* Question 1───* QuestionOption
                     │                                                                  │
                     │                                                                  └──1 Lesson (back-ref)
                     │
                     ├──* QuizAttempt (User × Quiz)
                     ├──* ExamAttempt (User × Exam)
                     ├──* Certificate (User × Course)
                     ├──* Payment
                     ├──* RefreshToken
                     └──* Notification

Course 1───* Exam 1───* Question (question bank, exam_id set instead of quiz_id) 1───* QuestionOption
Exam 1───* ExamAttempt

Role *───* Permission   (role_permissions join table)

Lead 1───* LeadNote          (independent of User/Course — pre-enrollment CRM record)

Blog *───1 User (author)

SystemSetting               (generic key/value config: "payments.zalopay", "notifications.telegram", ...)
```

## Table List

| Table | Purpose |
|---|---|
| `users` | All accounts (student/teacher/admin/super_admin), role via FK |
| `roles` | 4 roles: super_admin, admin, teacher, student |
| `permissions` | Fine-grained keys (e.g. `course:create`) for optional per-permission checks beyond role |
| `role_permissions` | Join table |
| `refresh_tokens` | Hashed refresh tokens, rotated on use, revocable |
| `courses` | Title, price, status, assigned teacher |
| `modules` | Belongs to a course, ordered |
| `lessons` | Belongs to a module, ordered, one of 6 content types |
| `enrollments` | **The access-control gate** — student × course, tracks `current_lesson_id` for sequential unlock |
| `quizzes` | 1:1 with lesson, has `pass_score_percent` |
| `questions` | Belongs to a quiz OR an exam question bank |
| `question_options` | Belongs to a question |
| `quiz_attempts` | Student's graded attempt at a lesson quiz |
| `exams` | Final exam per course, random question count, timer |
| `exam_attempts` | Student's graded final-exam attempt, with strength/weakness JSON |
| `certificates` | Issued PDF certificate after passing the final exam |
| `payments` | One row per checkout attempt, gateway-agnostic, method enum |
| `leads` | Public registration form submissions (CRM) |
| `lead_notes` | Admin follow-up notes on a lead |
| `notifications` | Per-channel delivery log (in_app/email/sms/zalo/telegram) |
| `blogs` | CMS content with SEO fields, categories, tags |
| `system_settings` | Runtime-configurable enable flags + credentials for notification channels and payment gateways |

## Key Design Decisions

1. **`enrollments` is the single source of truth for course access.** A student
   query for course content always joins through an ACTIVE enrollment row.
   No enrollment ⇒ 404 (not 403) so course existence isn't leaked.
2. **`enrollments.current_lesson_id`** drives the sequential unlock. It advances
   only when `QuizAttempt.passed = true` for the lesson's quiz. `null` means
   the student has passed every lesson and the final exam is unlockable.
3. **`questions`** is shared between quizzes and the exam question bank via
   two nullable FKs (`quiz_id`, `exam_id`) rather than two separate tables,
   since the shape (type, options, explanation, difficulty) is identical.
4. **`system_settings`** is a generic key/value table instead of dedicated
   columns per gateway/channel, so adding a 6th payment gateway or a new
   notification channel later needs a new provider class, not a migration.

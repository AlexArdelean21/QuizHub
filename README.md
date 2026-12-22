# QuizHub

**Exam prep for Romanian certification and admission tests, built as a multi-tenant SaaS.**
Live at **[quizhub.ro](https://quizhub.ro)**.

Students practise with timed simulations that follow the real exam's rules, review their mistakes and track how ready they are. Schools and training centres get their own isolated organisation: they manage exams and questions, invite students, decide who can access which exam and follow each student's progress. Questions can be imported automatically from PDF or Word documents using Claude.

![QuizHub homepage](docs/screenshots/homepage.jpg)

---

## What it does

**For students**

- **Exam simulation** that mirrors the official format: fixed number of questions, time limit and pass mark, defined per exam.
- **Practice mode** with no timer, filtered by source: all questions, bookmarked, previous mistakes, or questions never seen.
- **Mistake review** after every session, showing your answer next to the correct ones.
- **Statistics**: mastery based on each question's *latest* answer, pass rate, simulation history and study time.
- **Personal exams**: anyone can build their own question set, and public exams can be browsed and saved to favourites.

**For organisations**

- **Self-service onboarding**: create an organisation at signup, pick a plan, then invite students by link or by join code (with an approval queue).
- **Per-exam access control**: give a student access to an exam, optionally with an expiry date, or open an exam to the whole organisation.
- **Question editor** with images, multiple correct answers and answer variants that are shuffled on every attempt.
- **Document AI import**: upload a PDF or DOCX, choose a precision level, and Claude extracts the multiple-choice questions. Usage is billed in credits that renew monthly.
- **Bulk import** of existing question banks from Excel (.xlsx), JSON or plain text.
- **Student analytics** per exam, with an opt-in to share statistics between admins of the same organisation.

**Platform**

- Plan tiers with limits on users, exams and import credits, enforced in the database.
- Email and Google sign-in, light and dark theme, installable as a PWA.
- GDPR: versioned legal documents, recorded consent, re-consent when a document changes, cookie consent that gates analytics, and self-service account deletion.

| | |
|---|---|
| ![Quiz setup](docs/screenshots/quiz-setup.jpg) | ![Mistake review](docs/screenshots/mistake-review.jpg) |
| Choosing between a simulation and practice | Reviewing mistakes after a session |
| ![Admin dashboard](docs/screenshots/admin-dashboard.jpg) | ![Question editor](docs/screenshots/question-editor.jpg) |
| Organisation dashboard and exam management | Question editor with multiple correct answers |
| ![Document AI import](docs/screenshots/document-ai-import.jpg) | ![Student statistics](docs/screenshots/student-stats.jpg) |
| Importing questions from a document | Per-exam student progress (names blurred) |

---

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router, Server Components, Server Actions), React 19, TypeScript |
| UI | Tailwind CSS 4, Radix UI primitives, Recharts, Lucide |
| Backend | Supabase: Postgres, Auth, Storage, Row Level Security, SQL functions (RPC) |
| AI | Anthropic Claude API (Haiku / Sonnet / Opus tiers) with tool use and prompt caching |
| Email | Resend, triggered by Supabase database webhooks |
| Hosting | Vercel (app + daily cron), Supabase (database) |
| Parsing | `pdf-lib`, `mammoth` (DOCX), `exceljs` (spreadsheet import) |

---

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|session cookie| MW[Next.js middleware<br/>refreshes session,<br/>guards private routes]
    MW --> RSC[Server Components<br/>and Server Actions]
    B -->|anon key + user JWT| PG
    RSC -->|user session client| PG[(Supabase Postgres<br/>RLS on every table)]
    RSC -->|service role, server only,<br/>after explicit role check| PG
    RSC --> ST[(Supabase Storage)]
    RSC -->|document chunks| CL[Claude API]
    PG -->|database webhooks| WH[/api/webhooks/] --> RS[Resend email]
    CRON[Vercel cron, daily] --> CU[/api/cron/cleanup-document-ai/]
```

**Request flow.** `middleware.ts` refreshes the Supabase session on every request and redirects anonymous visitors away from private routes. Pages are mostly Server Components that query Postgres with the *user's own* session, so Row Level Security applies to every read. Mutations go through Server Actions or SQL functions.

**Two kinds of database client.**
- `lib/supabase/server.ts` and `lib/supabase/client.ts` act as the signed-in user. RLS decides what they can see.
- `lib/supabase/admin.ts` uses the service role and is marked `server-only`. It is used only after `requireAdminContext()` / `requireSuperAdminContext()` (`lib/auth/admin-context.ts`) has checked the caller's role, and it is scoped to the caller's organisation through `scopedOrgId`.

**Business logic in the database.** Anything that has to be atomic or must not be bypassable lives in SQL functions: creating an organisation at signup, join requests and approvals, plan limits (`check_org_limits`), credit consumption and refunds for Document AI, leaving an organisation, account deletion and statistics. The schema is versioned in [`supabase/migrations`](supabase/migrations).

**Document AI pipeline** (`lib/document-ai`). The page count is checked in the browser before upload; on the server the document is split into 18-page chunks with a one-page overlap so questions that cross a page boundary are not lost, and each chunk is sent to Claude with a strict tool schema (`extrage_intrebari`). Before each chunk, credits are reserved atomically in Postgres; the real cost is computed from token usage, including prompt-cache reads and writes. Imported questions are deduplicated by a normalised content hash. A daily cron deletes uploaded source documents after 7 days and closes abandoned sessions with a refund.

### Domain model

The codebase uses Romanian names for domain tables. A short glossary:

| Table | Meaning |
|---|---|
| `organizatii` | Organisations (tenants), with their plan and credit balance |
| `profiles` | One row per user: `role` (`super_admin`, `org_admin`, `user`) and `org_id` |
| `examene` | Exams: organisation, personal (owner) or public, plus simulation rules |
| `intrebari` | Questions, answer variants, correct answers, explanation, image |
| `acces_examene` | Which user can take which exam, with optional expiry |
| `istoric_raspunsuri`, `status_invatare` | Every answer given, and the latest status per question |
| `sesiuni_simulare`, `sesiuni_practica` | Finished sessions, used for statistics |
| `invite_tokens`, `org_join_requests` | Invite links and join-by-code requests |
| `legal_documents`, `user_consents` | Versioned legal texts and recorded consent |

---

## Security

QuizHub holds exam answer keys that organisations pay to protect, so the main risk is one tenant (or one student) reading data they should not see. The Supabase anon key ships in the browser bundle, which means anyone can talk to the database API directly. **The application UI is therefore not a security boundary; Postgres Row Level Security is.** Every rule below is enforced in the database, and the application code is a second layer.

### Roles and tenant isolation

| Role | Scope |
|---|---|
| `super_admin` | All organisations |
| `org_admin` | Their own organisation only |
| `user` | Exams they are allocated to, their personal exams, and public exams |

Read access to exams and questions is defined in [`20260904100000_rls_exam_access_baseline.sql`](supabase/migrations/20260904100000_rls_exam_access_baseline.sql):

| Who | Exam visible | Questions and answers visible |
|---|---|---|
| `org_admin` | Whole organisation | Whole organisation |
| User, exam open to the whole organisation | Yes | Yes |
| User with a valid allocation | Yes | Yes |
| User whose allocation expired | Yes (history and stats are kept) | **No** |
| User with no allocation | No | No |
| Owner of a personal exam | Yes | Yes |
| Any signed-in user, public exam | Yes | Yes |

Policies call small `STABLE SECURITY DEFINER` helpers with a pinned `search_path` (`get_my_role()`, `get_my_org()`, `my_readable_exam_ids()`), so a policy can read `profiles` and `acces_examene` without recursing into those tables' own RLS.

### Privilege escalation

A user must never be able to change their own `role` or `org_id`. This is enforced in three layers on `profiles`:

1. **Column grants.** Table-wide `UPDATE` is revoked from `anon` and `authenticated`, then granted back only on the self-service columns (name, email, activity). `INSERT` on the privileged columns is revoked too.
2. **Triggers.** A `BEFORE UPDATE` trigger rejects any change to privileged fields coming from `anon` or `authenticated`, and a `BEFORE INSERT` trigger forces safe defaults. Both use `current_user`, so legitimate `SECURITY DEFINER` paths such as the signup trigger are unaffected.
3. **Server-side role checks.** Admin Server Actions re-read the caller's role from the database on every call and never trust a role sent by the client. Unknown or legacy role values are normalised down to `user`.

Every role or organisation change goes through a service-role Server Action or a `SECURITY DEFINER` function that validates the caller with `auth.uid()`.

### Storage

Question images are stored under `{exam_id}/{question_id}/…`. Storage policies only allow listing objects that belong to questions the caller can already read, and only allow an admin to upload into folders of exams their organisation owns ([`20260904110000_storage_question_images_rls.sql`](supabase/migrations/20260904110000_storage_question_images_rls.sql)).

### Other controls

- **Invite tokens** are 256-bit random values, validated by format before any query, and consumed with an atomic `UPDATE … WHERE used_at IS NULL` so a token cannot be used twice.
- **Webhooks and cron** endpoints require a shared secret.
- **Webhook emails** escape every database value before it is placed into HTML.
- **Document AI** checks file type, size (15 MB) and page count (80) before spending credits, and credit consumption is atomic with a small fixed overdraft limit.
- **Cookie consent** gates analytics, and auth cookies are scoped by a "remember me" choice.

### How the policies were hardened

The RLS layer was audited and rewritten in several numbered passes (F-01 to F-04 and the September 2026 baseline). Each migration documents the issue it closed, how it was measured, and what was verified afterwards. Two examples:

- An early policy let any signed-in user read every organisation's questions and answer keys. Scoping to the organisation fixed the cross-tenant leak; a later pass found that students could still read answer keys for exams in their own organisation that they were not allocated to (57 of 71 questions in the test organisation), and closed that too.
- The `question-images` bucket allowed anonymous listing and cross-tenant uploads. Policies are now scoped by exam and organisation.

The comments in those migrations also record the lessons learned, for example that a policy on table X must not call a function that re-reads X (new rows become invisible to `INSERT … RETURNING`), and that every new policy is tested with `INSERT … RETURNING` for every role, not only with `SELECT`.

**Known limitation.** `question-images` is still a public bucket, so an image URL that someone already has stays reachable. URLs are unguessable and are only handed out through RLS-protected rows; moving to a private bucket with signed URLs is planned.

---

## Running locally

Requirements: Node.js 20+, a Supabase project, and optionally keys for Anthropic and Resend.

```bash
npm install
# create .env.local with the variables below
npm run dev                  # http://localhost:3000
```

| Variable | Used for |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase client |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only admin operations |
| `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_APP_URL` | Auth redirects and links in emails |
| `ANTHROPIC_API_KEY` | Document AI import |
| `RESEND_API_KEY`, `ADMIN_EMAIL` | Notification emails |
| `SUPABASE_WEBHOOK_SECRET` | Authenticating database webhooks |
| `CRON_SECRET` | Authenticating the Vercel cron job |

Apply the database schema with the Supabase CLI:

```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

---

## Project structure

```
app/                 Routes (App Router): quiz, my-exams, statistics, admin, org signup, legal, API routes
components/          UI by feature: quiz, admin, statistici, my-exams, profile, legal, ui
lib/
  auth/              Role model, admin context, invite tokens
  supabase/          Browser, server, middleware and service-role clients
  quiz/              Question selection, shuffling, statistics
  document-ai/       Parsing, chunking, Claude extraction, pricing
  legal/             Consent recording and re-consent checks
supabase/migrations  Schema, RLS policies and SQL functions
middleware.ts        Session refresh and route protection
```

---

Built by [Alexandru Ardelean](https://github.com/AlexArdelean21).

# QuizHub

**Live: [quizhub.ro](https://quizhub.ro)**

QuizHub is an exam preparation platform for Romanian learners and the organizations that train them. Students practise on simulations that match the official exams (timer, pass mark, random questions from the pool), from professional certifications to university admission. Training centers, schools and teachers get their own private organization where they publish exams, manage their students and follow their progress.

The interface is in Romanian.

## Features

**For students**
- **Exam simulation:** a countdown timer, a pass mark and questions drawn at random from the exam's pool, exactly like the real exam.
- **Practice mode:** unlimited practice with instant feedback on every answer.
- **Personal statistics:** readiness level, progress across simulations, mastery per question and the questions you keep missing.
- **Personal exams:** build your own question sets alongside the ones your organization assigns.

**Multi-tenant organizations**
- Every organization is a separate tenant with its own exams, students and statistics. Isolation is enforced in the database with Postgres Row Level Security, not only in the UI.
- Three roles: `super_admin` (platform owner), `org_admin` (runs one organization) and `user` (student). Unknown or legacy roles are always demoted to `user`, so a stale record can never grant elevated access.
- Students join with an organization code or an invite link, and admins approve or reject join requests.
- Organization admins see per-student and per-exam statistics and decide who can access which exam.
- Tiered plans per organization with limits on admins, students and exams.

**Importing questions**
- **Excel (.xlsx), JSON or plain text** imports for existing question banks.
- **AI document import:** upload a PDF or Word document and QuizHub extracts the questions with the Claude API. Large documents are split into page chunks, each question gets a confidence score for review, and organizations pay for imports with credits calculated from the real token usage (prompt caching included). Three quality levels map to different models.
- Duplicate questions are detected with a content hash.
- Questions can include images, stored in Supabase Storage behind access rules.

**Privacy and GDPR**
- Versioned privacy policy, terms and cookie policy, with consent recorded per user and per document version. Users are asked to accept again when a document changes.
- Cookie consent banner.
- Self-service account deletion and leaving an organization.
- Uploaded source documents are deleted automatically after 7 days by a daily cron job, and abandoned import sessions are closed with their credits refunded.
- Security hardening migrations: profile fields users must not edit are locked, cross-tenant reads are blocked and write access to exams is limited by role.

**Other**
- Email and Google sign-in, password reset.
- Email notifications via Resend, triggered by Supabase database webhooks: new signups and join requests for admins, and access granted, request approved or rejected and promotion to admin for users.
- Light and dark theme, installable as a PWA.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router, Server Actions), React 19, TypeScript |
| UI | Tailwind CSS 4, Radix UI primitives, lucide-react, Recharts, Embla Carousel |
| Backend | Supabase: Postgres with Row Level Security, Auth, Storage, RPC functions, database webhooks |
| AI | Anthropic Claude API for document question extraction |
| Documents | pdf-lib (PDF), mammoth (DOCX), ExcelJS (XLSX) |
| Email | Resend |
| Hosting | Vercel, with Vercel Cron, Analytics and Speed Insights |

## Project structure

```
app/                 Routes: homepage, login/signup, dashboard, admin, my-exams, legal, API routes
  admin/             Organization and platform admin (exams, join requests, tiers, AI import)
  api/cron/          Daily cleanup of AI import uploads
  api/webhooks/      Supabase webhooks that send admin emails
components/          UI grouped by feature (quiz, admin, org, statistici, legal, ...)
lib/
  auth/              Roles, admin context, invite tokens, Google sign-in
  document-ai/       Document parsing, chunking, Claude extraction, credit pricing
  exams/             Excel and text import parsers
  legal/             Consent recording and versioning
  supabase/          Browser, server and service-role clients, session middleware
supabase/migrations/ Database schema, RLS policies and RPC functions
content/legal/       Privacy policy, terms and cookie policy (Markdown)
```

## Running locally

Requirements: Node.js 20+ and a Supabase project.

```bash
npm install
# create .env.local with the variables below
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

Apply the database schema with the Supabase CLI:

```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

### Environment variables

| Variable | Used for |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public (anon) key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only admin operations |
| `SUPABASE_WEBHOOK_SECRET` | Verifies Supabase database webhooks |
| `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_APP_URL` | Absolute URLs for redirects and emails |
| `ANTHROPIC_API_KEY` | AI document import |
| `RESEND_API_KEY`, `ADMIN_EMAIL` | Admin notification emails |
| `CRON_SECRET` | Protects the cleanup cron endpoint |

## Author

Built by [Alex Ardelean](https://github.com/AlexArdelean21).

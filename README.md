# KANDID

**A multi-tenant applicant tracking system (ATS) for small hiring teams.**
Companies publish job offers on a public job board, candidates apply with a PDF résumé, and recruiters move each application through a drag-and-drop hiring pipeline. Every company only ever sees its own data.

![Laravel 12](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Tests: 14 feature tests](https://img.shields.io/badge/tests-14_feature_tests-brightgreen)

---

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Multi-tenancy and security](#multi-tenancy-and-security)
- [Data model](#data-model)
- [API reference](#api-reference)
- [Getting started](#getting-started)
- [Tests](#tests)
- [Project structure](#project-structure)
- [Engineering decisions](#engineering-decisions)
- [Author](#author)

---

## Features

### For recruiters
- **Company workspace.** Registering creates a company and its first recruiter in one database transaction. Teammates join through an emailed invitation link that expires after 48 hours.
- **Job offers.** Create, edit, archive and delete offers (`draft` → `active` → `archived`), with a rich-text description (Tiptap) and colour-coded tags.
- **Hiring pipeline.** A Kanban board per offer with five stages (`screening`, `interview`, `technical`, `hired`, `rejected`) and a search by candidate name or email. Cards are drag-and-drop: the UI updates immediately and re-syncs from the server if the save fails.
- **Candidate notes.** Recruiters comment on each application. Only a note's author can delete it.
- **Dashboard.** Active offers, total applications, hires, conversion rate, week-over-week change, a 30-day applications trend, pipeline breakdown and the top 5 offers (Recharts).
- **Activity feed.** New applications, stage changes and notes are logged per company.
- **Profiles.** User photo and company logo upload with in-browser cropping.
- **Email alerts.** The recruiter who created an offer gets a queued email when someone applies.

### For candidates
- **Public job board** listing active offers only, 12 per page.
- **One-page application** with a PDF résumé (max 2 MB). Applying twice to the same offer is blocked.

### For the platform admin
- Platform-wide statistics, plus the list of companies and users with the option to delete them. Admin accounts cannot be deleted.

---

## Architecture

KANDID is split into two applications that talk over a JSON REST API.

```mermaid
flowchart LR
    subgraph Client["frontend/ · React 19 SPA (Vite)"]
        Pages["Pages<br/>(React Router)"] --> Ctx["AuthContext<br/>ProtectedRoute / AdminRoute"]
        Pages --> Api["Axios instance<br/>Bearer token + 401 handler"]
    end

    subgraph Server["Laravel 12 API"]
        Routes["routes/api.php<br/>auth:sanctum · throttle · admin"] --> Ctrl["Controllers<br/>(thin)"]
        Ctrl --> Req["Form Requests<br/>(validation)"]
        Ctrl --> Svc["Services<br/>Auth · Application · Dashboard"]
        Svc --> Models["Eloquent models<br/>+ company scopes"]
        Ctrl --> Res["API Resources<br/>(response shape)"]
    end

    Api -- "JSON over HTTPS" --> Routes
    Models --> DB[("SQLite / MySQL")]
    Svc -. "queued mail" .-> Queue[["Database queue"]]
```

| Layer | Responsibility |
| --- | --- |
| **Controllers** | Receive the request, call a service or a scoped query, return a resource. No business rules. |
| **Form Requests** | Validate input (`StoreJobOfferRequest`, `ApplyToJobRequest`, `MoveApplicationRequest`, …). |
| **Services** | Business logic that spans models: registration and invitations (`AuthService`), tenant-checked application access (`ApplicationService`), dashboard aggregates (`DashboardService`). |
| **API Resources** | A consistent JSON shape for offers, applications, candidates and notes. |
| **Frontend** | One Axios instance adds the Sanctum token to every request and logs the user out on `401`. Routes are guarded by role. |

---

## Multi-tenancy and security

All recruiter data belongs to a company. Isolation is enforced **on the server**, never only in the UI:

| Concern | How it is handled |
| --- | --- |
| Tenant isolation | Every job-offer query is filtered by the user's company (`JobOffer::forCompany()` scope or a `company_id` condition). Applications and notes are reached through their job offer, and access is refused when its `company_id` differs from the user's. |
| Authentication | Laravel Sanctum personal access tokens. Logging out revokes every token of the user. |
| Roles | `recruiter` and `admin`. `/api/admin/*` routes sit behind `AdminMiddleware`, and only a note's author can delete it. |
| Invitations | Random 32-character tokens that expire after 48 hours. The email used to register must match the invited email. |
| Rate limiting | Login and register: 10 requests per minute. Public apply: 5 requests per minute. |
| XSS | Job descriptions are sanitised with DOMPurify before being rendered as HTML. Values in notification emails are escaped. |
| Uploads | Résumés: PDF only, 2 MB max. Photos and logos: JPEG, PNG or WebP, 2 MB max. |
| CORS | Restricted to `FRONTEND_URL`. |
| Data safety | Soft deletes on companies, job offers and applications. Registration and Kanban reordering run inside database transactions. |

These rules are covered by feature tests (see [Tests](#tests)). For example, `test_user_cannot_see_other_company_jobs` and `test_recruiter_cannot_move_other_company_application` check that one company cannot read or change another's data.

---

## Data model

```mermaid
erDiagram
    COMPANY ||--o{ USER : employs
    COMPANY ||--o{ JOB_OFFER : publishes
    COMPANY ||--o{ TAG : owns
    COMPANY ||--o{ INVITATION : sends
    COMPANY ||--o{ ACTIVITY : logs
    USER ||--o{ JOB_OFFER : creates
    USER ||--o{ NOTE : writes
    JOB_OFFER ||--o{ APPLICATION : receives
    JOB_OFFER }o--o{ TAG : "tagged with"
    CANDIDATE ||--o{ APPLICATION : submits
    APPLICATION ||--o{ NOTE : has
```

- **Candidates** are shared across companies and identified by email, so one person can apply to several companies.
- **Applications** store a pipeline `status` and a `kanban_order` that keeps cards in place within a column.
- Frequently filtered columns (`company_id`, `status`, `job_offer_id`, `candidate_id`, `application_id`, `email`) are indexed.

---

## API reference

All routes are prefixed with `/api`. 🔒 = Sanctum token required.

<details>
<summary><b>Authentication and account</b></summary>

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/register` | Create a company and its first recruiter, or join a company with `invite_token` |
| POST | `/login` | Get a token |
| POST | `/logout` 🔒 | Revoke all tokens of the user |
| GET / PATCH | `/user` 🔒 | Current user (with company) |
| GET / PATCH | `/profile` 🔒 | Recruiter profile |
| POST / DELETE | `/profile/photo` 🔒 | Upload or remove the profile photo |
| GET / PATCH | `/company` 🔒 | Company profile |
| POST / DELETE | `/company/logo` 🔒 | Upload or remove the company logo |
| POST | `/team/invite` 🔒 | Email an invitation link to a teammate |

</details>

<details>
<summary><b>Job offers and tags</b></summary>

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/job-offers` 🔒 | Company offers with applications counted per stage |
| POST | `/job-offers` 🔒 | Create an offer |
| GET / PUT / DELETE | `/job-offers/{id}` 🔒 | Read, update or soft-delete an offer |
| GET / POST | `/tags` 🔒 | List or create company tags |
| PUT / DELETE | `/tags/{id}` 🔒 | Update or delete a tag |
| POST | `/job-offers/{id}/tags` 🔒 | Set the tags of an offer (company tags only) |
| DELETE | `/job-offers/{id}/tags/{tagId}` 🔒 | Remove a tag from an offer |

</details>

<details>
<summary><b>Pipeline, notes, dashboard</b></summary>

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/job-offers/{jobOfferId}/applications` 🔒 | Applications of an offer, ordered for the Kanban |
| GET | `/applications/{id}` 🔒 | One application with candidate and notes |
| PUT | `/applications/{id}/move` 🔒 | Change the stage and position of one card |
| PUT | `/applications/reorder` 🔒 | Save a whole column order in one transaction (max 100 cards) |
| DELETE | `/applications/{id}` 🔒 | Soft-delete an application |
| GET / POST | `/applications/{applicationId}/notes` 🔒 | List or add notes |
| DELETE | `/notes/{id}` 🔒 | Delete your own note |
| GET | `/dashboard` 🔒 | Company statistics |
| GET | `/activities` 🔒 | Company activity feed |

</details>

<details>
<summary><b>Public job board</b></summary>

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/public/jobs` | Active offers, 12 per page |
| GET | `/public/jobs/{id}` | One active offer |
| POST | `/public/jobs/{id}/apply` | Apply with `first_name`, `last_name`, `email`, `phone`, optional `sex` and a PDF `resume` (multipart) |

</details>

<details>
<summary><b>Admin</b> (role <code>admin</code>)</summary>

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/admin/stats` 🔒 | Platform totals |
| GET | `/admin/companies` 🔒 | Companies with user and offer counts |
| GET | `/admin/users` 🔒 | All users |
| DELETE | `/admin/companies/{id}` 🔒 | Delete a company |
| DELETE | `/admin/users/{id}` 🔒 | Delete a user (admins cannot be deleted) |

</details>

---

## Getting started

### Prerequisites

- PHP 8.2+ and Composer
- Node.js 20.19+ (or 22.12+) and npm, as required by Vite 7
- SQLite (default) or MySQL 8

### 1. Back end (Laravel API)

```bash
git clone https://github.com/youssef-boudouar/KANDID.git
cd KANDID

composer install
cp .env.example .env
php artisan key:generate

touch database/database.sqlite     # default DB_CONNECTION=sqlite
php artisan migrate
php artisan storage:link           # serves résumés, photos and logos

php artisan serve                  # http://localhost:8000
```

New-application emails are queued. Run a worker in a second terminal to send them:

```bash
php artisan queue:work
```

With the default `MAIL_MAILER=log`, emails (including invitation links) are written to `storage/logs/laravel.log` instead of being sent.

### 2. Front end (React SPA)

```bash
cd frontend
npm install
echo "VITE_API_URL=http://localhost:8000/api" > .env
npm run dev                        # http://localhost:5173
```

`VITE_API_URL` must be set: the pipeline page reads it to build résumé links. Keep `FRONTEND_URL` in the back-end `.env` equal to the front-end address, because CORS and invitation links use it.

### 3. Demo data (optional, MySQL)

`DemoSeeder` fills the app with a demo company, an admin and three recruiters, eight job offers, tags, candidates, applications, notes and activity. It uses MySQL-specific statements, so switch to MySQL first:

```bash
# .env: DB_CONNECTION=mysql, DB_DATABASE=kandid, DB_USERNAME=..., DB_PASSWORD=...
php artisan migrate:fresh
php artisan db:seed --class=DemoSeeder
```

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@kandid.com` | `password` |
| Recruiter | `sara@kandid.com` | `password` |

---

## Tests

The suite runs on an in-memory SQLite database (see `phpunit.xml`) and resets it for every test. After the back-end setup above:

```bash
php artisan test
```

14 feature tests focus on the rules that matter most in a multi-tenant app: who can see and change what.

| File | What it checks |
| --- | --- |
| `AuthTest` | Register with a company · log in · reject a wrong password · reject an expired invitation |
| `JobOfferTest` | Create an offer · **cannot see another company's offers** · validation fails without a title |
| `ApplicationTest` | Apply to an active offer · cannot apply to a draft offer · **cannot move another company's application** |
| `NoteTest` | Add a note · only the author can delete a note |
| `AdminTest` | Admin can read platform stats · **non-admins get 403 on admin routes** |

---

## Project structure

```
KANDID/
├── app/
│   ├── Http/
│   │   ├── Controllers/      # thin controllers (Auth, JobOffer, Application, Note, Tag, Dashboard, Admin, …)
│   │   ├── Middleware/       # AdminMiddleware
│   │   ├── Requests/         # Form Request validation
│   │   └── Resources/        # API Resources (JSON shape)
│   ├── Mail/                 # NewApplicationNotification (queued)
│   ├── Models/               # Company, User, JobOffer, Candidate, Application, Note, Tag, Invitation, Activity
│   └── Services/             # AuthService, ApplicationService, DashboardService
├── database/
│   ├── migrations/           # schema, indexes, soft deletes
│   └── seeders/              # DemoSeeder (MySQL), FakeDataSeeder
├── routes/api.php            # every API route
├── tests/Feature/            # 14 feature tests
├── docs/                     # implementation plan used for the upgrade
└── frontend/                 # React 19 + Vite 7 + Tailwind CSS 4 SPA
    └── src/
        ├── api/axios.js      # shared Axios instance
        ├── context/          # AuthContext, ProtectedRoute, AdminRoute
        ├── components/       # navbars, rich-text editor, image cropper, toast, skeletons
        └── pages/            # Dashboard, JobOffers, KanbanBoard, PublicJobs, Admin, …
```

---

## Engineering decisions

- **Thin controllers, explicit layers.** Validation lives in Form Requests, output in API Resources and cross-model logic in services. Each controller method stays short and readable.
- **Tenant checks in one place.** `ApplicationService::checkAuthorization()` resolves an application through its job offer and compares companies. Every read, move and delete goes through it.
- **Atomic multi-step writes.** Creating a company with its owner, and saving a reordered Kanban column, either fully succeed or change nothing.
- **Optimistic UI.** Drag-and-drop feels instant. A failed save reloads the board from the server instead of leaving it in a false state.
- **Planned, incremental delivery.** The upgrade from MVP to the current version followed a written plan (`docs/superpowers/plans/`) split into small tasks. It was delivered as small commits that follow the [Conventional Commits](https://www.conventionalcommits.org/) style (`feat:`, `fix:`, `refactor:`, `test:`, `perf:`, `security:`).

---

## Author

**Youssef Boudouar**, Full-Stack & AI developer, YouCode (UM6P)
[LinkedIn](https://www.linkedin.com/in/youssef-boudouar-b68520396/) · [GitHub](https://github.com/youssef-boudouar)

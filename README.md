# Student Evaluation System

A school management and academic reporting platform built with Next.js. It handles student records, grading, transcripts, and role-based dashboards for admins, teachers, parents, and students — the kind of system a secondary school or university department would use to run a full academic term: enrolling students into classes, recording grades per subject, and generating transcripts and bulk reports at the end of the cycle.

## Tech Stack

- **Next.js 16 (App Router)** — both the UI and the API routes live in one app
- **React 19** + **TypeScript**
- **Sequelize ORM** over **MySQL**
- **JWT** (`jsonwebtoken`) for authentication, tokens read from the `Authorization: Bearer` header
- **Tailwind CSS 4** for styling
- **react-hook-form** + **zod** for form handling and validation
- **jsPDF** / **jsPDF-AutoTable** for generating PDF transcripts and reports
- **bcryptjs** for password hashing

## Architecture

```mermaid
flowchart TD
    subgraph Client["Browser"]
        Login["/login"]
        AdminDash["/dashboard/admin"]
        TeacherDash["/dashboard/teacher"]
        ParentDash["/dashboard/parent"]
        StudentDash["/dashboard/student"]
    end

    subgraph Server["Next.js App Router (same deployment)"]
        AuthAPI["/api/auth"]
        StudentsAPI["/api/students"]
        TeachersAPI["/api/teachers"]
        ParentsAPI["/api/parents"]
        ClassesAPI["/api/classes"]
        SubjectsAPI["/api/subjects"]
        GradesAPI["/api/grades"]
        ReportsAPI["/api/reports"]
        TranscriptsAPI["/api/transcripts"]
        AcademicYearsAPI["/api/academic-years"]
        AuthLib["auth.ts (JWT sign/verify)"]
    end

    DB[("MySQL\nvia Sequelize")]

    Login --> AuthAPI
    AdminDash --> StudentsAPI & TeachersAPI & ParentsAPI & ClassesAPI & SubjectsAPI & AcademicYearsAPI
    TeacherDash --> GradesAPI & StudentsAPI
    ParentDash --> ReportsAPI & TranscriptsAPI
    StudentDash --> GradesAPI & TranscriptsAPI

    AuthAPI --> AuthLib
    StudentsAPI & TeachersAPI & ParentsAPI & ClassesAPI & SubjectsAPI & GradesAPI & ReportsAPI & TranscriptsAPI & AcademicYearsAPI --> DB
```

The Sequelize models (`src/lib/db/models`) reflect the actual domain: `Student`, `Parent`, `StudentParent` (a join model linking parents to their children), `Class`, `Subject`, `Grade`, `AcademicYear`, and `User` (for login across all roles).

## Features

- **Role-based dashboards** — separate views for admin, teacher, parent, and student under `/dashboard/<role>`
- **Academic structure management** — academic years, classes, and subjects are modeled and managed by admins
- **Grading** — teachers record grades per student per subject per academic year
- **Transcripts** — generated per student, pulled together from grade records across subjects
- **Bulk report generation** (`BulkReportGenerator.tsx`) — exports PDFs for multiple students at once using jsPDF + AutoTable, zipped with JSZip
- **Parent access** — parents are linked to their children via `StudentParent` and can view reports/transcripts for their own kids only
- **JWT-based auth** — stateless sessions via signed tokens rather than server-side session storage

## Local Setup

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Create a `.env` file** in the project root:

   ```dotenv
   # MySQL connection
   DB_NAME=your_database_name
   DB_USER=your_database_user
   DB_PASSWORD=your_database_password
   DB_HOST=127.0.0.1
   DB_PORT=3306

   # Auth
   JWT_SECRET=a-long-random-string

   # Branding
   NEXT_PUBLIC_APP_NAME=Student Evaluation System
   ```

   Never commit this file — it's already gitignored.

3. **Seed the database** (required before first run — this is what actually creates the tables via Sequelize and populates initial data):

   ```bash
   npm run seed
   ```

4. **Start the dev server**

   ```bash
   npm run dev
   ```

   The app runs on [http://localhost:8080](http://localhost:8080) (note: not the default 3000 — this project pins port 8080 in its `dev`/`start` scripts).

### Other commands

```bash
npm run build         # production build
npm run start          # production server
npm run lint            # eslint
npm run seed:deploy     # seed without loading .env via dotenv-cli (for environments that inject env vars directly)
npm run deploy          # seed:deploy + build, useful as a single release step
```

## Deployment

This app needs a persistent MySQL database and a Node runtime for its API routes, so it isn't a pure static site — Vercel's standard Next.js hosting works for the app itself, but the database has to be hosted separately.

**Suggested free-tier path:**

1. **Database** — provision a free MySQL instance on [Railway](https://railway.app) or [Aiven](https://aiven.io) (both have free MySQL tiers). Note the host, port, user, password, and database name.
2. **App** — deploy this repo to [Vercel](https://vercel.com) (Next.js is a first-class target there):
   - Import the GitHub repo in the Vercel dashboard
   - Set the environment variables from the `.env` list above in Project Settings → Environment Variables
   - Vercel will run `npm run build` automatically
3. **Seed the production database** once, either by running `npm run seed:deploy` locally against the production `DB_*` credentials, or by wiring it into a one-off deploy hook.
4. Point `NEXT_PUBLIC_APP_NAME` and any other public-facing config at your production values.

If you'd rather self-host everything together, the app and a MySQL container both run fine behind Docker on a single free-tier VM (e.g. Render's free web service + a managed MySQL add-on, or Railway's combined app+DB free tier).

---

Developed by [Nfor Nde Nyambi](https://nde.ndetek.com)

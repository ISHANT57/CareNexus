# CareNexus

A multi-tenant patient management platform for hospital groups and their clinics: patients, appointments, care programmes, staff and reporting, kept separate per tenant.

**Live demo:** https://carenexusweb-q5ijcqplh-ishant57s-projects.vercel.app/

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## Overview

CareNexus (internally "Caremesh PMS") is a React single-page app backed by an Express REST API and a PostgreSQL database. Each tenant, such as a hospital brand, is organised into areas and clinics. Staff are assigned to clinics and programmes, and every patient, appointment, task and report is scoped to the signed-in user's tenant. The patient model follows UK NHS conventions (NHS number, GP details, referrals). The bundled demo data uses Mumbai hospital brands and localities.

Built during an internship at GoQii.

## Features

- **Multi-tenancy:** tenant → area → clinic hierarchy. Tenant scoping is enforced in API middleware, and super admins can switch tenants.
- **Role-based access:** roles include super admin, area admin, clinic admin, doctor, operator and staff, with a per-module read/write permission model.
- **Patients:** registration, detail view with GP details, referrals and journey events, doctor assignment, and CSV bulk import.
- **Appointments and consultations:** scheduling and consultation records per patient.
- **Care programmes:** programme setup, patient enrolment, and outcome metrics tracked per patient.
- **Care tasks:** tasks with status and priority.
- **Risk scoring:** a nightly job (02:00) gives each patient a 0–100 risk score based on missed appointments, overdue tasks, consultation gaps, missing outcome improvement and programme non-compliance.
- **Reports and dashboard:** enrolment, consultation, appointment, outcome and follow-up statistics by clinic, programme and doctor, charted with Recharts.
- **Communications:** SMS through Twilio and email through SMTP (Nodemailer), plus in-app notifications.
- **Audit log:** before and after snapshots of entity changes.
- **Auth:** JWT access and refresh tokens in HttpOnly cookies, bcrypt password hashing, CSRF middleware, and rate limiting in production.
- **File uploads:** patient files go to local disk through a storage interface that can be swapped for another provider.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, Vite 7, TypeScript, Tailwind CSS 4, Radix UI, TanStack Query, wouter, React Hook Form, Zod, Recharts |
| API | Node.js, Express 5, Prisma 6, Zod, Pino, node-cron, Multer, csv-parse, Twilio, Nodemailer |
| Database | PostgreSQL (Neon in production). An optional MySQL mirror is fed by a background sync worker. |
| API contract | OpenAPI spec with Orval codegen for React Query hooks and Zod schemas |
| Tooling | pnpm workspaces, esbuild |
| Hosting | Vercel (frontend), Render (API) |

## How it works

```mermaid
flowchart LR
    B[Browser] --> V["Vercel<br/>React SPA"]
    V -- "/api/* rewrite" --> R["Render<br/>Express API"]
    R --> P[(PostgreSQL)]
    R -. "SyncWorker (optional)" .-> M[(MySQL mirror)]
    R -. "nightly cron" .-> S[Risk scoring]
```

The SPA calls `/api/*` on its own origin. Vercel rewrites those requests to the API on Render, so the auth cookies stay same-origin. The API checks the JWT, works out the user's tenant and role, and runs tenant-scoped Prisma queries against PostgreSQL. Two background jobs run inside the API process: a sync worker that copies patient data to a legacy MySQL database (if one is reachable) and the nightly risk-scoring scheduler.

## Getting started

### Prerequisites

- Node.js 20.19 or newer (required by Vite 7)
- pnpm (the root `preinstall` script rejects npm and yarn)
- A PostgreSQL database

### Install

```bash
pnpm install
```

### Configure

Create `artifacts/api-server/.env`. The API and the seed script read their environment from this file. `.env.example` at the repo root lists the variables.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (required) |
| `JWT_SECRET`, `JWT_REFRESH_SECRET` | Token signing secrets (required) |
| `PORT` | API port (required). Use `5000` locally, because the Vite dev proxy targets it. |
| `NODE_ENV`, `LOG_LEVEL`, `CORS_ORIGIN` | Runtime settings |
| `MYSQL_DATABASE_URL` | Optional legacy MySQL mirror |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER` | Optional SMS |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `APP_URL` | Optional email |

### Set up the database

```bash
cd artifacts/api-server
pnpm run prisma:push     # create tables from prisma/schema.prisma
pnpm run demo:seed       # load demo tenants, clinics, users and patients
```

To create a super admin account, set `SUPERADMIN_EMAIL` and `SUPERADMIN_PASSWORD` and run `pnpm exec tsx src/scripts/create-superadmin.ts`.

### Run

```bash
# terminal 1: API (generates the Prisma client, builds, starts on PORT)
cd artifacts/api-server && pnpm run dev

# terminal 2: web app on http://localhost:5173, proxying /api to localhost:5000
pnpm --filter @workspace/web run dev
```

`pnpm run typecheck` from the root type-checks every package.

For production deployment (Render and Vercel), see [DEPLOYMENT.md](DEPLOYMENT.md), [`render.yaml`](render.yaml) and [`artifacts/web/vercel.json`](artifacts/web/vercel.json).

## Project structure

```
artifacts/
  api-server/        Express API: routes/, middlewares/ (auth, tenant scope, RBAC, CSRF),
                     services/ (risk scoring, sync, email), prisma/ (schema, seed, demo data)
  web/               React SPA: pages/, components/, contexts/, hooks/
  mockup-sandbox/    Replit component-preview sandbox, not part of the app
lib/
  api-spec/          openapi.yaml and Orval config
  api-client-react/  generated React Query hooks
  api-zod/           generated Zod schemas
scripts/             one-off data import and seeding scripts
render.yaml          Render service definition for the API
```

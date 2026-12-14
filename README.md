# Monkey Clinic Management System

Monkey Clinic is a clinic management system with a public clinic landing page and a staff dashboard. Staff can manage patients, appointments, doctors, medical records, medication inventory, invoices, and clinic accounts.

**Live site:** [monkey-clinic-management.vercel.app](https://monkey-clinic-management.vercel.app)

## Features

- Public clinic page with services, doctor profiles, and contact information
- Role-based dashboard for administrators, receptionists, and doctors
- Patient profiles with allergy and medical history
- Appointment scheduling and status management
- Examination records and prescriptions
- Medication inventory and restocking
- Invoice creation and payment tracking
- Dashboard summary for administrators

## Tech stack

- **Frontend:** Next.js 16, React 19, TypeScript, Material UI, Zustand
- **Backend:** Go, Fiber, GORM, JWT
- **Database:** PostgreSQL
- **Deployment:** Vercel (web) and Render with Supabase PostgreSQL (API/database)
- **API integration tests:** Bruno

## Run locally

### Requirements

- Go 1.27.4 or later
- Node.js and npm
- Docker Compose

### 1. Configure the API and database

From the repository root, create a local environment file:

```sh
cp .env.example .env
```

The example file contains local PostgreSQL settings that match `compose.yml`. Set `JWT_SECRET` to a long random value before running the API.

Start PostgreSQL:

```sh
make db-up
```

### 2. Start the API

In a terminal from the repository root:

```sh
make api-run
```

The API starts at `http://localhost:8080`. In development mode it creates the database tables and seeds sample clinic data automatically. Check its health at [`http://localhost:8080/api/v1/health`](http://localhost:8080/api/v1/health).

### 3. Start the web app

In another terminal:

```sh
cp web/.env.example web/.env.local
cd web
npm ci
npm run dev
```

Open [`http://localhost:3000`](http://localhost:3000). The staff sign-in page is at [`http://localhost:3000/login`](http://localhost:3000/login).

For the local development seed, sign in with:

| Role | Email | Password |
| --- | --- | --- |
| Administrator | `admin@monkeyclinic.com` | `Password123!` |
| Receptionist | `reception@monkeyclinic.com` | `Password123!` |
| Doctor | `dr.somchai@monkeyclinic.com` | `Password123!` |

These credentials are for local development only. Do not use them for a production deployment.

## Environment variables

The root `.env.example` configures the local API and PostgreSQL connection. The frontend reads `NEXT_PUBLIC_API_URL` from `web/.env.local`; set it to the API base URL, including `/api/v1` (for local development, `http://localhost:8080/api/v1`).

For production, configure the API's `DATABASE_URL`, `JWT_SECRET`, and `ALLOWED_ORIGINS`, along with `INITIAL_ADMIN_EMAIL` and `INITIAL_ADMIN_PASSWORD` when bootstrapping the first administrator. Set the Vercel `NEXT_PUBLIC_API_URL` to the deployed API's `/api/v1` URL. Keep production secrets out of source control.

## Useful commands

Run the frontend checks and production build from `web/`:

```sh
npm run lint
npm run build
```

Run the API integration suite from the repository root (requires Docker and a running local PostgreSQL service):

```sh
make db-up
make bruno-setup
make bruno-test
```

See [`test/clinic-integration-test/README.md`](test/clinic-integration-test/README.md) for details about the Bruno collection and covered API routes.

## Project structure

```text
api/    Go API, database models, handlers, and seed data
web/    Next.js frontend and staff dashboard
test/   Bruno API integration tests
```

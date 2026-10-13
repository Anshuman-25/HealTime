# HealTime — Smart Healthcare Appointment & Queue Management

Book a doctor, see your **live position in the queue**, and get told **when to leave home** — so you spend less time sitting in a waiting room.

**Live demo:** https://healtime-one.vercel.app/doctors

> ⚠️ The demo runs on free tiers. The backend may take ~30–60 s to wake up on the first request.

---

## Table of contents
- [Features](#features)
- [Tech stack](#tech-stack)
- [How the live queue works](#how-the-live-queue-works)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API overview](#api-overview)
- [Testing & security](#testing--security)
- [Performance results](#performance-results)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Known limitations](#known-limitations)

---

## Features

### Patient
- Register, log in, search doctors by name/specialization, view doctor details and availability
- Book and cancel appointments (only inside the doctor's published schedule; double-booking is rejected)
- **Live queue position and estimated wait**, refreshed automatically
- Optional **location sharing** → "time to leave" alert (full-screen with sound)
- "It's your turn" alert wherever you are in the app
- Upload medical records; view prescriptions
- In-app notifications with unread count

### Doctor
- Manage profile and weekly availability
- View all appointments; **Start / Complete / No-show / Cancel** from any row
- Live queue for the day
- Issue prescriptions; view a patient's records

### Admin
- Dashboard statistics
- Verify doctors, list patients/doctors, disable users

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.3.4, Spring Security, Spring Data JPA / Hibernate, Bean Validation |
| Auth | JWT (jjwt), BCrypt password hashing, role-based access control (`@PreAuthorize`) |
| Database | PostgreSQL 15+, Flyway migrations |
| API docs | springdoc-openapi (Swagger UI at `/swagger`) |
| Frontend | React 18, Vite, Tailwind CSS, React Router, Axios, Zustand, Framer Motion |
| Hosting | Render (API, Docker) · Vercel (frontend) · Neon (Postgres) |

---

## How the live queue works

- **Per-doctor, per-day recalculation.** Every time an appointment is booked, completed, cancelled or marked no-show, `recalcQueueForDay()` recomputes the position and estimated wait of every remaining patient for that doctor and day. It is the single source of truth for queue state.
- **Realistic wait estimates.** Wait time is based on the doctor's own recent average consultation length (actual start → completion). Outliers are capped at 120 minutes, and a default 15-minute slot is used when there isn't enough history.
- **Time-to-leave alerts.** If a patient opts in to share location, a scheduled job (every 2 minutes) estimates travel time to the clinic using Haversine distance and an assumed average speed, and notifies the patient when travel time approaches the remaining wait.
- **Timezone handling.** Days and working hours are evaluated in a single application zone (`Asia/Kolkata`); timestamps are stored in UTC.
- **Updates reach the UI via polling** (15 s on patient pages), not WebSockets.

---

## Getting started

### Prerequisites
- JDK 21
- Node.js 18+
- PostgreSQL 15+

### 1. Database
```bash
createdb healtime
```
Flyway creates the schema and seed data automatically when the backend starts (`backend/src/main/resources/db/migration/`). You do **not** need to run any SQL by hand.

### 2. Backend
```bash
cd backend
cp .env.example .env     # edit DB credentials and JWT_SECRET
./mvnw spring-boot:run
# API:     http://localhost:8080
# Swagger: http://localhost:8080/swagger
```

### 3. Frontend
```bash
cd frontend
cp .env.example .env     # VITE_API_URL=http://localhost:8080   (no /api suffix)
npm install
npm run dev
# UI: http://localhost:5173
```

### Seed accounts (local development only)

| Role | Email | Password |
|---|---|---|
| Admin | admin@healtime.io | Admin@123 |
| Doctor | doctor@healtime.io | Doctor@123 |
| Patient | patient@healtime.io | Patient@123 |

> Disable or change these before exposing any deployment publicly.

---

## Configuration

Backend environment variables (see `backend/.env.example`):

| Variable | Description | Example |
|---|---|---|
| `DB_URL` | JDBC URL | `jdbc:postgresql://localhost:5432/healtime` |
| `DB_USER` / `DB_PASSWORD` | Database credentials | |
| `JWT_SECRET` | **Required.** Long random secret (≥ 256 bits) | generate with `openssl rand -base64 48` |
| `JWT_EXPIRATION_MS` | Token lifetime | `86400000` (24 h) |
| `CORS_ORIGINS` | Allowed frontend origin(s) | `http://localhost:5173` |
| `MAIL_HOST` / `MAIL_PORT` / `MAIL_USER` / `MAIL_PASSWORD` | SMTP settings | |
| `PORT` | Server port | `8080` |

Frontend: `VITE_API_URL` — base URL of the backend, **without** `/api`.

---

## API overview

Full interactive docs: `/swagger`. Summary of the main routes:

| Area | Method & path | Role |
|---|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login` | Public |
| Me | `GET /api/me` | Any |
| Doctors | `GET /api/doctors/search`, `GET /api/doctors/{id}`, `GET /api/doctors/{id}/availability` | Public |
| Doctors | `PUT /api/doctors/me`, `PUT /api/doctors/me/availability` | Doctor |
| Specializations | `GET /api/specializations` | Public |
| Appointments | `POST/GET /api/patient/appointments`, `DELETE /api/patient/appointments/{id}` | Patient |
| Queue | `GET /api/patient/appointments/{id}/queue`, `PATCH /api/patient/appointments/{id}/location` | Patient |
| Doctor view | `GET /api/doctor/appointments`, `GET /api/doctor/queue`, `PATCH /api/doctor/appointments/{id}/status` | Doctor (status: Doctor/Admin) |
| Records | `GET/POST /api/patient/records` (multipart), `GET /api/doctor/patients/{patientId}/records`, `GET /api/records/{id}/file` | Role- and ownership-checked |
| Prescriptions | `POST /api/doctor/prescriptions`, `GET /api/patient/prescriptions`, `GET /api/appointments/{id}/prescriptions` | Doctor / Patient |
| Notifications | `GET /api/notifications`, `GET /api/notifications/unread-count`, `POST /api/notifications/{id}/read` | Any |
| Admin | `GET /api/admin/stats`, `/patients`, `/doctors`, `POST /api/admin/doctors/{id}/verify`, `POST /api/admin/users/{id}/disable` | Admin |

---

## Testing & security

HealTime went through manual functional testing, grey-box testing (browser DevTools, direct DB inspection) and white-box debugging (server logs, source review). Security testing targeted the OWASP API Security Top 10 (BOLA/IDOR, broken authentication, function-level authorization).

**Results**
- **19 defects found**, **18 fixed and verified**, 1 root-caused with a fix specified (frontend error-masking on doctor search)
- **11 / 11 Postman security test cases passing** after remediation

**Notable findings that were fixed**

| Issue | Severity | Fix |
|---|---|---|
| Any patient could read another patient's live-queue data by changing the appointment ID (IDOR) | Critical | Ownership check → `403` |
| Admin patient list returned each patient's bcrypt hash | Critical | Returns a `PatientView` DTO; hash is never serialized |
| Doctor sign-up never created a doctor profile | Critical | Sign-up collects specialization/license and creates the `Doctor` entity |
| Two patients could book the same slot | High | Slot-conflict check → `409` |
| Bookings accepted outside the doctor's working hours | High | `validateWithinAvailability()` |
| Valid role, wrong endpoint returned `401` instead of `403` | High | Custom `RestAccessDeniedHandler` |
| Timezone mismatch (IST vs UTC) rejected valid bookings | High | Single `APP_ZONE` used everywhere |
| Client errors (bad UUID, malformed JSON) returned `500` with internal messages | Medium | Specific handlers return `400`; generic errors are sanitized |

| Test | Scenario | Expected | Result |
|---|---|---|---|
| RBAC-01…05 | Role vs. endpoint matrix (patient / doctor / admin) | `200` / `403` | Pass |
| SEC-01 | No `Authorization` header | `401` | Pass |
| SEC-02 | Tampered JWT | `401` | Pass |
| SEC-03 | Invalid appointment payload | `400` | Pass |
| SEC-04 | Patient A reads Patient B's appointment | `403` | Pass (after fix) |
| SEC-05 | Invalid UUID in path | `400` | Pass (after fix) |
| SEC-06 | SQL-injection-style input | `400` | Pass |

> Automated unit/integration test coverage is currently minimal (one context-load smoke test). Expanding it is the top item under [Known limitations](#known-limitations).

---

## Performance results

Load-tested with **Locust**, constant ramp-up of **10 users/second**, same workload at each level (login, doctor search, specializations, patient/doctor appointment listings, doctor queue).

| Users | Requests | Failures | Median (ms) | P95 (ms) | P99 (ms) | Avg (ms) | Max (ms) | RPS |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 100 | 2,747 | 0 | 11 | 340 | 1,500 | 69.94 | 1,803 | 44.3 |
| 500 | 8,377 | 0 | 9 | 1,600 | 2,200 | 282.41 | 2,604 | 207.1 |
| 1,000 | 24,828 | 0 | 160 | 1,300 | 1,600 | 385.87 | 1,942 | 337.8 |
| 2,500 | 110,368 | 0 | 510 | 2,600 | 3,600 | 864.07 | 9,808 | 1,061.9 |
| 5,000 | _pending_ | _pending_ | _pending_ | _pending_ | _pending_ | _pending_ | _pending_ | _pending_ |

**Observations**
- No failed requests were recorded at any completed load level (up to 2,500 users).
- Throughput rose from 44.3 to 1,061.9 RPS, while latency rose too: average 69.94 → 864.07 ms, P95 340 → 2,600 ms.
- At 2,500 users the median is ~0.5 s, but the tail is several seconds (P99 3.6 s).
- `POST /api/auth/login` is the slowest endpoint under load (2,500 users: median 1,300 ms, P95 4,100 ms, P99 8,000 ms, max 9,808 ms). This is consistent with BCrypt being CPU-intensive, but the cause has **not** been confirmed by profiling.

**Caveats**
- These results describe behaviour in one specific test environment and workload. They are **not** a production capacity claim.
- The 5,000-user result is not yet available and is intentionally left blank.
- Next steps: profile login (CPU, connection pool, BCrypt cost), add DB indexes/caching where profiling points, then re-run.

---

## Project structure

```
healtime/
├── backend/                      Spring Boot application (Maven, Dockerfile)
│   └── src/main/java/io/healtime/
│       ├── config/               CORS, JPA, OpenAPI
│       ├── controller/           9 REST controllers
│       ├── dto/                  Request/response DTOs
│       ├── entity/               JPA entities
│       ├── exception/            Global exception handling
│       ├── repository/           Spring Data repositories
│       ├── security/             JWT filter/service, security config, 401/403 handlers
│       └── service/              Business logic (queue, booking, notifications)
│   └── src/main/resources/db/migration/   Flyway migrations (V1–V5)
├── frontend/                     React + Vite SPA
│   └── src/{pages,components,layouts,api,store}
├── docs/                         API.md, ERD.md, architecture.md
├── DEPLOY.md                     Render + Vercel + Neon deployment guide
└── README.md
```

See also: [`docs/API.md`](docs/API.md) · [`docs/ERD.md`](docs/ERD.md) · [`docs/architecture.md`](docs/architecture.md)

---

## Deployment

Free-tier setup: **Neon** (Postgres) → **Render** (Spring Boot via Docker) → **Vercel** (React).
Step-by-step instructions are in [`DEPLOY.md`](DEPLOY.md). Remember to set `JWT_SECRET`, `CORS_ORIGINS` and the database variables on Render, and `VITE_API_URL` on Vercel.

---

## Known limitations

- **Tests:** automated test coverage is minimal; service-layer and controller tests are the next priority.
- **Doctor verification** is currently a UI badge only; it is not enforced at the API level, so unverified doctors can still appear in search and accept bookings.
- **Travel-time estimate** uses straight-line (Haversine) distance and an assumed speed, not a routing/traffic API.
- **Frontend error handling:** search errors on the doctor-search page are still shown as "No doctors found" (root cause identified, fix not yet implemented).
- **Real-time updates** use polling, not WebSockets.
- **Performance:** login latency under high concurrency needs profiling; 5,000-user test pending.
- **Not for real patient data.** This is a student project and has not had a formal security audit or compliance review (e.g. HIPAA / DPDP).

---

## Author

**Anuj Singh** — B.Tech CSE, KIET Group of Institutions
[LinkedIn](https://www.linkedin.com/in/anuj-singh-947818288) · [GitHub](https://github.com/anujsingh36)

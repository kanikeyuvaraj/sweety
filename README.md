# Sweety

Sweety is a private blood glucose tracker with a React interface, an Express API, and PostgreSQL storage. Each account can manage up to four readings per day, one for each meal-related slot, and review daily, month-to-date, and previous-month summaries.

## Run with Docker

1. Copy `.env.example` to `.env` and set a unique `POSTGRES_PASSWORD` and a long random `JWT_SECRET`.
2. From this folder, run `docker compose up --build`.
3. Open [http://localhost:8080](http://localhost:8080), create an account, and add readings.

The database schema is applied automatically at API startup. PostgreSQL data is kept in the `postgres_data` volume. To stop the app, press Ctrl+C or run `docker compose down`. To also erase all stored data, run `docker compose down -v`.

If port 8080 is already in use, add `WEB_PORT=8081` to `.env` and open `http://localhost:8081` instead.

## Run locally

Requirements: Node.js 20+, npm, and PostgreSQL 16+.

1. Create a PostgreSQL database and user.
2. In `backend`, copy `.env.example` to `.env`, set `DATABASE_URL` and `JWT_SECRET`, then run `npm install` and `npm run dev`.
3. In `frontend`, run `npm install` and `npm run dev`.
4. Open the Vite URL printed in the frontend terminal (normally [http://localhost:5173](http://localhost:5173)).

For local development, the Vite server proxies `/api` requests to `http://localhost:4000`. The API creates its tables on startup.

## Features

- Signup and login with bcrypt-hashed passwords and an HTTP-only signed session cookie.
- User-scoped create, list, update, and delete operations for readings.
- Patient and doctor account types. Patients explicitly connect and can revoke registered doctors; doctors can view reports and daily readings only for patients who connected them.
- Validation for missing values, whole numbers from 40 to 600 mg/dl, date format, future dates, valid slots, unique daily slots, and the four-reading daily limit.
- Daily, month-to-date, and previous-calendar-month report summaries. Daily reports include individual readings and slots; empty periods show a friendly message.
- PostgreSQL constraints enforce unique slots and valid reading values in addition to API validation.

## API

All endpoints are prefixed with `/api`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Health check |
| POST | `/auth/register` | Register `{ name, email, password }` |
| POST | `/auth/login` | Login `{ email, password }` |
| POST | `/auth/logout` | Clear the session cookie |
| GET | `/auth/me` | Current signed-in user |
| GET | `/doctor-assignments` | List doctors connected to the signed-in patient |
| POST | `/doctor-assignments` | Patient connects a doctor using `{ doctorEmail }` |
| DELETE | `/doctor-assignments/:doctorId` | Patient revokes a doctor's access |
| GET | `/doctor/patients` | List patients assigned to the signed-in doctor |
| GET | `/readings?date=YYYY-MM-DD` | List the signed-in user's readings |
| POST | `/readings` | Create `{ date, slot, value }` |
| PUT | `/readings/:id` | Update `{ date, slot, value }` |
| DELETE | `/readings/:id` | Delete a reading |
| GET | `/reports?date=YYYY-MM-DD` | Get the signed-in patient's daily, month-to-date, and previous-month reports |
| GET | `/reports?date=YYYY-MM-DD&patientId=:id` | Doctor reads reports for an assigned patient |

The valid slot identifiers are `morning`, `after_breakfast`, `after_lunch`, and `after_dinner`. Dates use ISO `YYYY-MM-DD`; values are mg/dl. Protected endpoints require the session cookie. Validation failures return a JSON `message` suitable for display in the UI.

## Security notes

Doctor accounts are self-selected at signup and are not credential-verified. Patients grant access by entering a doctor's registered email and can revoke it at any time. This role workflow is intended for a local demonstration, not for storing real medical records or production clinical use.

Set a unique, high-entropy `JWT_SECRET` and database password before exposing this app. Set `COOKIE_SECURE=true` when serving over HTTPS. The default local Docker Compose setup uses HTTP and therefore leaves `COOKIE_SECURE=false`. The API sets security headers, limits authentication attempts, validates inputs, and never returns password hashes.

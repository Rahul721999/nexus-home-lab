# Postgres bootstrap (not app schema)

| Step | What | Where |
|------|------|--------|
| **Bootstrap** | `CREATE ROLE` / `CREATE DATABASE` for each app | Once, via `psql` (commands in `../README.md`) |
| **App schema** | sqlx files in CareerIntel `backend/migrations/` | Job `careerintel-migrate` in namespace `apps` |

Files here (e.g. `001-career-intel.sql.example`) are **templates only**—copy the idea, run real SQL with a generated password, never commit secrets.

For a second app later, add another example such as `002-other-app.sql.example` with its own role and database name.
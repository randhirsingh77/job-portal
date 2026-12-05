# Server

This is the API side of the portal: an Express + PostgreSQL server in
TypeScript. It serves the client, runs the collectors that keep jobs fresh,
and owns everything the trust badge depends on.

## What it does

- **Public API** — `GET /health` (returns 503 when the database is down),
  `GET /sitemap.xml` (live jobs only, up to 5000) and `GET /robots.txt`.
- **App API** — mounted under `/api`: `auth`, `users`, `jobs`, `companies`,
  `saved`, `alerts`, `tracker`, `reports`, `recruiter`, `admin`. Auth is
  JWT (15-minute access token, refresh token in a cookie); the admin account
  is created by `seed:admin` and never self-registers.
- **Collectors** — adapters for Greenhouse, Lever, Ashby and Workable poll
  each source on its own schedule. Raw postings are stored untouched, then
  run through the pipeline: normalise → strip recruiter PII → extract
  skills, salary, deadline and experience with rules → dedupe → freshness
  stamps → trust scoring → publish. A job missing from its feed in two
  consecutive polls, or past its deadline, is expired.
- **Alerts** — email (SMTP) and WhatsApp webhook delivery for saved-search
  alerts. When no mail settings are present, alerts are queued and logged,
  never marked as sent.

## Run it

```bash
npm install
cp .env.example .env   # from the repo root, or server/.env.example here
npm run dev            # tsx watch, on PORT 4000 by default
```

The server listens on `PORT` (default 4000) and starts the collector
scheduler on boot, unless `DISABLE_SCHEDULER=true` is set — useful for
local development and one-off runs.

## Configuration

All variables are documented in `server/.env.example` here and in the
root `.env.example`; the root README has the same list with what each one
does. The only required ones are `DATABASE_URL` and `JWT_SECRET` (the
server falls back to a local Postgres URL for development).

## Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Start with `tsx watch src/index.ts` |
| `npm start` | Start without watching |
| `npm run migrate` | Apply `src/db/schema.sql` |
| `npm run seed` | Seed demo data |
| `npm run seed:admin` | Create the bootstrap admin account |
| `npm run collect` | Run the collectors once, without the scheduler |
| `npm test` | Run the vitest suite (`tests/`) |
| `npm run typecheck` | `tsc --noEmit` |

## Structure

- `src/app.ts` — the Express app: middleware (helmet, CORS, JSON, cookies),
  public routes, the `/api` mounts, and the error handler.
- `src/index.ts` — starts the server and the collector scheduler.
- `src/config/env.ts` — reads and validates environment variables.
- `src/db/` — the Postgres pool and `schema.sql`.
- `src/jobs/` — the collector scheduler and the queue abstraction.
- `src/modules/` — one folder per area: `auth`, `users`, `jobs`,
  `companies`, `saved`, `alerts`, `tracker`, `reports`, `recruiter`,
  `admin`, plus `ingestion` (adapters + ingest), `pipeline` (normalise,
  extract, dedupe, freshness) and `trust` (hard blocks and risk rules).
- `src/middleware/` — auth and request validation.
- `scripts/` — `migrate`, `seed`, `seed:admin`, `collect`, `pg-boot`.
- `tests/` — smoke and unit tests (vitest).

The client calls this API directly at `VITE_API_BASE` — there is no dev
proxy. See `client/README.md` for the client side.

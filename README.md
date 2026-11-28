# Job Portal — Verified, Always-Fresh Jobs

I built this portal for Indian freshers and tech job-seekers around two promises
that the big portals do not make:

1. **Every job is checked genuine.** A listing is only "verified" when it was
   fetched from the company's own careers page or its official ATS board *and*
   its apply link resolves to the company domain or a known ATS domain. The
   badge on every job states the check that was performed — never a bare
   "100% genuine".
2. **Every job is checked alive.** Listings are re-polled from the source feed.
   A job missing from the feed in two consecutive polls, or past its deadline,
   is expired here too. There is no blanket 30-day delete: most postings are
   still live at day 27, so age alone never kills a job.

Jobs are **not** scraped from Naukri, Indeed or LinkedIn — none of them offers a
legal aggregator feed. The same openings are collected upstream, from the ATS
(Greenhouse, Lever, Ashby, Workable) the recruiter actually posted them in,
plus legal aggregator APIs and JobPosting structured data. I show a snippet and
my own extracted facts, and **Apply always links out to the source**. Recruiter
names, emails and phone numbers are stripped at ingestion.

## What is in here

- **Ingestion** — per-ATS adapters, an immutable raw-posting store, and a
  collector runner that polls each source on its own schedule.
- **Pipeline** — normalise → strip recruiter PII → extract skills / salary /
  deadline / experience / batch years with rules → dedupe (URL canonicalisation
  + normalised fingerprint) → freshness stamps → trust scoring (hard blocks for
  fee/task scams, provenance and risk rules) → publish.
- **Three roles** — job seeker (profile-as-resume, saved jobs, alerts,
  application tracker, report a job), recruiter (one verified company, claim
  flow, post/edit/close my own jobs), admin (source registry, collector
  health, trust and report review queues). See `docs/auth-and-roles.md`.
- **Public site** — faceted search, job pages with a "checked today" proof box,
  company pages, collections, my own JobPosting JSON-LD and a sitemap of live
  jobs only, so expired pages return 410.

## Stack

TypeScript everywhere. Server: Express + PostgreSQL. Client: React + Vite.
Collectors run as in-process scheduled jobs behind a queue abstraction, so the
whole system runs on free tiers (Neon Postgres, Render, Vercel) with no paid
service required. Extraction is rules-based; no model key is needed for v1.

## Run it locally

```bash
cp .env.example .env            # fill in DATABASE_URL and JWT_SECRET
npm install
npm run migrate --workspace=server   # creates the schema
npm run seed --workspace=server      # company registry seed
npm run dev --workspace=server       # API on :4000
npm run dev --workspace=client       # web app on :5173
```

To pull real postings once the schema and seed are in:

```bash
npm run collect --workspace=server            # all active sources
npm run collect --workspace=server -- --source greenhouse:razorpay
```

## Configuration

I keep every setting in `.env.example` at the repo root (and the same server
list in `server/.env.example`, for running the API from `server/`). Copy one
to `.env` and fill in the secrets — placeholder values only here, never a
real key.

| Variable | Default | What it does |
|---|---|---|
| `PORT` | `4000` | Port the API listens on |
| `NODE_ENV` | `development` | `development`, `test` or `production` |
| `DATABASE_URL` | required | Postgres connection string |
| `JWT_SECRET` | required | Signs the login tokens — keep it secret |
| `JWT_ACCESS_TTL_MIN` | `15` | Access-token lifetime, in minutes |
| `CORS_ORIGINS` | `http://localhost:5173` | Comma-separated origins allowed to call the API |
| `COOKIE_SECURE` | `false` | Set `true` in production so auth cookies go over HTTPS only |
| `AUTH_RATE_MAX` | `50` | Rate limit for auth endpoints |
| `PUBLIC_BASE_URL` | `http://localhost:4000` | Public base URL of this API, used in `sitemap.xml` |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | required | Bootstrap admin, created by `npm run seed:admin` in `server/` — never self-registered; the password must be at least 10 characters |
| `ADMIN_NAME` | `Admin` | Display name for the bootstrap admin |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | port `587` | Free SMTP for email alerts; unset means alerts are queued and logged, never marked sent |
| `SMTP_SECURE` | `false` | Set `true` only for implicit-TLS port 465; plain SMTP on 587 by default |
| `WHATSAPP_WEBHOOK_URL` | — | Webhook that delivers WhatsApp alerts; unset means queued and logged, never marked sent |
| `DISABLE_SCHEDULER` | — | Set `true` to skip the collector scheduler, for local dev or one-off runs |
| `VITE_API_BASE` | `http://localhost:4000` | (client) API base URL the web app talks to |
| `VITE_APP_NAME` | `Verified Jobs` | (client) Brand label shown in the UI — a working title until I pick a product name |


## Tests

```bash
npm test            # server unit tests + full API smoke on embedded Postgres
npm run typecheck   # server and client
npm run build       # client production build
```

## Features (all working, no stubs)

Faceted search with batch-year gating · verified badge that states the check
performed · auto-expire from the source feed · match score **with reasons and
gaps** · resume-vs-job missing-keyword check · free cross-source application
tracker with follow-up dates · alerts over email / push / WhatsApp (queued
honestly when no provider is configured) · drive/government lifecycle cards ·
college-alumni referral finder (opted-in, self-declared profiles only) ·
rule-based interview-prep checklists · Apply Assist copy-ready answers ·
Hinglish job summaries · recruiter claim + post-a-job + employer dashboard ·
admin source registry, collector health and review queues.
The full built-vs-roadmap list is in `docs/features.md`.

## Cost: ₹0

| Need | Pick | Tier |
|---|---|---|
| Database | Neon PostgreSQL (local/embedded for dev and tests) | Free |
| Queue | In-process scheduler behind a queue abstraction (Upstash free Redis optional) | Free |
| API / Web hosting | Render / Vercel | Free |
| Nightly jobs | GitHub Actions | Free |
| Job data | Public ATS feeds — free; Adzuna and Careerjet are evaluation-only, not part of the required path (Adzuna's free key is a 14-day trial; Careerjet's API is built for live search shown to a visitor, not collection) | Free |
| Email alerts | Plain SMTP env (e.g. a free Gmail app password); unset = queued/logged | Free |
| WhatsApp alerts | Env-provided webhook only; unset = queued/logged, never marked sent | Free |

Free tiers limit rate and scale, not quality. Optional extras (JSearch,
Jooble, Firecrawl, Gemini) are env-gated only — the system runs fully with
no key at all, and nothing in the required path needs a paid plan or a card.

## Docs

- `docs/architecture.md` — system design, pipeline, freshness and dedupe
- `docs/auth-and-roles.md` — roles, permissions, claim and posting rules
- `docs/security.md` — auth flow, token rotation, hardening checklist
- `docs/api.md` — every endpoint
- `docs/screens.md` — every screen and what it does
- `docs/features.md` — every researched feature, marked built or roadmap
- `docs/recruiter-flow.md` — the Stage 2-3 recruiter layer (claim, post, review)

## Rules I hold this project to

- No scraping of Naukri / Indeed / LinkedIn. Partnership or nothing.
- Snippet + link-out only; never republish a full third-party job description.
- No invented badges: no "urgently hiring", applicant counts or response-time
  claims unless the data behind them is mine and checkable.
- Takedown within 24 hours of an employer's request; every badge and block is
  backed by an audit row in `trust_events`.

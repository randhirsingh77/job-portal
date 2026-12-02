# Client

I built the frontend for the job portal with React 18, React Router and Vite. It is the only part of the repo a job-seeker or recruiter ever sees: search, job detail, company pages, saved jobs, alerts, application tracking, and the recruiter and admin views.

## Run it

```bash
cd client
npm install
npm run dev
```

The dev server starts on Vite's default port. The server needs to be running too — the client calls its API base directly, there is no dev proxy.

## Routes

| Route | Page | What it is for |
| --- | --- | --- |
| `/` | Home | Landing page |
| `/search` | Search | Search jobs |
| `/jobs/:id` | Job detail | One job, with its verification and freshness status |
| `/companies` | Companies | Company list |
| `/companies/:id` | Company | One company and its open jobs |
| `/collections` | Collections | Curated job collections |
| `/login`, `/signup` | Auth | Sign in / create an account |
| `/profile` | Profile | Your profile |
| `/saved` | Saved | Jobs you saved |
| `/alerts` | Alerts | Your job alerts |
| `/tracker` | Tracker | Applications you are tracking |
| `/matches` | Matches | Jobs matched to you |
| `/recruiter` | Recruiter dashboard | Recruiter view |
| `/recruiter/claim` | Claim | Claim a company page |
| `/admin` | Admin | Admin view |

All routes live in `src/main.tsx`.

## How it talks to the server

Every request goes through one helper, `src/lib/api.ts`. It sends cookies with each request, adds a Bearer access token when you are signed in, and on a `401` it tries to refresh the session (`POST /api/auth/refresh`) and retries the request once.

Configuration is two variables, both documented in `client/.env.example`:

- `VITE_API_BASE` — where the API lives (defaults to `http://localhost:4000`).
- `VITE_APP_NAME` — the name shown in the UI (defaults to `Verified Jobs`).

Note that `vite.config.ts` sets no dev proxy — the client calls the API base directly, so point `VITE_API_BASE` at wherever the server is actually running.

## Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Typecheck, then build for production |
| `npm run typecheck` | Typecheck only |
| `npm run preview` | Serve the production build locally |

## Structure

- `src/main.tsx` — routes and app shell
- `src/pages/` — one file per view (`Home`, `Search`, `JobDetail`, `Company`, `Collections`, `Auth`, `Seeker`, `Recruiter`, `Admin`)
- `src/components/` — shared pieces (`JobCard`, `LifecycleCard`, `Nav`, `ReportModal`)
- `src/lib/api.ts` — the one API helper every page uses
- `src/store/AuthContext.tsx` — signed-in user state

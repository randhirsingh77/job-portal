# Seed companies

I keep the starting company registry in `companies.json` in this folder.
It is the list I seed a fresh database with, so the portal knows which
companies to track before any collector runs.

The file currently lists 30 companies. Of those, 10 have a known ATS feed
— 6 on Greenhouse, 3 on Ashby and 1 on Lever — and the other 20 do not
have an ATS or slug recorded yet.

## What each entry holds

| Field | What it is |
|---|---|
| `name` | Company name as I show it |
| `domain` | The company's own website domain |
| `careersUrl` | The company's careers page |
| `industry` | Industry label, for example `fintech` |
| `city` | Headquarters city, or `Remote` |
| `detection` | How sure I am about the feed — see below |
| `ats` | Which ATS hosts the board (`greenhouse`, `ashby` or `lever`), when I know it |
| `slug` | The company's board slug on that ATS, when I know it |

`ats` and `slug` are optional. An entry without them still seeds the
company; it just does not create a feed source yet.

## What `detection` means

I use this field to be honest about how each feed was checked:

- `verified_live_2026-10-29` (6 companies) — I checked the feed live on
  that date and it returned real postings.
- `seed_feed_plausible_unverified` (4 companies) — the ATS and slug look
  right, but I have not verified the feed live yet.
- `seed_pending_discovery` (20 companies) — I have the company and its
  careers page, but I have not found its ATS feed yet, so there is no
  `ats` or `slug` on the entry.

Only the first group should be treated as confirmed. The other two are
work still to check, not feeds I am claiming are live.

## How seeding works

From the repo root, after migrating:

```bash
npm run seed --workspace=server
```

That runs `server/scripts/seed.ts`, which reads `seed/companies.json`
and inserts each company, updating the website domain if the company is
already there. When an entry has both `ats` and `slug`, it also creates
or updates the matching feed source and stores the `detection` value as
its detection status. Running it again is safe — it upserts rather than
duplicating.

## Adding a company

1. Find the company's live careers page first and record the real
   `domain` and `careersUrl` from it.
2. Work out which ATS the careers page actually links to, and read the
   board slug from that link. I never guess a slug from the company
   name — slugs are often not the obvious word. Razorpay, for example,
   is `razorpaysoftwareprivatelimited` on Greenhouse, not `razorpay`.
3. Check the feed itself returns real postings before marking it
   verified. If the slug only looks plausible, I use
   `seed_feed_plausible_unverified`; if I cannot find a feed yet, I
   leave `ats` and `slug` off and use `seed_pending_discovery`.
4. Add the entry to `companies.json` and re-run the seed.

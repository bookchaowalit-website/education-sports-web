# Book Training (sports training board) — Product truth

> Inferred from the code and copy (no user interview). Checked against the portfolio card claims review
> (`portfolio-site-web/docs/audits/CARD-CLAIMS-REVIEW-2026-10.md`, row `sports-training`) on 2026-10-23.

## What it is

A client-only training board over four self-authored sample sessions (endurance, speed, strength, mobility), each split into timed blocks.

## Who it is for

A visitor who wants to browse a few session shapes and pick one for the week.

## What works today

1. Filter by focus; the library lists the matching plans. If a filter hides the open session, the first visible one opens.
2. Open a session to see its blocks, each with minutes and a bar showing its share of the session (the blocks add up to the stated total, checked by tests).
3. Queue or unqueue sessions; the counter shows how many are queued. The queue lasts for the visit only.
4. Front-end and server errors go to Sentry (errors only, personal data stripped) when `NEXT_PUBLIC_SENTRY_DSN` is set.

## What does not work (and must not be claimed)

- No workout logging, performance analytics, periodization or Strava sync (removed from the portfolio card in the 2026-10 review).
- "WEEK 34 / MONDAY" is fixed header copy, not today's date. Nothing is saved.
- Not medical or coaching advice (stated on the page).

## Live URL and deploy state

- Live: https://sports.bookchaowalit.com (HTTP 200 on 2026-10-23).
- The Vercel project `bookchaowalit-sports-frontend` is Git-linked to this repository (production branch `main`), so a push to `main` starts a production deploy (production updates once the build succeeds) (verified 2026-11-28 via the Vercel API). Production was at commit ff8e2e3 (deployed via Vercel Git; main HEAD bc61860 was ahead only by `docs/` commits) on that date.
  `NEXT_PUBLIC_SENTRY_DSN` is already set on the Vercel project (Sentry project `education-sports-web`, org `personal-yu0`).

## Boundaries

- Browser-only static page; no API routes, storage or network calls of its own.

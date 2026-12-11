# PREIshare Investor Dashboard

> **Note (2026-11-29):** the full Sprint 3 shell, with the Portfolio, Deals and Profile pages and mock data throughout, is preserved at git tag `sprint3-shell` (bb43cdb). Check it out with `git checkout sprint3-shell`. `main` has moved on since then and is described below.

The PREIshare investor dashboard. Built with TanStack Start (a full-stack React framework with file-based routing), TypeScript and Supabase.

What works on `main` today:

- Sponsors can sign up and sign in (Supabase Auth). `/dashboard` and `/saved` require a session.
- Signed-in sponsors can add and view their own property listings, stored in Postgres.
- Semantic search over your own listings (`/search`).
- Saved Properties: a private shortlist for each signed-in investor, with a Save and Remove button, a `/saved` page, and a "More like this" list under each saved property.
- A pull-request check (`PR CI`, job `quality`) that runs install, lint, typecheck, test and build.

The dashboard home numbers (stat cards, portfolio summary, recent activity) are still labeled mock data.

- Live site (Vercel Hobby, Production): https://prei-share-org-repo-self.vercel.app/ (see [docs/vercel-hobby-setup.md](docs/vercel-hobby-setup.md))
- Sprint handoff (what shipped, demo script, limits): [docs/sprint3-handoff.md](docs/sprint3-handoff.md)
- Why it is built this way: [docs/architecture-decisions.md](docs/architecture-decisions.md)

## Prerequisites

- [Node.js](https://nodejs.org/) version **20.19 or newer, or 22.12 or newer** (Vite 8
  requires this). `npm` comes with Node. The last cold start was checked with Node 24.14.1
  and npm 11.12.1.
- Git, to clone the repository.
- A Supabase project, for sign-in, listings, search and Saved Properties. Without the environment variables below the app will not sign anyone in.

## Environment variables

Copy `.env.example` to `.env` and fill in the values. `.env` is gitignored: never commit it, and never paste values into docs, issues or chat. These are the names (see [docs/setup/supabase-env-checklist.md](docs/setup/supabase-env-checklist.md) and [docs/env-var-checklist.md](docs/env-var-checklist.md)):

| Name | Used for |
| --- | --- |
| `VITE_SUPABASE_URL` | The Supabase project address, read in the browser |
| `VITE_SUPABASE_ANON_KEY` | The public (anon) key, read in the browser. Row Level Security limits what it can read |
| `SUPABASE_URL` | The project address, read by server code (falls back to `VITE_SUPABASE_URL`) |
| `EMBEDDING_API_KEY` | The embedding provider key, read by the server for search and More like this |
| `SUPABASE_SERVICE_ROLE_KEY` | Bypasses Row Level Security. Not used by Saved Properties. Never give it a `VITE_` prefix, because that would send it to the browser |

On Vercel these live in the project's Environment Variables, not in git. A `VITE_` value is baked in at build time, so a change needs a redeploy.

## Install and run

From the project root (the folder containing this README):

```bash
npm install      # install dependencies (first time, or after pulling changes)
npm run dev      # start the development server
```

Then open **http://localhost:3000/login** and sign in, or **http://localhost:3000/dashboard** if you already have a session. Stop the server with `Ctrl+C`. If port 3000 is already in use, Vite prints a different URL; use that one.

The repository uses npm (`package-lock.json` is committed). Do not mix in pnpm or yarn.

## Pages

| URL | What it is |
| --- | --- |
| `/` and `/about` | The original starter pages, with the starter header and footer |
| `/login` | Sign in (headed "Sponsor sign in") |
| `/auth/signup` | Create an account |
| `/dashboard` | Dashboard home: stat cards, portfolio summary, recent activity (mock data) |
| `/dashboard/listings` | The signed-in sponsor's own property listings (real data from Postgres), with an empty state and a Save button on each card |
| `/dashboard/listings/new` | Form to add a listing |
| `/dashboard/properties` | Compact list of the same sponsor-owned listings (title, address, type, price, status, date). Not in the sidebar; open it by URL |
| `/dashboard/properties/new` | Form to add a property (an "Add property" button on the list opens it). The owner is set from the session on the server; the form has no owner field |
| `/search` | Semantic search over your own listings, with a Save button on each result |
| `/saved` | Your private shortlist. Signed-out visitors are sent to `/login`. Each saved property shows a "More like this" list |
| `POST /api/properties/search` | The search endpoint. It needs a signed-in user and runs with that user's access, not the service role |

The sidebar shows Home, Listings and Saved. Every number on the dashboard home page is **mock data** and is labeled "Mock data" on screen.

## Commands

These are the scripts in `package.json`.

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server on port 3000. |
| `npm run build` | Builds the app for production. This is what the Vercel deploy runs. |
| `npm run preview` | Serves the production build locally (run `npm run build` first). |
| `npm run typecheck` | Checks all TypeScript types without building. Must finish with no errors before you ask for review. |
| `npm run typecheck:errors` | Checks the deliberately broken example file. It is **supposed** to report errors (currently exactly 9); see `docs/type-safety/expected-type-errors.md`. |
| `npm run lint` | Runs ESLint over the project. |
| `npm run test` | Runs the unit tests once with Vitest. |
| `npm run generate-routes` | Regenerates `src/routeTree.gen.ts` from the files in `src/routes/`. Do not edit that generated file by hand. |

## Checks on every pull request

`.github/workflows/pr-ci.yml` (workflow `PR CI`, job `quality`) runs on pull requests into `main`. It installs dependencies and then runs lint, typecheck, test and build, in that order. A green check means those steps passed. It is not a review: a person still approves and merges. See [docs/ci/pipeline-design.md](docs/ci/pipeline-design.md), [docs/ci/project-ci-inventory.md](docs/ci/project-ci-inventory.md) and [docs/ci/branch-protection-checklist.md](docs/ci/branch-protection-checklist.md).

## Where things live

| Path | What's there |
| --- | --- |
| `src/routes/` | Pages. Each file is a route, e.g. `src/routes/saved.tsx` is `/saved`. |
| `src/routes/__root.tsx` | The root document (html, head, body). It renders no header or footer. |
| `src/routes/_site.tsx` | Layout for the starter pages (`/`, `/about`): starter header and footer. Its pages are in `src/routes/_site/`. |
| `src/routes/dashboard.tsx` | Layout for every `/dashboard/*` page: renders `AppShell`. |
| `src/components/layout/navConfig.ts` | The one list of nav labels and paths (Home, Listings, Saved). |
| `src/components/dashboard/` | The shell (`AppShell`, `Sidebar`, `Header`, `NavItems`, `MobileNav`) and the page widgets (`MetricCard`, `PortfolioSummary`, `RecentActivity`, `PortfolioTable`, `DealsList`, `ProfileCard`). |
| `src/components/listings/` | Listing cards and forms, and `SavePropertyButton`. |
| `src/components/search/`, `src/components/saved/` | Search results, and the More like this block. |
| `src/server/` | Server functions: listings (`listings.ts`) and Saved Properties (`saved-properties.ts`). The signed-in user comes from the session, never from the request. |
| `src/lib/` | Helpers: Supabase clients (`supabase.client.ts`, `supabase.server.ts`), auth, search (`property-search.ts`), `deals.ts`, `format.ts`, `labels.ts`. |
| `src/fixtures/` | Mock data: `dashboard-mock.ts` (holdings, profile, activity) and `sample-investor-listings.ts` (deals). |
| `src/types/` | Shared TypeScript types. Import from `src/types/index.ts`. |
| `supabase/migrations/` | The SQL migrations, including pgvector, `match_properties`, the listings rules and the `saved_properties` table. |
| `.github/workflows/pr-ci.yml` | The pull-request check. |
| `src/styles/dashboard.css` | Responsive and accessibility styles for the dashboard shell. |
| `vite.config.ts` | Build configuration (TanStack Start, React, Tailwind, Nitro). |
| `docs/` | Planning, handoff and verification documents. |

## Docs

- [docs/sprint3-handoff.md](docs/sprint3-handoff.md): what shipped, how to demo it, known limits, next steps
- [docs/architecture-decisions.md](docs/architecture-decisions.md): why the shell is shaped this way and what the next sprint builds on
- [docs/investor-dashboard-brief.md](docs/investor-dashboard-brief.md): the client brief (what this sprint builds, and what it does not)
- [docs/dashboard-ia.md](docs/dashboard-ia.md): the dashboard pages, their URLs, and the layout decision
- [docs/component-plan.md](docs/component-plan.md): the components each page uses, and what each must not do
- [docs/verification-checklist.md](docs/verification-checklist.md): the checks run against the shell, with evidence
- [docs/semantic-search-requirements.md](docs/semantic-search-requirements.md), [docs/semantic-search-handoff.md](docs/semantic-search-handoff.md), [docs/match-properties-contract.md](docs/match-properties-contract.md): semantic search
- [docs/saved-properties/feature-brief.md](docs/saved-properties/feature-brief.md), [docs/saved-properties/data-model.md](docs/saved-properties/data-model.md), [docs/saved-properties/merge-record.md](docs/saved-properties/merge-record.md): Saved Properties
- [docs/handoff/sprint7-topic1-saved-properties-handoff.md](docs/handoff/sprint7-topic1-saved-properties-handoff.md): the Saved Properties handoff

## Known limits

- The dashboard home numbers are mock data.
- Search covers only your own listings, and it has no rate limit (each search is one paid embedding call). See [docs/semantic-search-verification.md](docs/semantic-search-verification.md).
- The Save button starts as "Save" even for a property you already saved. Clicking it still works.
- The two-investor privacy check for Saved Properties was done by hand, not in CI.
- The branch rule on `main` exists on this fork only, and it does not bind repository admins. See [docs/ci/branch-protection-checklist.md](docs/ci/branch-protection-checklist.md).

## Styling

The app uses [Tailwind CSS](https://tailwindcss.com/) plus `src/styles/dashboard.css`
for the dashboard shell.

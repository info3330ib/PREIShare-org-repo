# Pull request proposal: Saved Properties shortlist

## Proposal identity

This document is a proposal to merge the branch `feature/saved-properties` into `main`.
It is not a second copy of the PREIshare app, not a new repository, and not a new hosting project.
No `docs/onboarding/pr-description.md` exists in this repo, so nothing was changed there. This feature's proposal text lives only in this file.

Status: not opened yet. Not merged. Not verified on the Production URL.
Opening the pull request is the next step. Merging waits until the existing checks are green and a human has reviewed.

Update 2026-12-10: this proposal has since been opened and merged. That outcome is recorded in later notes, not in this file.

## User-visible change

A signed-in investor can:

- Keep a private shortlist of properties they chose to save, and nothing else. (`docs/saved-properties/delivery-plan.md`, `docs/saved-properties/demo-script.md`)
- Save and remove a property with one button that reads "Save", "Saving...", "Saved - Remove" and "Removing...". It sits on listing cards and on search results. (`src/components/listings/SavePropertyButton.tsx`, `src/components/listings/ListingCard.tsx`, `src/components/search/SearchResults.tsx`)
- Open the page at `/saved`, titled "Saved properties", from a "Saved" link in the existing menu. Someone who is not signed in is sent to the login page. (`src/routes/saved.tsx`, `src/components/layout/navConfig.ts`)
- See a "More like this" list under each saved property, built with the similarity search the app already had. (`src/components/saved/MoreLikeThis.tsx`)

This proposal does not add a new app, a new `properties` table, a second embedding column, a second CI workflow, or a new Vercel project.

## Privacy risk

The risk is that one investor could read or change another investor's saved rows. What limits it: the `saved_properties` table has Row Level Security turned on, with policies that compare each row's `user_id` to the signed-in person's `auth.uid()` (`supabase/migrations/20260415000000_saved_properties.sql`). The server code takes the investor from the sign-in session, never from the request (`src/server/saved-properties.ts`), and a test covers the ownership helper (`src/server/saved-properties.test.ts`). Naming this risk is not a claim that the app is safe. A person must still review it.

Rehearsal evidence: `docs/saved-properties/demo-rehearsal.md` says that on a local run, investor-b saw "You have not saved any properties yet." on `/saved` while investor-a had one property saved. It describes this as one browser check of one pair of accounts, and says it does not test a forged request or editing a row.

## How to demo

Follow `docs/saved-properties/demo-script.md`. Do not invent steps that file does not contain.

1. Sign in as Investor A on the existing login page.
2. Save a property from a card on the Listings page.
3. Save a property from a search result at `/search`.
4. Open Saved from the menu (`/saved`).
5. Look at the "More like this" block under a saved property.
6. Remove one saved property with "Saved - Remove".
7. Sign out, sign in as Investor B, and open Saved. Investor A's properties should not appear.

Rehearsal result (from `docs/saved-properties/demo-rehearsal.md` only): every script step is recorded as "worked" on a local run at `http://localhost:3000`, plus a signed-out visit to `/saved` that went to `/login`. The note says the clicks were done by an AI browser assistant and not by hand. It also records these misses: the "Saving..." and "Removing..." labels were not noted, Investor B has no listings so only "open Saved" was exercised for step 7, and the More like this list for one property looked loosely related.

## Checks that must be green before merge

Source: `.github/workflows/pr-ci.yml`. Do not edit that file. Do not add a workflow.

Job name copied from that file: quality

Its steps, in the order the file runs them: Install dependencies, Lint, Typecheck, Test, Build. These existing checks must all pass:

- install
- typecheck
- build
- lint
- test

The workflow runs on pull requests into `main`. A green check means those automated steps passed. It is not human approval. It is not Production proof.

## Limits

- An AI review may advise only. It must not approve, merge, or declare PREIshare safe. See `docs/ci/ai-pr-review-prompts.md`.
- No example findings from that file were copied into this note. They are a shape sample, not findings about this branch.
- No passwords, service-role keys, or connection strings belong in this note.
- Nobody should merge from this note alone. A human must review it first.

## Claim check

| Claim | Evidence file already on this branch | Matches? |
| --- | --- | --- |
| Investor can open a signed-in /saved page | `src/routes/saved.tsx` (redirects to `/login` when nobody is signed in, heading "Saved properties") | yes |
| Save and remove appear on cards and search results | `src/components/listings/SavePropertyButton.tsx`, `src/components/listings/ListingCard.tsx`, `src/components/search/SearchResults.tsx` | yes |
| Saved link is in the existing menu | `src/components/layout/navConfig.ts` | yes |
| More like this reuses the existing similarity search | `src/components/saved/MoreLikeThis.tsx` | yes |
| Shortlist is private to the signed-in investor | `supabase/migrations/20260415000000_saved_properties.sql` and `src/server/saved-properties.ts` | yes, as design. Evidence of it working is one browser check in the rehearsal. |
| Rehearsal result above | `docs/saved-properties/demo-rehearsal.md` | yes |
| Required checks are install, typecheck, build, lint, test | `.github/workflows/pr-ci.yml` | yes |

## Out of scope

This file does not open the pull request, merge it, or prove the Production URL.

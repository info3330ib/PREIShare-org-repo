# Saved Properties portfolio handoff (Sprint 7, topic 2)

Who this is for: the PREIshare sponsor (plain language, first two sections) and a future hiring manager (proof, the sections after).

Written 2026-12-10, from the notes listed at the bottom. Where a note does not exist or did not record something, this file says so instead of filling the gap.

## What an investor can do on Monday

- A signed-in investor can save a property from a listing card and see the button change from "Save" to "Saving..." to "Saved - Remove".
- They can open their private Saved page at `/saved` and see each saved property as a card with its title, its location, a "Saved - Remove" button, and a short "More like this" list of similar properties underneath. One example card on the live site was "Wooded lot with a creek, used for hunting", Hayward, WI.
- They can remove a property. The button shows "Removing..." and the card disappears. When the last one is removed, the page says "You have not saved any properties yet."
- Someone who is not signed in who opens `/saved` is sent to the login page.
- The live site is the stable Production address `https://prei-share-org-repo-self.vercel.app/`, the same Vercel Hobby project recorded in `docs/vercel-hobby-setup.md`. A Preview address, localhost (your own computer), or a "not found" page would not count as this proof.
- Also built, but not separately recorded on the live site: saving from search results, and the Saved link in the existing navigation menu. Both are described in the topic 1 handoff, and the Production check did not click them.

## Privacy a sponsor can repeat

Each investor can see and change only their own saved list, because the database itself hands back only that person's rows. Hiding the Save button is not what protects anyone.

What was actually seen: on the live site, after one investor saved a property, a second investor's Saved page did not show it (`docs/saved-properties/production-verification.md`). The same two-account test passed directly against the database before launch (`docs/saved-properties/data-model.md`), and the author confirmed it once more in a browser before the merge (`docs/saved-properties/merge-record.md`).

## What is still not claimed

- Editing a saved row was not exercised directly by the database test (`docs/saved-properties/data-model.md`). Save and remove were.
- The live check did not record what the second investor's page showed beyond A's property being absent, or the exact More Like This items for that account.
- The Vercel logs for the check showed no entries, and the file does not treat that as proof either way. The clock time of the log check was not recorded.
- The judgment checklist outcomes (sign-in, money, privacy, product intent) are the author's report. The evidence behind each was not written down (`docs/saved-properties/merge-record.md`).
- Known small gap: on listing cards and search results the button starts as "Save" even for a property already saved (`docs/saved-properties/verification-checklist.md`). Clicking it still works.
- `docs/saved-properties/demo-script.md` and `docs/saved-properties/demo-rehearsal.md` do not exist in the repo. No planned demo clicks or rehearsal observations are claimed here. The live walkthrough in `production-verification.md` is the only recorded demonstration.

## What changed since the topic 1 handoff

Earlier note: [topic 1 handoff](sprint7-topic1-saved-properties-handoff.md).

Topic 1's shortlist is done and live. That note said the feature was on a branch and not yet on Production. That warning is outdated: the feature was merged in pull request #2 (merge commit `b2133b0`) and the same Production address was then checked.

Feature branch that was merged: `feature/saved-properties`.

## Delivery proof

- Green merge (the existing `quality` check from `.github/workflows/pr-ci.yml` passed, a person other than the author approved, then merged; the workflow file was not changed): [merge record](../saved-properties/merge-record.md)
- Deploy reached the existing Production project (deployment matches the merge commit, HTTP 200 on the stable address): [production deploy check](../saved-properties/production-deploy-check.md)
- Environment-variable name check (names only; values stay in the host dashboard, never in git): [env-var verification](../saved-properties/env-var-verification.md)
- Production verification (the walkthrough on the stable address, plus the second-investor check): [production verification](../saved-properties/production-verification.md)
- Database privacy design and the two-account test: [data model](../saved-properties/data-model.md)
- Checks run before the pull request: [verification checklist](../saved-properties/verification-checklist.md)
- Demo script and rehearsal notes: not written, so not linked.

Plain meaning of the terms above: `pr-ci` / `quality` is the automatic check GitHub runs on every proposed change. Hobby is the free Vercel hosting plan, and this project has used one Hobby project since Sprint 1. Row Level Security is the database rule that limits each signed-in person to their own rows.

## What a hiring manager can check

I directed an agent to draft the notes and code, then judged them against the feature and the repo that already existed. The shortlist reuses the existing listings table and the existing similarity helper for More Like This, so no second embedding column was added. It shipped through the existing pull-request check and a separate human approval, and the existing workflow file was left alone. The live site was verified on the stable Production address, not a Preview link, and the notes say plainly what was not recorded. No secret values appear in any of these files.

## Honest next actions

- Ask the sponsor which extra shortlist detail they want next, such as notes on a saved property or sorting the list.
- Make the "Save" button start as "Saved - Remove" for properties already saved, a small change on this same repo and Hobby project.
- Practice the one-sentence privacy explanation above for an interview.
- Write the missing demo script and rehearse it once on the live address, so the sponsor demo is backed by a recorded run.

## What we did not do

No new app. No recreated properties table. No second `saved_properties` table. No second embedding column. No second CI workflow. No new Vercel project. No secrets in this file.

## Notes this handoff is based on

- docs/handoff/sprint7-topic1-saved-properties-handoff.md
- docs/saved-properties/merge-record.md
- docs/saved-properties/production-deploy-check.md
- docs/saved-properties/env-var-verification.md
- docs/saved-properties/production-verification.md
- docs/saved-properties/data-model.md
- docs/saved-properties/verification-checklist.md
- docs/vercel-hobby-setup.md

Not found in the repo: docs/saved-properties/demo-script.md, docs/saved-properties/demo-rehearsal.md.

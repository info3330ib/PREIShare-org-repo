# Saved Properties delivery plan

Status: topic 2 delivery plan, written on 2026-12-10 after the delivery steps had already run. It records the order that was meant to be followed and what happened at each stage. The shortlist already exists. This note does not build it again and does not merge anything.

## Where the work already is

- Repository: this existing PREIshare repo. Not a new app.
- Feature branch: `feature/saved-properties`
- What `git branch --show-current` printed: `docs/production-verification`. This note sits on the branch of the open documentation pull request, not on the feature branch, because `feature/saved-properties` was already merged into `main` (PR #2, merge commit `b2133b0`, see `docs/saved-properties/merge-record.md`).
- Because of that merge, the feature is now what Production serves. The earlier wording "not live until a later merge" is outdated.

## What I confirmed by reading (do not rebuild these)

| Doc I opened | One sentence I found | What it means for delivery |
| --- | --- | --- |
| docs/handoff/sprint7-topic1-saved-properties-handoff.md | "What topic 2 must do (in this order)" starts with opening a pull request from `feature/saved-properties` into `main`, and says not to merge from that note. | Topic 2 delivers this branch. It does not merge from the handoff itself. |
| docs/saved-properties/feature-brief.md | The only actor is the signed-in investor, who may read and change only their own shortlist. | The investor shortlist is already specified. Do not recreate it. |
| docs/saved-properties/verification-checklist.md | It is the person's half of the checks, next to the scripts the repo already runs. | Repo checks from topic 1 are done. This plan does not list them as missing. |
| docs/saved-properties/production-readiness.md | Production deploys from `main` on the existing Hobby project, and a later update says the shortlist was merged in PR #2. | The shortlist reached Production only through that merge. |
| docs/vercel-hobby-setup.md | One Vercel Hobby project exists, with one stable Production URL. | Production deploys from `main`. No new project is needed. |

## Delivery order and what happened

1. **Sponsor demo of the branch.** No demo script or rehearsal notes were written (`docs/saved-properties/demo-script.md` and `docs/saved-properties/demo-rehearsal.md` do not exist). The only recorded demonstration is the live walkthrough in `docs/saved-properties/production-verification.md`, run after the merge.
2. **One pull request** from `feature/saved-properties` into `main`: PR #2. A pull request is a proposal, not a merge.
3. **Green check from the existing pr-ci workflow.** The check is `.github/workflows/pr-ci.yml`, the job named `quality`. It already runs install, typecheck, build, lint, and test. It was reported passing on PR #2. No second workflow was added and the file was not edited.
4. **Human review** using the checklists already in docs/ci: `docs/ci/human-judgment-checklist.md`, `docs/ci/ai-pr-review-prompts.md`, and `docs/ci/branch-protection-checklist.md`. A person other than the author approved PR #2. A green check is not a substitute for a person. Details are in `docs/saved-properties/merge-record.md`.
5. **Merge to main** only after the green check and the human review. The merge commit is `b2133b0`. The owner bypass on the branch rule was not used.
6. **Production check** on the same Production URL recorded in `docs/vercel-hobby-setup.md`. Not localhost. Not a Preview URL. Not the host dashboard URL. See `docs/saved-properties/production-deploy-check.md`, `docs/saved-properties/env-var-verification.md`, and `docs/saved-properties/production-verification.md`.

## Forbidden in this delivery

- Do not scaffold a new app.
- Do not create a new `saved_properties` table. Topic 1 already added it.
- Do not add a second continuous integration workflow.
- Do not create a new Vercel project or a new GitHub repository.
- Do not paste API keys, passwords, tokens, or .env values into this file.
- Do not treat a Preview URL, localhost, or a 404 as a successful ship.

## Same host only

- Host notes: `docs/vercel-hobby-setup.md`
- Plan: Hobby (free). One project for the whole course.
- Production URL: `https://prei-share-org-repo-self.vercel.app/` (recorded in `docs/vercel-hobby-setup.md`).
- What I saw on that URL today: a command-line request on 2026-12-10 returned HTTP 200 for `/` with no 404 text in the response, and the app rendered during the signed-in walkthrough in `docs/saved-properties/production-verification.md`. A working homepage does not by itself mean `/saved` is live. That page was checked separately: signed out it redirects to the login page, and signed in it showed the saved cards.

## How I will know Production is healthy

- Healthy means the Production URL returns HTTP 200 and the app renders.
- A 404, including a 404 on every route, is a failure. "Status below 500" is not success.
- Deployment logs for the Production deployment of `main` are a later check. A build log does not override a live 404. The log view for the walkthrough was empty, and `docs/saved-properties/production-verification.md` does not treat that as proof either way.

## Risks a sponsor can read

- The feature is live now, so the earlier risk that the public site would not show Saved Properties no longer applies.
- Two investors must never see each other's saves. The database rule from topic 1 is the protection, not a hidden button. A second investor did not see the first investor's save in the database test, in the browser check before the merge, or in the live walkthrough.
- The `saved_properties` database change had to be applied on the live database or Save could fail after the website updated. The merge record notes the Supabase project check passed before the merge. No key is written in git.
- Not recorded: the clock time of the log check and what the second investor's page showed beyond the first investor's property being absent.

## What this plan does not do

This file does not open a pull request, does not merge, and does not create the later demo, review, or production notes. Those are recorded in the files linked above.

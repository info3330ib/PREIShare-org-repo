# Saved Properties delivery plan

Status: topic 2 delivery plan. The shortlist already exists. This note does not build it again and does not merge.

Update 2026-12-10: the stages below have since been carried out. Their outcomes are recorded in `docs/saved-properties/merge-record.md`, `docs/saved-properties/production-deploy-check.md`, and `docs/saved-properties/production-verification.md`, not in this plan.

## Where the work already is

- Repository: this existing PREIshare repo. Not a new app.
- Feature branch: `feature/saved-properties`
- Branch check: `git branch --show-current` should print `feature/saved-properties` before any step below. If it prints `main`, check out the existing branch. Do not start a second feature.
- This branch is not what Production serves. Save, `/saved`, and More Like This are not live until the merge to `main` in stage 5.

## What I confirmed by reading (do not rebuild these)

| Doc I opened | One sentence I found | What it means for delivery |
| --- | --- | --- |
| docs/handoff/sprint7-topic1-saved-properties-handoff.md | "What topic 2 must do (in this order)" starts with opening a pull request from `feature/saved-properties` into `main`, and says not to merge from that note. | Topic 2 delivers this branch. It does not merge from the handoff itself. |
| docs/saved-properties/feature-brief.md | The only actor is the signed-in investor, who may read and change only their own shortlist. | The investor shortlist is already specified. Do not recreate it. |
| docs/saved-properties/verification-checklist.md | It is the person's half of the checks, next to the scripts the repo already runs. | Repo checks from topic 1 are done. This plan does not list them as missing. |
| docs/saved-properties/production-readiness.md | Production deploys from `main` on the existing Hobby project, and the shortlist is not on Production until this topic merges. | The shortlist reaches Production only through the merge. |
| docs/vercel-hobby-setup.md | One Vercel Hobby project exists, with one stable Production URL. | Production deploys from `main`. No new project is needed. |

## Delivery order

1. **Sponsor demo of the branch,** before anyone claims the public site has the feature. A demo is a guided showing of what a signed-in investor can do.
2. **One pull request** from `feature/saved-properties` into `main`. A pull request is a proposal, not a merge.
3. **Green check from the existing pr-ci workflow.** The check is `.github/workflows/pr-ci.yml`, the job named `quality`. It already runs install, typecheck, build, lint, and test. Wait until it is green. Do not add a second workflow and do not edit that file.
4. **Human review** using the checklists already in docs/ci: `docs/ci/human-judgment-checklist.md`, `docs/ci/ai-pr-review-prompts.md`, and `docs/ci/branch-protection-checklist.md`. A green check cannot see every privacy mistake, so a person must read the change.
5. **Merge to main** only after the green check and the human review are both done.
6. **Production check** on the same Production URL recorded in `docs/vercel-hobby-setup.md`. Not localhost. Not a Preview URL. Not the host dashboard URL.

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
- What the Production URL should show before the merge: the app that is already shipped, with HTTP 200. It does not have to show `/saved` yet. A working homepage does not mean Saved Properties is live.

## How I will know Production is healthy (after the merge)

- Healthy means the Production URL returns HTTP 200 and the app renders.
- A 404, including a 404 on every route, is a failure. "Status below 500" is not success.
- Deployment logs for the Production deployment of `main` are for the later check. A build log does not override a live 404.

## Risks a sponsor can read

- Until the merge, the public site will not show Saved Properties.
- Two investors must never see each other's saves. The database rule from topic 1 is the protection, not a hidden button.
- If the `saved_properties` database change is not applied on the live database, Save can fail after the website updates. Confirm that with whoever manages Supabase. Do not put the key in git.

## What this plan does not do

This file does not open a pull request, does not merge, and does not create the later demo, review, or production notes. Those are the next steps.

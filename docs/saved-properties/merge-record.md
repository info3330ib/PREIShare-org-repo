# Saved Properties merge record

This file is the receipt for moving Saved Properties from the side branch onto main. It does not turn on branch protection. It does not deploy the site. It does not replace the pull request on GitHub.

Date: 2026-12-10

Written afterwards: the merge below happened on 2026-12-10 at 21:10 -0700. This receipt was first written after that merge and was revised later the same day, once the review and run records existed.

A note on the order of the work: this delivery did not follow the order in the plan. The pull request was approved, checked and merged first, and the written review record, run log and delivery plan were completed afterwards, from GitHub's record. This receipt describes the order as it actually happened, so a reader can see which parts came before the merge and which came after.

## Sources I read before deciding

- docs/ci/branch-protection-checklist.md
- docs/saved-properties/human-review-record.md (on `feature/saved-properties`, not yet on `main`)
- docs/saved-properties/pr-ci-run-log.md (on `feature/saved-properties`, not yet on `main`)
- docs/saved-properties/pr-description.md (on `feature/saved-properties`, not yet on `main`)

An AI assistant helped draft notes. I did not ask it to approve or merge, and it did neither.

## Branch protection on main

- Date I checked the checklist and GitHub: 2026-12-10
- GitHub user: info3330ib
- Could I change Settings on this repo: yes, as admin of this fork
- What the enforcement record says is actually saved for main: a pull request is required before merging (saved), one human approval is required (saved), and the required status check is `quality` (saved). Requiring the branch to be up to date was not attempted. A limit on who may merge was not shown on the page, so it is not set.
- Required status check name the checklist tried to require, from the existing workflow .github/workflows/pr-ci.yml, not a new workflow: `quality`
- Admins are not held to the rule: GitHub reports the check at enforcement level `non_admins`, and the option to block bypassing is off. The rule exists on this fork only, not on the team repository.
- If I could not change settings, the maintainer must confirm: not needed on the fork. The team repository is unprotected by this work.

Writing this file does not turn a rule on. A rule that did not save is not enforced.

## Gate 1: existing pr-ci check

- Pull request: #2 and https://github.com/info3330ib/PREIShare-org-repo/pull/2
- Head branch: feature/saved-properties
- Base branch: main
- Result on the latest commit before I clicked Merge: green
- Run id or run URL from GitHub, compared with docs/saved-properties/pr-ci-run-log.md: https://github.com/info3330ib/PREIShare-org-repo/actions/runs/48708672563 (run 3, all steps passed). It matches the run in the log.
- Commit id that the green check covered: b478c94a737ab0bf6de67c5307e1e78262796ce6, the head of the pull request
- I merged while pr-ci was red or not run: no

## Gate 2: human review

- Was docs/saved-properties/human-review-record.md complete before merge: no. That record was written after the merge. Its product intent outcome was needs-info when first written, and the author changed it to pass later on 2026-12-10, also after the merge. All four sections are pass in it now.
- A human approval did exist on GitHub: one APPROVED review, submitted 2026-12-10 at 21:09 -0700, 41 seconds before the merge, from someone other than the author.
- Human reviewer name, a person and not an AI tool: Andrew M., as reported by the author
- Review date: 2026-12-10
- Open blockers at merge time: not recorded at the time. Product intent was open when the review record was first written, on the question of whether the change matches the private shortlist intent. The author later decided it matches the feature brief and marked it pass, with two follow-ups that are not blockers: the pages say "sponsor" while the task says "investor", and More like this returned loosely related results.

## Human judgment checklist outcomes

From `docs/ci/human-judgment-checklist.md`.

At merge time the author reported all four sections as pass, and the evidence behind them was not written down. The later human review record marks them like this:

| Section | At merge time (author's report) | Human review record, written afterwards |
| --- | --- | --- |
| Sign-in | pass | pass |
| Money | pass | pass |
| Privacy | pass | pass |
| Product intent | pass | pass (first written as needs-info, changed to pass later on 2026-12-10) |

No obvious security leaks or flaws were found. After the merge, the features were reported working on Production as they did before the merge.

## Merge decision

- Both gates passed before the merge: Gate 1 yes. Gate 2 only in part. One human approval was recorded on GitHub 41 seconds before the merge, but the written review record was completed afterwards, so it was not complete before the merge as this step defines it.
- I clicked Merge: yes. I merged after the green check and that one approval, before the written review record existed.
- If I did not merge, the gate that failed and why I stopped: not applicable, because the pull request was merged. The part that came late was the written review record. It is complete now, with all four sections marked pass.
- Merge method GitHub showed: merge commit
- Merge commit id GitHub showed after merge: b2133b07af001223ad3583984fa8da86aadfe483 (short: b2133b0)
- If squash or rebase created a different id than the commit pr-ci checked, both ids: not a squash. The merge commit has two parents, the earlier tip of main and b478c94 (the commit the green check covered), so b478c94 is contained in main unchanged.
- Merge commit author: `info3330ib`, which is also the account GitHub lists as having merged it
- Date and time merged: 2026-12-10 21:10 -0700
- How this receipt reached the repo: not by a direct push to main, because main is protected. The first version arrived in pull request 3, a follow-up docs pull request. This revision arrives in a later docs pull request.

## After the merge

- The Production deployment and the live check are in `docs/saved-properties/production-deploy-check.md`.
- The practice pull request with a planted privacy mistake (#1) is separate and was not merged.

## What this step did not do

- Did not create a new Vercel project or treat a Preview URL as the ship.
- Did not add a second workflow beside .github/workflows/pr-ci.yml.
- Did not rebuild the shortlist, the properties table, or pgvector.
- Did not paste secrets, keys, or passwords.
- This file has no API keys, tokens, cookies, `.env` values, or Supabase project identifiers.

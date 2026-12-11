# Saved Properties pr-ci run log

## What this log proves
This file records the existing PR CI run for the Saved Properties pull request.
It is not a merge record. It is not a Production deploy check.
No second workflow was added. The only workflow that counts is `.github/workflows/pr-ci.yml`.

How this log was made: it was written after the run, on 2026-12-10 at 22:59 -0700, by reading the run back from GitHub's public record of the repository. It is not a note taken while the run was in progress. The pull request had already been closed by then.

## Pull request
- Branch: feature/saved-properties
- Base branch: main
- Pull request URL: https://github.com/info3330ib/PREIShare-org-repo/pull/2
- Pull request title: Add Saved Properties: a private shortlist for each signed-in investor
- Pull request state when I read it: closed
- Body source: `docs/saved-properties/pr-description.md` is the proposal text this feature was meant to use. Whether it was pasted into the pull request unchanged was not checked here.

## Commit the green run tested
- Commit SHA tested by the green quality run: b478c94a737ab0bf6de67c5307e1e78262796ce6
- Short SHA (first 7 characters): b478c94
- Commit message: docs: record that remove on /saved was confirmed in a browser
- This SHA is the snapshot PR CI actually ran, not only the branch name. It was the head of the pull request.

## Workflow
- Workflow file: .github/workflows/pr-ci.yml
- Workflow name on GitHub: PR CI
- Job name: quality
- Trigger that started the recorded run: the `pull_request` event. GitHub's record does not name the action (opened or synchronize). The run started 5 seconds after the pull request was created, which fits opened.
- Run URL (the Checks / Actions link for this run): https://github.com/info3330ib/PREIShare-org-repo/actions/runs/48708672563
- Run number and attempt: 3, attempt 1
- Date and time of the run: 2026-12-10 20:49 -0700 (2026-12-11 03:49 UTC). The job took about 17 seconds.

## Step results on that run
Record what the quality job showed. Use passed or failed. Overall must be passed before this log is done.

| Step | Result | Notes |
| --- | --- | --- |
| install | passed | Shown on GitHub as "Install dependencies" |
| typecheck | passed | Shown as "Typecheck" |
| build | passed | Shown as "Build" |
| lint | passed | Shown as "Lint" |
| test | passed | Shown as "Test" |

- The workflow runs them in this order: Install dependencies, Lint, Typecheck, Test, Build.
- Overall pr-ci result: passed
- First run passed with no earlier failure: yes

## If an earlier run failed
No earlier failure. GitHub's record shows one PR CI run for this branch, and it passed.

- Failed step name: none
- Error in one sentence (no secrets): none
- Existing file the log named and that was changed: none
- What changed, in one sentence: none
- Later run that passed (run URL): none
- SHA of that later green run, if different: same

## Log commit after the green feature run
Pushing this file would normally start another pr-ci run. It did not, because the workflow only runs for an open pull request into `main`, and no pull request is open for this branch.

- Log commit SHA: the commit that adds this file. A file cannot contain its own commit id, so find it with `git log -- docs/saved-properties/pr-ci-run-log.md`.
- Newest quality run after the log push: none started
- Newest quality result: not applicable

## What this step did not do
- Did not add a second workflow file.
- Did not edit branch protection.
- Did not merge the pull request.
- Did not treat a Vercel Preview URL, localhost, or a 404 as the pr-ci result.
- Did not paste secrets, .env values, or service-role keys.
- Did not open a new pull request for this log.

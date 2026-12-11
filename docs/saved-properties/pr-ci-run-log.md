# Saved Properties pr-ci run log

## What this log proves
This file records the existing PR CI runs for the Saved Properties work: the run on the original feature pull request, and the newest run after this log was pushed.
It is not a merge record. It is not a Production deploy check.
No second workflow was added. The only workflow that counts is `.github/workflows/pr-ci.yml`.

How this log was made: it was written after the runs, on 2026-12-10 at 23:03 -0700, by reading each run back from GitHub's public record of the repository. It is not a note taken while a run was in progress.

## Pull requests
- Branch: feature/saved-properties
- Base branch: main
- Original feature pull request: https://github.com/info3330ib/PREIShare-org-repo/pull/2
  - Title: Add Saved Properties: a private shortlist for each signed-in investor
  - State when I read it: closed
- Pull request this log was pushed under: https://github.com/info3330ib/PREIShare-org-repo/pull/6
  - Title: docs: add Saved Properties delivery notes and pr-ci run log
  - State when I read it: open, mergeable state clean
  - Docs only: it carries the delivery notes and this log. It is a second pull request from the same branch, opened after the first one was closed, so that pushing this log would start PR CI.
- Body source: `docs/saved-properties/pr-description.md` is the proposal text for the feature pull request. Whether it was pasted into either pull request unchanged was not checked here.

## Commit the green feature run tested
This is the run on the original feature pull request.

- Commit SHA tested by the green quality run: b478c94a737ab0bf6de67c5307e1e78262796ce6
- Short SHA (first 7 characters): b478c94
- Commit message: docs: record that remove on /saved was confirmed in a browser
- This SHA is the snapshot PR CI actually ran, not only the branch name. It was the head of the pull request.

## Workflow
- Workflow file: .github/workflows/pr-ci.yml
- Workflow name on GitHub: PR CI
- Job name: quality
- Trigger that started the feature run: the `pull_request` event. GitHub's record does not name the action (opened or synchronize). The run started 5 seconds after the pull request was created, which fits opened.
- Feature run URL: https://github.com/info3330ib/PREIShare-org-repo/actions/runs/48708672563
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
No earlier failure. GitHub's record shows one PR CI run for this branch before this log was pushed, and it passed.

- Failed step name: none
- Error in one sentence (no secrets): none
- Existing file the log named and that was changed: none
- What changed, in one sentence: none
- Later run that passed (run URL): none
- SHA of that later green run, if different: same

## Log commit after the green feature run
Pushing this file started another pr-ci run once pull request 6 was open. The log commit is separate from the feature SHA above.

- Log commit SHA: 80c109207e92b293c55eb1b33687dca1800b78b4 (short: 80c1092), "Record green pr-ci run for Saved Properties"
- Newest quality run after the log push: https://github.com/info3330ib/PREIShare-org-repo/actions/runs/48725138686
- Run number and attempt: 7, attempt 1, started by the `pull_request` event on pull request 6, 4 seconds after that pull request was created
- Date and time of that run: 2026-12-10 23:02 -0700 (2026-12-11 06:02 UTC). It took about 32 seconds.
- SHA it tested: 80c109207e92b293c55eb1b33687dca1800b78b4, the log commit
- Steps on that run: Install dependencies, Lint, Typecheck, Test and Build all passed
- Newest quality result: passed

Editing this file again, to add these lines, is a later commit that starts yet another run. That run is not recorded here. This log does not chase its own newest commit.

## What this step did not do
- Did not add a second workflow file.
- Did not edit branch protection.
- Did not merge the pull request.
- Did not treat a Vercel Preview URL, localhost, or a 404 as the pr-ci result.
- Did not paste secrets, .env values, or service-role keys.

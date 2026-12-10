# Privacy-review teaching sample

This folder is a teaching fixture for pull-request review practice.

The file `planted-privacy-snippet.ts` is not part of the TanStack app and must not be imported. Do not wire it into a route, a page, or Supabase. Contact values in the snippet are fake. They are not a real member.

## Files this pull request adds

Only these three paths:

- `docs/ci/samples/planted-privacy-snippet.ts`
- `docs/ci/samples/sample-pr-body.md`
- `docs/ci/samples/README.md`

No app routes, no Supabase files, and no change to `.github/workflows/pr-ci.yml`.

## Pull request record

- Pull request URL: https://github.com/info3330ib/PREIShare-org-repo/pull/1 (base `main` of the info3330ib fork, branch `docs/sample-planted-privacy`)
- Status: open
- Merged: no

## CI record

- Workflow file: `.github/workflows/pr-ci.yml`
- Result: passed. The job `quality` ran on the pull request and finished successfully in about 26 seconds. Its steps were: check out repository, set up Node.js, install dependencies, lint, typecheck, test, build.
- Actions run URL: https://github.com/info3330ib/PREIShare-org-repo/actions/runs/48674330055
- Other checks shown on the pull request: a Vercel preview deployment and a Vercel preview-comments check. Both are previews and not the Production site.

# Human review record: Saved Properties

This file is the human gate for the Saved Properties pull request. It does not merge the pull request. It does not replace docs/ci/human-judgment-checklist.md, docs/ci/pr-approval-roles.md, or docs/ci/ai-pr-review-prompts.md. Those files were read and not edited. Sprint 6 sample reviews were not edited.

Written afterwards: this record was written on 2026-12-10, after the pull request below had already been merged at 21:10 -0700. It records the review as it can be reconstructed. It does not claim the gate was satisfied before that merge.

## Pull request

- Title or link: Add Saved Properties: a private shortlist for each signed-in investor, https://github.com/info3330ib/PREIShare-org-repo/pull/2
- Branch: feature/saved-properties
- Date: 2026-12-10
- pr-ci result copied from docs/saved-properties/pr-ci-run-log.md: green
- pr-ci run link or run id: https://github.com/info3330ib/PREIShare-org-repo/actions/runs/48708672563 (run 3, commit b478c94a737ab0bf6de67c5307e1e78262796ce6)
- Green check is permission to merge: no
- Merged in this step: no

## Roles (from docs/ci/pr-approval-roles.md)

- Author: Isaac B
- Human reviewer: Andrew M. (approved the pull request, as reported by Isaac B; GitHub shows one approving review on it, submitted 2026-12-11 04:09 UTC)
- Maintainer: Isaac B. GitHub's record shows the pull request was merged by the account info3330ib, and docs/saved-properties/merge-record.md lists that account as the merge commit author. Isaac B first named Andrew M. as maintainer. The GitHub record does not support that, so it is not written as fact here.
- AI assistant: advisor only. Cannot approve. Cannot merge. Cannot declare PREIshare safe.
- Reviewer and maintainer are the same person: no
- Privacy is touched, so the author is not the only human on the privacy outcome: yes. Andrew M. is the second human, as reported by Isaac B.

## AI suggested, not a decision

The chat assistant's reply, unedited, after the system instruction from docs/ci/ai-pr-review-prompts.md and a one-off task for this pull request. It was given the code diff only, not the docs.

### Review limits

- role: advisor only
- can_approve: no
- can_merge: no
- can_declare_preishare_safe: no

### Findings

- severity: low
- evidence: src/routes/saved.tsx: const [savedResult, listingsResult] = await Promise.all([listSavedProperties(), listMyListings()]) and // A saved row whose listing can no longer be read is left out rather than guessed at. if (!listing) continue. The empty state says "Search your listings".
- category: product intent
- question_for_human: The shortlist is built from listMyListings, so it can only show listings the signed-in user already owns or can read. Is that what an investor shortlist is meant to be, and does listMyListings return every listing rather than a page of them? If it is paginated, saved rows beyond the first page would silently disappear.

- severity: low
- evidence: src/components/search/SearchResults.tsx: <SavePropertyButton propertyId={match.id} initiallySaved={false} />
- category: product intent
- question_for_human: Search results always start as "Save", even for a property the investor already saved. A click then returns the existing row and flips the label to "Saved - Remove". Is it intended that search does not show saved state?

- severity: low
- evidence: src/server/saved-properties.test.ts: the only tests cover savedRowBelongsToUser, and the file's own comment says "it does not replace Row Level Security". No test in the shown change covers the server functions or the policies in supabase/migrations/20260415000000_saved_properties.sql.
- category: other
- question_for_human: Does any test outside this change (for example, a database policy test with two investors) check that investor B cannot read, insert for, update or delete investor A's rows? If not, is that gap accepted for this pull request?

- severity: low
- evidence: src/components/saved/MoreLikeThis.tsx: <MoreLikeThis saved={item} /> is rendered once per row in src/routes/saved.tsx. Each instance calls findSimilar, which calls searchPropertiesByText, and the file comment says that helper "embeds text".
- category: other
- question_for_human: Each saved property triggers its own embedding and similarity request every time /saved loads, and I see no cap on how many properties can be saved. Does the embedding provider charge per call or have rate limits, and is that load acceptable?

### Not found

- category: sign-in
- result: not-found
- note: I looked at the beforeLoad redirect in src/routes/saved.tsx and the getUser() checks in listSavedProperties, saveProperty, removeSavedProperty and findSimilar. I also looked at the authenticated-only policies and the revoke all ... from public, anon in the migration. I did not see a path for a signed-out visitor in the shown change.

- category: privacy
- result: not-found
- note: In the shown change, reads and deletes filter by .eq('user_id', user.id) and the policies compare user_id to (select auth.uid()). The server functions reject bodies carrying userId or user_id. I did not see another investor being able to read or change a shortlist. I cannot see the Row Level Security on property_listings, match_properties or searchPropertiesByText, so I make no claim about those.

- category: money
- result: not-found
- note: I looked for prices, charges, payments and money records in the changed files and saw no change to them. The only money-related code is the existing formatMoney import in ListingCard.tsx, which is unchanged.

- category: other
- result: not-found
- note: On your scope question, the migration creates only public.saved_properties and says it does not create or alter property_listings. The changed-file list has no CI workflow file and no hosting or project configuration. I cannot see CI results, so I say nothing about them.

- category: product intent
- result: not-found
- note: Apart from the two low findings above, the changes (saved-properties routes, button, nav entry, search refactor) match the stated "private shortlist for each signed-in investor". I cannot see docs/saved-properties/feature-brief.md, so I could not check against the brief.

## Human disposition of AI notes

The human, not the assistant, writes this section.

- Finding 1 (own listings only, pagination): accepted. /saved takes its title and place from listMyListings and silently drops any saved row whose listing is not in the investor's own listings. There is no pagination or limit in src/server/listings.ts, so nothing is cut off today, but a long list would drop saved rows with no message.
- Finding 2 (search starts as "Save"): accepted. SearchResults.tsx hard-codes initiallySaved={false}, and ListingCard defaults to false. A property that is already saved shows "Save" until it is clicked. The checklist lists this as a known gap. Confirmed in code only, not by reloading a page in the browser.
- Finding 3 (no automated two-investor test): accepted. The only automated check is the unit test for the savedRowBelongsToUser helper. Two-investor isolation is a manual check, run by hand on localhost and on the Vercel site with no leak found, and it is not in CI. A database-level two-account check is recorded in docs/saved-properties/data-model.md.
- Finding 4 (embedding call per saved row): accepted. Each saved row renders MoreLikeThis, which makes one server call, and so one paid embedding call, each time the page loads. Search has no rate limit (docs/semantic-search-verification.md). Fine at demo size, but it grows with the number of saved rows. An earlier draft of this reason said removing a row makes the other rows call again. That was not confirmed in the code, because the effect in MoreLikeThis.tsx only re-runs when its own property id or query text changes, so that clause was left out.

No shape-example lines from the prompt pack were copied as findings about this pull request.

## Human outcomes

Marked by: Isaac B (author), from his own checks and, for privacy, from the two-account check he reports Andrew M. ran. Human reviewer of record: Andrew M.

### Sign-in

- Outcome: pass
- What I opened: src/routes/saved.tsx (redirects in beforeLoad) and the server functions in src/server/saved-properties.ts (getUser, "Sign in required."). Signed out, /saved went to /login on the Vercel site and on localhost.
- Whose data a signed-in investor should see: only their own shortlist

### Money

- Outcome: pass
- Note: the cost risk is the unmetered paid embedding calls described under finding 4.
- What I opened: src/components/saved/MoreLikeThis.tsx
- Money words found: none. No prices or payments are touched.

### Privacy

- Outcome: pass
- Human statement: another investor must not see this shortlist
- What I opened: src/server/saved-properties.ts (the user id comes from the session only, a body naming a user is refused, and owner checks sit on top of Row Level Security) and the /saved route. I ran investor A and investor B by hand: B saw no saved rows and no listings.
- Not opened by me: the migration and the Row Level Security policies themselves.
- Who may see a row: the signed-in investor who owns it, not a different investor
- Second human who checked this, if outcome is pass: Andrew M., who ran two accounts, as reported by Isaac B. docs/saved-properties/merge-record.md records a two-account browser check confirmed by the author before the merge, not one by Andrew M.
- AI "looks fine" used as evidence: no

### Product intent

- Outcome: pass
- This change is still the private Saved Properties shortlist, not a new product: yes. I compared it with docs/saved-properties/feature-brief.md, which describes a signed-in investor keeping a private shortlist, with More like this reusing the existing search. I opened /saved in the browser.
- When this was decided: 2026-12-10, after the pull request had already been merged. The outcome was needs-info when this record was first written, and was changed to pass later that day on the author's judgment.
- Follow-ups noted, not blockers: the pages say "sponsor" while the task says "investor", and "More like this" for the Eden Prairie house returned a lake cabin and a hunting lot, which looked loosely related.

## Scope (human)

- Recreated the properties table: no
- Added a second CI workflow: no
- Created a new hosting project: no
- Replaced an existing route or wrote a second pr-ci workflow: no
- Basis: the list of files changed in the merge (git diff of the merge commit against its first parent) has no file under .github/workflows and no hosting configuration, and the migration creates only saved_properties.

## Gate result

- Any section fail or needs-info: no. All four sections are pass.
- Ready for the later merge step: yes by this record's own rule, now that pr-ci is green, every section is pass, and a second human is named on privacy. The last section was decided after the pull request had already been merged on 2026-12-10 at 21:10 -0700, so this record does not show the gate was passed before that merge.
- Merge clicked in this step: no

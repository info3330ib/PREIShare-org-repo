# Saved Properties demo rehearsal

## Where I rehearsed

- Date: 2026-12-10, about 10:30 pm MST (America/Denver)
- Branch: feature/saved-properties
- Script followed: docs/saved-properties/demo-script.md
- Place: local development server only
- Local address I opened: http://localhost:3000
- This was not the Production URL and not a Preview URL.
- Test investor labels (no passwords, no emails): investor-a and investor-b
- How the clicks were done: in the built-in browser by an AI browser assistant, which sent back the notes this log is written from. I did not click through it myself. The notes are the only source of results below.
- Shared data: the local server and the Vercel app use the same database. Investor A already had the wooded lot saved from an earlier run on the Vercel app, so it was removed first to start from an empty Saved list.

## Steps I followed

### Script step: 1. Sign in as Investor A

- What the script told me to do: sign in as an investor using the login page the app already has.
- What I did: signed in as investor-a at `/login`. The credentials were typed by hand, because the secure sign-in card does not work on http://localhost.
- What I saw (heading, button, list, or error text): the dashboard at `/dashboard` with the same mock-data figures as on the Vercel app ($543,000 portfolio value, 4 holdings, 2 open deals).
- Result: worked

### Script step: 2. Save a property from a card

- What the script told me to do: press the save button on a card on the Listings page.
- What I did: on `/dashboard/listings` I pressed Save on the first card, the wooded lot.
- What I saw (heading, button, list, or error text): the button turned into "Saved - Remove". The "Saving..." label in between was not noted.
- Result: worked

### Script step: 3. Show the same control on search results

- What the script told me to do: open `/search`, search, and save one result.
- What I did: at `/search` I searched "family-friendly home close to good schools" and pressed Save on the top result, the Eden Prairie house.
- What I saw (heading, button, list, or error text): three results with similarity scores of 0.625 (four-bedroom house on a cul-de-sac, Eden Prairie, MN), 0.304 (loft in the middle of the city, Minneapolis, MN) and 0.265 (beachfront duplex, Myrtle Beach, SC). The Eden Prairie button turned into "Saved - Remove".
- Result: worked

### Script step: 4. Open Saved

- What the script told me to do: open the Saved item in the menu, which goes to `/saved`.
- What I did: opened `/saved`.
- What I saw (heading, button, list, or error text): both saved properties, the Eden Prairie house and the wooded lot, each with a "Saved - Remove" button and a "More like this" list.
- Result: worked

### Script step: 5. Open More like this

- What the script told me to do: show the More like this block under a saved property.
- What I did: looked at the More like this list under each saved property.
- What I saw (heading, button, list, or error text):
  - Eden Prairie house: the Pine Lake A-frame, the wooded lot, and the farmland.
  - Wooded lot: the Pine Lake A-frame, the farmland, and the Gatlinburg lodge.
- Result: worked. The block appeared with results for both properties. See the mismatches section for how relevant the Eden Prairie results looked.

### Script step: 6. Remove one

- What the script told me to do: press "Saved - Remove" on one saved property.
- What I did: pressed "Saved - Remove" on the Eden Prairie house.
- What I saw (heading, button, list, or error text): it disappeared and only the wooded lot was left. After a reload it was still gone. The "Removing..." label in between was not noted.
- Result: worked

### Script step: 7. Second investor cannot see the first shortlist

- What the script told me to do: sign out, sign in as Investor B, and open Saved.
- What I did: signed out, signed in as investor-b, and opened `/saved`, `/dashboard/listings` and `/search`. At that point investor-a had the wooded lot saved.
- What I saw (heading, button, list, or error text): the header showed investor-b's account. `/saved` said "You have not saved any properties yet." `/dashboard/listings` said "No properties yet" with an "Add listing" button. Searching the same phrase showed "No close matches" and said search only covers your own listings that have been prepared for search.
- Result: worked

### Signed-out visit to /saved

- What I did: opened `/saved` before signing in. Whether this was a private window was not noted.
- Where I landed: `/login`
- What I saw: the redirect to the login page. The page text was not recorded.
- Result: worked

## Mismatches with the script

No script step failed. Things that differed from the plan or looked off:

- The Eden Prairie house's More like this list showed the Pine Lake A-frame, the wooded lot and the farmland. A cul-de-sac family home matching a hunting lot and a lake cabin looked like a weak match, and the wooded lot was already in the saved list. The results were the same on the Vercel app and on localhost. The script says the suggestions are similar listings, and does not promise how close they are.
- Investor B has no listings, so B's Listings page was empty and B's search found nothing. B therefore did not save anything, and only the "open Saved" part of script step 7 was exercised.
- The "Saving..." and "Removing..." labels between button states were not observed in the notes.
- The sign-in and Listings pages say "sponsor", while the script and the rest of the app say "investor".
- Starting state was not clean at first: the wooded lot from an earlier Vercel run was already saved and was removed before step 2.

## Privacy note

- Second test account available: yes
- What I tried: signed in as investor-b while investor-a had the wooded lot saved, and opened `/saved`.
- What I saw: investor-b saw an empty shortlist and did not see investor-a's wooded lot. This was seen in the browser only, one time, with a single saved property on the other account.
- This is one browser check of one pair of accounts. It does not test a forged request or editing a row. Those were covered by the database test in `docs/saved-properties/data-model.md`, not here.

## What I will tell the sponsor

On the local copy of the app, one test investor could save properties from a card and from search, see them on the Saved page with a More like this list, and remove one. A signed-out visit to Saved went to the login page. A second test investor saw an empty Saved list while the first still had a property saved. The More like this suggestions for one property looked loosely related, and the wooded lot appeared in a list next to a house it is already saved alongside. This was one run on one computer. It says nothing about the Production site.

## Honesty check

The results above come only from the notes sent back from the browser session. Sentences I could not tie to a note are marked not noted or not observed. The clicks were not done by me. No password, API key, or .env value is in this file, and no email address is in it.

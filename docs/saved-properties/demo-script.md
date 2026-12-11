# Saved Properties sponsor demo script

Audience: a sponsor who does not write code.
Branch: feature/saved-properties
This file is the talk track only. It is not the rehearsal notes and not a pull request.

## Who this is for

We will click through the private Saved list in the app you already have. We will not tour code. Every click below is something you can do with a mouse, and every word in quotes is a label the app shows.

## What not to claim

Say these limits out loud if the sponsor asks "is this a new site?"

- This is not a new website and not a new hosting project. It is the same PREIshare app.
- We did not add a second embedding column, and we did not add a new similarity function. More like this reuses the search this app already had.
- This script is not proof the change is merged, and it is not proof it is on the public Production URL.
- We will not show passwords, keys, or .env values.
- Hiding the Save button is not what keeps the list private. The database keeps each investor's rows separate.

## People in the demo

- Investor A: the test account that saves properties. No password is written here.
- Investor B: a different test account that already exists. It is used only to show B cannot see A's shortlist. No new database is created for the demo.

## Before you start

- Save two properties if you can, so removing one does not empty the page before More like this is shown. If you only have one, open More like this before you remove it, and say why you changed the order.
- The Save button starts out saying "Save" even for a property that is already saved. Clicking it still works. Do not treat that as a bug in front of the sponsor. Say it is a known small gap.

## Click map

Every beat appears in this table. Every path is a file that already exists.

| Beat | What you click | Words on screen | File this click maps to | Why this shows the list is private |
| --- | --- | --- | --- | --- |
| Sign in as Investor A | The existing sign-in form, then the "Sign in" button | Page heading "Sponsor sign in" | `src/routes/login.tsx` (and `src/routes/saved.tsx` sends a visitor who is not signed in to this same login page) | The shortlist is not a public page |
| Save from a property card | The save button on a card on the Listings page | "Save", then "Saving...", then "Saved - Remove" | `src/components/listings/ListingCard.tsx` and `src/components/listings/SavePropertyButton.tsx` | The save belongs to this signed-in account, not a shared company list |
| Same control on search | The same save button on one search result at `/search` | Page heading "Search your listings"; same button labels | `src/routes/search.tsx`, `src/components/search/SearchResults.tsx`, and `src/components/listings/SavePropertyButton.tsx` | Search shows listings. Saving one adds a private shortlist row for this account only |
| Open Saved | The nav item labelled "Saved" | Path is `/saved`; page heading "Saved properties" | `src/components/layout/navConfig.ts` and `src/routes/saved.tsx` | The page loads this account's rows. Nobody types a user id into the address |
| More like this | The "More like this" block under a saved property | Heading "More like this"; while waiting "Looking for similar listings..."; if empty "No similar listings to show yet." | `src/components/saved/MoreLikeThis.tsx` | These are similar listings, not another investor's private saves |
| Remove one | The "Saved - Remove" button on a saved property | "Saved - Remove", then "Removing..." | `src/components/listings/SavePropertyButton.tsx` and `src/routes/saved.tsx` | This account removes its own row. The listing itself stays |
| Investor B | The "Sign out" button in the dashboard header, then sign in as B and open "Saved" | B does not see A's properties. If B has nothing saved: "You have not saved any properties yet." | `src/components/dashboard/Header.tsx` and `src/routes/saved.tsx` | Same app, different account. Each shortlist stays private to the signed-in person |

## Talk track

Suggested order keeps More like this on screen before anything is removed: sign in, save, open Saved, More like this, remove one, then Investor B.

### 1. Sign in as Investor A

Say: "I am signing in as an investor, using the login page this app already has."
Click: fill in the sign-in form and press "Sign in".
You should see: the investor dashboard.
Privacy, in sponsor words: a person who is not signed in does not get this shortlist, and the Saved page sends them to the login page instead.

### 2. Save a property from a card

Say: "Here is one property. I will save it to my private list."
Click: the save button on a card on the Listings page.
You should see: the button change to "Saving...", then "Saved - Remove".
Privacy, in sponsor words: this save belongs to Investor A, not to a shared company list.

### 3. Show the same control on search results

Say: "Search works the same way. Saving a result does not make the listing private. It adds it to my own list."
Click: open `/search`, search, and press the save button on one result.
You should see: the same "Save", then "Saving...", then "Saved - Remove" labels.
Privacy, in sponsor words: only the shortlist row belongs to this account.

### 4. Open Saved

Say: "Now I open my Saved list from the menu."
Click: the nav item "Saved". The address ends in `/saved`.
You should see: the heading "Saved properties" and the properties you saved, each with its title. There is no box that asks for a user id.
Privacy, in sponsor words: this page is this account's list, and it is built from who is signed in, not from the address.

### 5. Open More like this

Say: "Under each saved property the app suggests similar listings, using the search it already had."
Click or point: the "More like this" block on a saved property.
You should see: the heading "More like this". If it is still loading, say "Looking for similar listings...". Do not invent results.
Privacy, in sponsor words: these suggestions are similar listings, not another investor's saved list, and we did not add a second embedding column.

### 6. Remove one

Say: "I am taking one off my list. The listing is not deleted for anyone else."
Click: "Saved - Remove" on one saved property.
You should see: "Removing...", and then that property leaves Investor A's list.
Privacy, in sponsor words: only this account's row changes.

### 7. Second investor cannot see the first shortlist

Say: "Same app, different signed-in person. Watch whether Investor A's list shows up."
Click: "Sign out", sign in as Investor B, then open "Saved".
You should see: Investor A's property is absent. B may have their own saves, and those are B's, not A's.
Privacy, in sponsor words: this is the proof. Hiding a button would not be enough, because the database itself gives each signed-in person only their own rows.

## Check

- Every beat maps to a path in the click map.
- No password, key, or .env value is in this file.
- I did not claim a new website, a new hosting project, a second embedding column, a new similarity function, or a finished Production deploy.
- No rehearsal results are written here. The next step records what a run actually showed.

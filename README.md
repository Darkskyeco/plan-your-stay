# Plan your stay and experiences (Dark Sky Eco Retreat)

Phone-first booking-request page for Grevillea Lodge and Banksia Lodge, Coonabarabran.

**Live copy:** https://darkskyeco.github.io/plan-your-experience/stay/

GitHub Pages is not switched on for this repository, so the live page is served as a folder of the already-published site `Darkskyeco/plan-your-experience`, at `/stay/`. The files here are the working copy. To change the live page or availability, edit (or copy into) these files in `plan-your-experience`:

- Live page: `stay/index.html`
- **Availability (the source of truth):** `stay/availability.csv`

Then commit on `plan-your-experience` `main`. That repo's GitHub Action copies `main` to `gh-pages`, which is what the site serves.

Guests pick a lodge, tap an arrival and a departure day, see a live quote (with optional Skywatching and Heritage Cave Tour), and send a booking request. The request is emailed to stay@darkskyeco.com.au. Nothing is charged online. Mark & Wendy confirm and send an EFT invoice.

## Files in this repo
- `index.html` - the whole page. **All prices and rules are in the `CONFIG` block at the top of the script.**
- `availability.csv` - nights that are NOT available. Keep this in step with `plan-your-experience/stay/availability.csv` when you edit.

## Changing prices
Open `index.html` (and the live copy at `plan-your-experience/stay/index.html`), find `CONFIG`, change the numbers (lodge rates per night, add-on prices, discount %, minimum nights, months shown), commit.

## Editing availability
`availability.csv` has three columns: `date,lodge,status`.
- `date` is a night (YYYY-MM-DD) or a range like `2027-03-07..2027-03-08` (both nights included). A guest checks out on the morning of the departure day, so list only nights actually slept.
- `lodge` is `grevillea` or `banksia`. `status` is `unavailable`.
- Any night not listed is available. Past dates (and today) are always unavailable.
- Lines starting with `#` are ignored. Please keep guest names and phone numbers out of this file: the repository is public.

## Live feed later (Update247 / iCal)
The page reads availability through one function, `loadAvailability()`. Replace its body so it resolves to `{grevillea: {"2027-01-07": true}, banksia: {...}}` and nothing else changes.

## How requests are delivered
The form posts to FormSubmit.co (`https://formsubmit.co/ajax/stay@darkskyeco.com.au`), which emails the details to stay@. The first ever submission triggers a one-time activation email to stay@: click the link in it once. If sending fails the guest sees the phone number and a pre-filled email link instead.

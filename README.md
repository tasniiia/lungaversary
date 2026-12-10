# Lungaversary — Celebrating Sheuli · Ten Years

A single-page mobile site for Sheuli's 10th transplant anniversary — her story, the run of show, the menu, organ-donor registration. Built to be opened from an NFC card.

- `index.html` — the whole page (styles and script are inline, so it loads in one request)
- `images/` — photos, pre-optimized as WebP and loaded lazily

## Deploy to Vercel (about 10 minutes)

1. **Put the folder on GitHub.** Create a new repository and upload everything in this folder (drag-and-drop works on github.com).
2. **Import it into Vercel.** On vercel.com choose **Add New → Project**, pick the repository, leave the framework as **Other**, and click **Deploy**.

Your site is now live at the `.vercel.app` address Vercel shows you. You can add a custom domain under **Settings → Domains**.

## Program the NFC card

Write the site's URL to the card as a **URL record** (any free NFC writer app, e.g. NFC Tools on iPhone or Android). Test it with a few phones before the event.


## Privacy, speed and analytics

- The site asks search engines not to list it (a `noindex` tag, a header and `robots.txt`), so it only reaches people with the link or the card.
- Fonts are hosted on the site itself (`fonts/`, under the SIL Open Font License in `fonts/OFL.txt`), so the page needs no outside requests to look right.
- Vercel Web Analytics is connected through the small script in `index.html`. Visits show up under the project's **Analytics** tab.
- **Evening mode** turns on by itself from 3:30 pm on December 19, and for any phone set to dark mode. Guests can switch with the button at the top right of the page.

## Before the event — fill these in

Search `index.html` for `[` to find them:

- `[performer]` — the live music


## Editing later

Everything is plain HTML in `index.html`. To swap a photo, add a WebP (about 640 px wide) to `images/` under a **new file name** and change the `src` (phones keep photos cached for a day, so reusing a name can show the old one). Commit to GitHub and Vercel redeploys automatically.

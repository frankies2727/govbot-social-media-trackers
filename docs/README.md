# Social Media Posts Dashboard

A dark-mode dashboard that shows every bill update this bot has posted, across
all social platforms — how many posts, which topics, which states, and when.

**Live page:** once GitHub Pages is turned on (see below), it lives at
`https://<your-username>.github.io/<your-repo>/`

## Layout

The page reads top to bottom as: a summary row of numbers, then one feed per
platform:

1. **Header** with a scratch-art hero: black "scratch paper" (in both themes) over a
   black background with rainbow words and drawings of law and government (a gavel, scales of justice, the Capitol dome, a bill, a ballot box, a column, §). Moving a mouse over it scratches
   the coat away (a finger drags), or press
   **Reveal it all**. Decorative only; the words under it are real text.
2. **Jump to** pills (pinned under the header): solid pills, one per platform, with its
   post count; the one for the section on screen is filled in the page's ink colour.
3. **Bluesky posts** (live).
4. **Meta Threads posts**, then **X posts**, then **Instagram posts** (from saved
   bill data).

The theme button (top right) switches light and dark with an ink-splash transition: the
new theme spreads out from the button like spilled ink until it fills the screen (browsers
without View Transitions, and anyone who asks for reduced motion, get an instant switch).

Each section is a short scroll box that shows 20 posts at first; **Show 20 more**
at the bottom adds the next ones, so no section scrolls on forever.

## Filtering

Every platform section, Bluesky included, has the same filter bar, which filters
only that section:

- **Search** — bill, state, keyword or post text (several words must all match).
- **Topics** — a floating frosted-glass panel to the left of the posts (a swipeable
  strip above them on phones): tick any number of topics, or "All topics". A section
  that only covers one topic (X) has no panel. On Bluesky
  each topic is its own account, so ticking topics loads those accounts' posts live.
- **State** — narrow to a single legislature.
- **Posted** — when the bot posted it: any time, last week, last 2 weeks, last 30
  days, last 3 months, or a custom from/to range.
- **Bill action** — the date of the legislative action the post is about, with the
  same choices.
- **Reset** and **⬇ CSV** (that section's filtered posts as a spreadsheet).

## Bluesky posts (live)

Pick an account on the left and its posts load **live from Bluesky's public API**
— the real headline, summary, action, the "Read the full bill" link, and an
"Open on Bluesky" link — exactly as they appear on Bluesky. There's a search box
to filter by state or bill code. This needs no repo data and always shows the
latest posts, so it only works on the published page (it makes a live internet
request).

## Meta Threads · X · Instagram posts

These platforms don't offer a public feed API, so each has its own colour-accented,
scrollable section built from the bill records the bot saves in that platform's
`bills_raw/` folder. Posts are ordered by the **day they were actually posted**
(from each file's commit date), newest first, and filtered by the same controls.

The posting scripts now save each post **exactly as it was published** — the real
headline, the "Read the full bill" link, and a link to the live post — so posts
made from now on show the same rich card as Bluesky, including an **Open on
X / Threads / Instagram** link. Posts made *before* this change fall back to the
bill title + summary + action (no post link), since that exact text wasn't saved
at the time.

## What's in here

| File | What it does |
|------|--------------|
| `index.html` | The dashboard itself. Dark mode, no external dependencies. |
| `data.json` | The numbers the dashboard shows. Rebuilt automatically. |
| `README.md` | This file. |

The data comes from `scripts/build_dashboard.py`, which reads the post history in
`account_state/` and `topics/*/…/bills_used.json` and rolls it up.

## Turning the page on (one-time, ~2 minutes)

You only do this once. No coding required.

1. Go to your repository on GitHub.
2. Click the **Settings** tab (top of the page).
3. In the left sidebar, click **Pages**.
4. Under **Build and deployment → Source**, choose **GitHub Actions**.
5. That's it. Open the **Actions** tab and wait for the **pages-dashboard** run to
   finish (green check). Your dashboard is now live at the link shown on the Pages
   settings screen.

## How it stays up to date

The `pages-dashboard` workflow rebuilds and republishes the dashboard:

- every time the bot posts new content to `main`,
- once a day as a safety net, and
- any time you click **Run workflow** on the Actions tab.

You never have to touch it after the one-time setup.

## Updating it by hand (optional)

If you ever want to refresh the numbers locally:

```bash
python scripts/build_dashboard.py   # rewrites docs/data.json
```

Then commit the change. On GitHub, the workflow does this for you.

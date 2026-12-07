# Stable Dashboard (internal)

Team dashboard for the horse photoshoot project: revenue, bookings, horses, launch plan, budget and a revenue calculator. Built for a big screen (1920×1080 TV) but works on laptops and phones.

## Files

- `index.html` – the dashboard. No build step, no libraries.
- `data.json` – everything the dashboard shows. Edit this file to update the screen.

## Put it on GitHub Pages

1. Create a new **private** repository on GitHub (for example `stable-dashboard`).
2. Upload `index.html`, `data.json` and this README (Add file › Upload files).
3. Go to **Settings › Pages**, choose *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
4. After about a minute the site is live at `https://<your-username>.github.io/stable-dashboard/`.

Note: on a free GitHub account, Pages sites are **public** even if the repo is private. Don't put customer phone numbers or private details in `data.json`. Use first names only, or upgrade to a plan with private Pages.

## Switch from demo to real data

Open `data.json` and set `"demo": false`. Then fill in:

- `bookings` – one line per session:
  `{ "date": "2027-01-18", "time": "06:30", "package": "Signature", "price": 45, "customer": "Dara", "horse": "Horse 1", "status": "confirmed" }`
  Status is `confirmed`, `completed` or `cancelled`. Revenue counts `completed` sessions.
- `monthly` – past months' totals: `{ "month": "2027-01", "revenue": 1650 }`
- `horses` – status (`available`, `resting`, `sick`, `planned`), `hoursToday`, `nextVet`, and `video` (see below).
- `budget` – update `spent` as you buy things.
- `tasks` – status `todo`, `doing` or `done`.

When you save `data.json` on GitHub, the site updates in about a minute, and the screen reloads the data every 60 seconds (`refreshSeconds`).

## Add the horse videos

Put a short looping clip (for example from Google Flow) in the repo, such as `horse1.mp4`, and set `"video": "horse1.mp4"` on that horse. Keep each clip under about 5 MB, silent, 5–10 seconds.

## On the TV

Open the link in the TV's browser (or a laptop/Chromecast connected to it) and press **Full screen** (or F11).

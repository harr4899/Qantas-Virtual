# Qantas Virtual

Static website for Qantas Virtual. The app is three plain files with no build step, no backend and no dependencies.

## Files

- `index.html` — page shell that loads the stylesheet and the app.
- `styles.css` — fonts, design tokens and the compiled Tailwind CSS.
- `app.js` — the whole app: hash router, localStorage database, public pages, training, pilot portal and admin panel.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit <http://localhost:8080>.

## Deploy on GitHub Pages

`.github/workflows/static.yml` publishes the repository root to GitHub Pages on every push to `main`.

1. Open the repository on GitHub → **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Push to `main` (or run the workflow from the **Actions** tab).

## Routes

Hash routes work on GitHub Pages and from the local file system:

`#/` home · `#/routes` · `#/book` · `#/fleet` · `#/live` · `#/events` · `#/crew` · `#/team` · `#/pilot-login` · `#/training` · `#/training/sector/:id` · `#/training/final-exam` · `#/pilot-portal` · `#/admin` · `#/hb`

## Data and sign-in

There is no server. Data lives in the browser's `localStorage` (`qv-db-v1`) and is seeded with the original live content on first load.

On `#/pilot-login`, enter any email to sign in:

- `harr4899@gmail.com` signs in as the administrator (full admin panel at `#/admin`).
- Other emails sign in as student pilots. Approve them in **Admin → Student Access**, or sign in as admin.

## Old code

The previous React/Base44 source, configuration and saved snapshots are in [`OLD/`](OLD/).

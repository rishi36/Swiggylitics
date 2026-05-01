# 🍽️ Swiggylitics

Track your Swiggy spending by importing order emails directly from Gmail. Browser-only — no backend, no database, your emails never leave your machine.

**Live demo:** https://rishi36.github.io/Swiggylitics/

## What it does

- Connects to your Gmail with read-only access (OAuth)
- Scans recent emails from `swiggy.in`
- Parses restaurant, total amount, and date out of each order email
- Lets you review and import orders into local storage
- Shows: total spent, last 7 days, this month, total orders
- Lists every order with delete option

## Architecture (1-minute version)

```
Browser  ──OAuth──▶  Google Identity Services (token only)
   │
   └──Bearer──▶  Gmail REST API  ──▶  parsed in-browser  ──▶  localStorage
```

- No backend.
- Access token lives in memory (re-auth every ~1 hour).
- Orders persist in `localStorage` keyed by Gmail message ID (so re-imports are idempotent).
- Stats are derived on every render from the orders array — no caches.

## Run it locally

OAuth requires `http://localhost`, so you need a local server.

```bash
# from the repo root
python -m http.server 8000
# then open http://localhost:8000
```

Or with Node:

```bash
npx serve -l 8000
```

## One-time Google Cloud setup

You need your own OAuth Client ID — Google requires it per-developer.

1. Go to [console.cloud.google.com](https://console.cloud.google.com/) → create a new project.
2. Enable the [**Gmail API**](https://console.cloud.google.com/apis/library/gmail.googleapis.com).
3. **OAuth consent screen** → External → fill in app name + your email.
   - Add scope: `https://www.googleapis.com/auth/gmail.readonly`
   - Add yourself as a **Test user**.
4. **Credentials** → **Create OAuth client ID** → type **Web application**.
   - Authorized JavaScript origins:
     - `http://localhost:8000` (for local dev)
     - `https://rishi36.github.io` (for the live demo, if you fork)
5. Copy the Client ID, paste it into the app on first run, click **Save** → **Connect Gmail**.

## Tech

Single-file vanilla HTML + JS. No build step, no dependencies (other than the Google JS libraries loaded from a CDN at runtime).

## Privacy

- Scope is `gmail.readonly` — the app cannot send, modify, or delete email.
- Emails are fetched, parsed, and forgotten in your browser. Only the parsed `{restaurant, amount, date}` is persisted, in your own `localStorage`.
- No analytics, no third-party tracking.

## License

MIT

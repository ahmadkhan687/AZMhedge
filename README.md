# AzM private preview

Server-side access-code protection. The code lives in `.env` and is never put in the HTML/JS.

## Setup

```bash
npm install
```

Copy `.env.example` to `.env` and set:

- `ACCESS_CODE` — the unlock code

```bash
npm start
```

Open `http://localhost:3000`

## How it works

1. Visiting `/` without a session redirects to `/login`
2. The server checks the submitted code against `ACCESS_CODE` in `.env`
3. On success, an httpOnly cookie is set
4. Only then is `index 1.html` served

Logout: `http://localhost:3000/logout`

## Social sharing

Link previews (WhatsApp, Facebook, Teams, Twitter/X) use:

- **Title:** AzM
- **Description:** AzM - Accountability · Zonal Intelligence · Operational Management
- **Image:** `https://your-domain/og-image.png`

Share this URL:

`https://azm.thehedgecollective.co.uk/`

Public (no login) routes for crawlers:

- `/login` (HTML + meta tags)
- `/og-image.png` (logo image)
- `/assets/*`

After deploy, if an old blank preview is cached, reshare in a new chat or refresh with [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).

**Required:** In Vercel → Deployment Protection, disable SSO / Vercel Authentication for Production. Your AzM access code still protects the app; SSO blocks WhatsApp/Facebook crawlers (403) so previews stay blank.

## Vercel

1. Add one Environment Variable: `ACCESS_CODE`
2. Redeploy after saving it.
3. Do not commit `.env`.
4. Turn off Deployment Protection / SSO for Production if you want public link previews.

This project uses `vercel.json` to run the Express server on Vercel.

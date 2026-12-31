# Director Assistant — Frontend

Single-page admin app for USSSA tournament directors. Static site deployed on **Cloudflare Pages**
(`director-assistant.pages.dev`). Talks to the [Unrivaled Connect backend](https://github.com/utproducts/unrivaled-connect-backend)
and Supabase directly.

## What it does
Event Central (events + in-event ops), Directors, Email (marketing calendar + campaigns),
Contacts (coach marketing base), Social Studio, SMS, Branding, Settings.

## Structure
- `index.html` — the entire app (HTML + CSS + JS in one file; vanilla JS, anon Supabase client).
- `rankings.html`, `results.html`, `submit-gc.html` — standalone public pages.
- `404.html`, `robots.txt`, `sitemap.xml` — site basics.
- `workers/usssa-poller/` — Cloudflare Worker that polls USSSA (requires `POLLER_SECRET`).
- `supabase/` — SQL helpers.

## Deploy
Push to `main`; Cloudflare Pages builds automatically. Hard-refresh to bypass the CDN cache.

## Config
Supabase URL + anon key are set inline near the top of `index.html` (`SUPABASE_URL` / `SUPABASE_ANON_KEY`),
and `API_BASE` points at the Render backend.

## Note
Login is currently disabled (`LOGIN_DISABLED`) — the app opens as admin. User auth/permissions are planned.

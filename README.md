# 2026–2027 Korea Shared Calendar

Next.js and Postgres based calendar for 2026–2027 South Korea schedules.

## Local setup

1. Copy `.env.example` to `.env.local`
2. Set `POSTGRES_URL` and `SITE_PASSWORD`
3. Install packages with `npm install`
4. Run `npm run dev`

## Deploy to Vercel

1. Push this folder to a Git repository
2. Import the repository in Vercel
3. Add a Postgres database in Vercel Storage or connect an external Postgres database
4. Set `POSTGRES_URL` and `SITE_PASSWORD` in the Vercel project environment variables
5. Deploy

The app auto-creates the `calendar_events` table on first API access.

## Password protection

Set `SITE_PASSWORD` to require a password before the calendar is shown.
The password is asked on every page load (refresh or new tab), and a login
expires automatically after 2 hours. All API routes reject requests without
a valid session token. Changing `SITE_PASSWORD` logs everyone out.
If it is not set, the API is open.

# HighPlayz Telegram WebApp

A production-ready starter for running HighPlayz as a Telegram Web App with an Express backend and PostgreSQL persistence. It is configured for Railway PostgreSQL out of the box, while still supporting local development.

## What is included

- Telegram Web App frontend using Telegram's `telegram-web-app.js` bridge.
- Verified Telegram `initData` authentication on protected API routes.
- Express API for profile sync, score writes, leaderboard reads, and health checks.
- PostgreSQL schema and migration runner.
- Railway deployment config that runs migrations before starting the app.

## Required environment variables

Copy `.env.example` to `.env` for local development or set these variables in Railway:

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string. Railway injects this when a PostgreSQL service is linked. |
| `BOT_TOKEN` | Yes in production | Telegram bot token from [@BotFather](https://t.me/BotFather). Used to verify Web App `initData`. |
| `PORT` | No | Server port. Railway sets this automatically. Defaults to `3000`. |
| `ALLOWED_ORIGINS` | Recommended | Comma-separated origins allowed to call the API. Use your Railway domain in production. |
| `PGSSLMODE` | No | Set to `disable` for local PostgreSQL instances that do not support SSL. |

## Local setup

```bash
npm install
cp .env.example .env
# edit .env with your local DATABASE_URL and BOT_TOKEN
npm run db:migrate
npm run dev
```

Open <http://localhost:3000>. Protected actions require launching the page inside Telegram so `window.Telegram.WebApp.initData` is available. In non-production mode only, if `BOT_TOKEN` is omitted, the server accepts unsafe development init data to simplify local UI testing.

## Railway PostgreSQL setup

1. Create a Railway project.
2. Add a PostgreSQL database to the project.
3. Add this repository as a Railway service.
4. Link the PostgreSQL service so `DATABASE_URL` is injected into the web service.
5. Add `BOT_TOKEN` from @BotFather.
6. Set `ALLOWED_ORIGINS` to your deployed Railway app URL, for example `https://highplayz-production.up.railway.app`.
7. Deploy. Railway will run `npm run db:migrate && npm start` from `railway.json`.

## Telegram bot setup

1. Open @BotFather and create or select your bot.
2. Set the web app domain to your deployed HTTPS Railway URL.
3. Configure a menu button or inline keyboard button that opens the same URL.
4. Launch the app from Telegram. The frontend sends `initData` in the `Authorization: tma ...` header, and the backend verifies it before touching user-specific data.

## API routes

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/health` | No | Checks web server and database connectivity. |
| `GET` | `/api/me` | Telegram WebApp | Verifies Telegram auth, upserts the Telegram user, and records a session. |
| `POST` | `/api/scores` | Telegram WebApp | Saves a non-negative integer score for the Telegram user. |
| `GET` | `/api/leaderboard` | No | Returns the top scores by user. |

## Database migrations

SQL migrations live in `db/migrations`. Run them with:

```bash
npm run db:migrate
```

The migration runner stores applied filenames in `schema_migrations`, so the deploy command can safely run on every release.

# Md. Muksud Hossain — Professional Portfolio

Next.js App Router website with a PostgreSQL-backed profile, administrator sign-in, and private career/business inquiry management.

## Local setup

Requirements: Node.js 22.18+ and a PostgreSQL database.

1. Copy `.env.example` to `.env`.
2. Set `DATABASE_URL` and `SITE_ORIGIN` in `.env`. Generate independent
   `AUTH_SECRET` and `RATE_LIMIT_SECRET` values with:

   ```powershell
   node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
   ```

3. Set a unique `ADMIN_EMAIL` and an `ADMIN_PASSWORD` of at least 14 characters.
   Never commit `.env` or send these values in chat.
4. Install dependencies and initialize the database:

   ```powershell
   npm install
   npm run db:generate
   npm run db:dev -- --name initial
   npm run db:seed
   ```

5. Start the website:

   ```powershell
   npm run dev
   ```

   Open `http://localhost:3000`. Sign in at `/admin/login`.

The administrator password is stored as a bcrypt hash. New public inquiries are validated, origin-checked, rate-limited, and stored in PostgreSQL. The admin dashboard can review inquiries, update their status, and edit the public profile headline/contact fields. Email alerts are optional and require the Resend settings in `.env`; when they are not configured, inquiries remain in the dashboard.

## Production setup

Configure PostgreSQL, `SITE_ORIGIN`, `AUTH_SECRET`, `RATE_LIMIT_SECRET`, and administrator credentials in the hosting provider’s secret manager. Run `npm run db:migrate` during deployment. Set `SITE_ORIGIN` to the final HTTPS domain before generating canonical metadata and sitemap URLs. Deploy behind a trusted reverse proxy that sets `x-real-ip` for per-client rate limiting.

Review the privacy notice and all CV facts, employer names, buyer names, metrics, and public contact details before launch. The downloadable CV intentionally omits national ID, family details, date of birth, and residential addresses.

## Current CMS scope

Profile settings and inquiry status are editable in the admin area. Employment history, education, portfolio imagery, blog publishing, CV replacement, analytics, and hosting/domain deployment still require implementation or owner/provider configuration; those controls are not represented as available yet.

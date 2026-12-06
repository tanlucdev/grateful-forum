# Grateful Forum

[![Live site](https://img.shields.io/badge/live-grateful.forum-7c5c3b?style=flat-square&logo=googlechrome&logoColor=white)](https://grateful.forum)
[![Next.js](https://img.shields.io/badge/Next.js-16.3.3-111111?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-auth%20%26%20data-3ecf8e?style=flat-square&logo=supabase&logoColor=111111)](https://supabase.com/)
[![Cloudflare R2](https://img.shields.io/badge/Cloudflare-R2-f38020?style=flat-square&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/r2/)

A mobile-first gratitude community for daily writing, thoughtful sharing, and private journaling. Run it locally with the [Quick start](#quick-start).

**Verified features**

- Public, anonymous, and private entries with photo and handwriting support
- Authenticated profiles, reactions, saved posts, calendar history, and rewards
- Moderation and reporting flows for shared entries
- Vietnamese and English routes (`vi` / `en`)

Built with Next.js App Router, React, TypeScript, Tailwind CSS, Supabase, and Cloudflare R2.

## Links

- [Repository](https://github.com/tanlucdev/grateful-forum)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Scripts](#scripts)

## Quick start

Requirements: Node.js 20+ and npm. A Supabase project is required for authenticated development; R2 is required to upload media.

```bash
npm install
cp .env.example .env.local
# Fill the values below, then:
npm run dev
```

Open [http://localhost:3000/vi](http://localhost:3000/vi) or [http://localhost:3000/en](http://localhost:3000/en). Local `.env` files do not configure Preview or Production; set the same values in each deployment environment and restart or redeploy after changes.

## Configuration

Copy `.env.example`. Keep server secrets out of `NEXT_PUBLIC_*` variables and never commit `.env.local`.

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase browser key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only key for the media migration; never expose it to the browser |
| `NEXT_PUBLIC_SITE_URL` | Canonical site origin for share images; Vercel’s production domain is used when omitted |
| `R2_ENDPOINT` | Cloudflare R2 S3 endpoint, including a jurisdiction suffix when applicable |
| `R2_ACCESS_KEY_ID` | R2 Account API token access key |
| `R2_SECRET_ACCESS_KEY` | R2 Account API token secret |
| `R2_BUCKET_NAME` | R2 bucket name |
| `R2_PUBLIC_URL` | HTTPS bucket Custom Domain (or `r2.dev` during development only) |

## Cloudflare R2 media

New photo uploads and public/anonymous handwriting previews use R2’s S3-compatible API through the authenticated Next.js server. No Worker, bucket CORS rule, or database migration is required. Existing Cloudinary URLs remain readable until migrated.

1. Create an R2 bucket with the default jurisdiction, or use its matching endpoint.
2. In **Manage API Tokens**, create an Account API token with **Object Read & Write**, scoped to this bucket. Save its Access Key ID and Secret Access Key; these are S3 credentials, not a Cloudflare bearer token.
3. Under **Bucket → Settings → Custom Domains**, connect a media domain such as `media.example.com` and wait for **Active**. Public objects are then reachable without login. Keep private files outside this bucket. The `r2.dev` Public Development URL is rate-limited and for development only.
4. Set the five `R2_*` variables and redeploy.

Uploads retain the 5 MB limit and supported image types. Object names use generated UUIDs and MIME-derived extensions. Uploads time out after 20 seconds. `media_unavailable` (503) means missing or invalid R2 configuration; `media_upload_failed` (502) means storage or network failure. Private handwritten entries do not upload previews; failed public saves retain writing on the device.

After deployment, save a public handwritten entry and a photo entry. Confirm both URLs use the media domain and load without login. Confirm private handwriting saves without uploading a preview. `next/image` optimizes R2 images at quality 75; the configured HTTPS `R2_PUBLIC_URL` and `res.cloudinary.com` are the allowed optimized origins. R2 objects remain original bytes.

### Migrate existing Cloudinary media

Set all five R2 variables plus `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`. Run from the repository root; the service role key is server-only.

```bash
# Read-only inventory
npm run migrate:media

# Copy, verify SHA-256, then update stored URLs
npm run migrate:media -- --apply
```

The migration handles `entries.image_url` and `entries.handwriting_preview_url` containing `https://res.cloudinary.com/`, including hidden/deleted entries. It uses keyset pages, copies each shared URL once per run, verifies the public R2 download, and updates only when the old URL is unchanged. External hosts and private handwriting data are untouched. A failed run leaves source URLs intact; reruns process remaining references. An upload can leave an unused R2 object when verification or the database update fails.

Rerun the inventory until there are zero Cloudinary references, then check old photo and handwritten entries in the deployed app before retiring Cloudinary assets. Unreferenced Cloudinary files are not migrated.

## Supabase and Google sign-in

Database migrations live in [`supabase/migrations`](supabase/migrations). Apply them with your Supabase workflow before deploying schema-dependent code:

```bash
supabase db push
```

Grant admin access by inserting a user ID into `public.admin_roles`.

To enable Google OAuth:

1. Create a **Web application** OAuth client in Google Cloud. Configure the consent screen and test users while the app is in testing.
2. Add the callback shown in **Supabase → Authentication → Sign In / Providers → Google** to Google’s authorized redirect URIs (usually `https://<project-ref>.supabase.co/auth/v1/callback`).
3. Enable Google in Supabase and store the client ID and secret there. Never expose the secret in `NEXT_PUBLIC_*`.
4. In **Supabase → Authentication → URL Configuration**, set the production Site URL and allow `http://localhost:3000/auth/callback` plus `https://<your-domain>/auth/callback`. Add preview callbacks only for trusted deployments.
5. Test `/vi/auth` and `/en/auth`: consent, return-page routing, reload session, guest-data migration, cancellation, and provider-disabled errors.

The app uses Supabase PKCE callbacks and existing environment variables; no extra package or migration is needed.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript without emitting files |
| `npm run test:logic` | Run deterministic logic, auth, navigation, catalog, and data tests |
| `npm run build` | Create a production build |
| `npm run migrate:media` | Inventory Cloudinary references |
| `npm run migrate:media -- --apply` | Copy and update Cloudinary references in R2 |

## Deployment and verification

Deploy the Next.js app to Vercel or another Node-compatible host. Configure every environment variable separately for Preview and Production. Apply Supabase migrations first, then deploy the app. Set `NEXT_PUBLIC_SITE_URL` to the public origin when it differs from the host default, and add that origin to Supabase Auth URL allowlists.

Before handoff, run:

```bash
npm run test:logic
npm run typecheck
npm run lint
npm run build
```

For a production smoke check, verify both locales, Google sign-in and sign-out, guest preview, authenticated writing, public/anonymous/private visibility, photo and handwriting uploads, profile/calendar/rewards pages, moderation/report flows, and a reload after session changes. Check R2 URLs without login and confirm private entries do not expose media.

## Contributing

1. Create a focused branch using an allowed prefix (`feature/`, `bugfix/`, `docs/`, `refactor/`, `test/`, `chore/`, or `hotfix/`).
2. Keep changes small and preserve the `vi`/`en` message catalog parity for UI copy.
3. Update migrations and documentation when behavior or configuration changes.
4. Run the four validation commands above before opening a pull request.
5. Include the user-facing behavior, migration/configuration requirements, and validation results in the PR description.

Do not commit credentials, service-role keys, R2 secrets, or temporary test fixtures.

## Project map

- `app/[locale]` — localized pages for feed, writing, profiles, calendar, rewards, auth, and moderation
- `lib/` — Supabase access, auth, entry/feed/profile services, media, moderation, and domain logic
- `messages/` — Vietnamese and English catalogs
- `supabase/migrations/` — database schema and policy changes
- `tests/` — executable logic and navigation checks
- `docs/` — API and operational notes

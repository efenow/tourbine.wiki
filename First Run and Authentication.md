# First Run and Authentication

## Setup page

When the database has no users, `/dashboard/setup` renders the system-admin setup form. The setup route redirects to login after a user exists.

The setup handler requires:

- A trimmed username with at least 3 characters.
- A password with at least 8 characters.
- Matching password and confirmation fields.

The new account is stored with role `system_admin`. The handler also places the new user ID and session version in the session before redirecting to `/dashboard`.

## Login

`GET /dashboard/login` redirects to setup when no user exists. It redirects an already authenticated user to `/dashboard`.

`POST /dashboard/login` trims the username, loads the user by username, and compares the submitted password with the stored bcrypt hash. A successful login regenerates the session, stores the user ID and session version, and redirects to the saved return URL or `/dashboard`.

Failed login attempts render `Incorrect username or password.`

The login route has a dedicated rate limiter: 10 attempts per 15 minutes, with successful requests skipped.

## Logout

`POST /dashboard/logout` destroys the session and redirects to `/dashboard/login`.

## Session behavior

`server.js` uses `express-session` with:

- `httpOnly: true`
- `sameSite: 'strict'`
- `secure: NODE_ENV === 'production'`
- `maxAge: 24 * 60 * 60 * 1000`

The session secret is generated with 48 random bytes on first use and stored in the SQLite `settings` table under `session_secret`.

## Authentication middleware

`attachUser` loads the current user from the session and clears the session user ID when the stored session version no longer matches.

`requireAuth` redirects unconfigured instances to setup, redirects unauthenticated requests to login, and saves `req.originalUrl` as `returnTo`.

`requireRole` returns a rendered 401 page when no authenticated user is present and a rendered 403 page when the user role is not allowed.

## CSRF

Dashboard requests under `/dashboard` receive a 64-character hexadecimal session token. Unsafe methods (`POST`, `PUT`, `PATCH`, and `DELETE`) must send the token in the `_csrf` body field or `x-csrf-token` header.

Validation uses `crypto.timingSafeEqual` after checking both token formats.

Multipart routes validate CSRF after Multer has parsed the upload. Invalid multipart requests remove a newly stored file before rendering a 403 response.

## Source evidence

- `src/routes/dashboard.js`, setup and login handlers
- `src/auth.js`
- `src/csrf.js`
- `server.js`

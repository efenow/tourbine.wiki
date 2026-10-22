# Testing and Architecture

## Runtime structure

`server.js` creates the Express application, configures middleware, mounts routers, and starts the listener when executed directly. It exports the app for tests.

The main modules are:

- `src/db.js`: SQLite connection, schema, and migrations.
- `src/auth.js`: user loading and authorization middleware.
- `src/csrf.js`: CSRF token validation.
- `src/rate-limit.js`: public rate limiter.
- `src/upload.js`: Multer storage, allowlist, and signature checks.
- `src/tour-data.js`: shared public/API tour and scene construction.
- `src/routes/index.js`: public tour list.
- `src/routes/tours.js`: public viewer routes and view recording.
- `src/routes/api.js`: JSON endpoints.
- `src/routes/dashboard.js`: authenticated dashboard and mutations.

## Templates and assets

EJS templates are under `views/`. Shared navigation and footer markup are in `views/partials/`. Stylesheets are under `public/css/`.

The public viewer loads Pannellum CSS and JavaScript from jsDelivr at version 2.5.6.

## Test command

`package.json` defines:

```bash
npm test
```

The command runs Jest in-band with `--forceExit`. Tests are in `tests/app.test.js` and use Supertest.

## Test coverage areas visible in the test file

The test suite exercises first-run setup, login, dashboard access, Cloudflared settings, tours, rooms, media, authentication, and other HTTP behavior. The exact assertions in `tests/app.test.js` are the source of truth.

## Source evidence

- `server.js`
- `package.json`
- `tests/app.test.js`
- `views/`
- `public/`

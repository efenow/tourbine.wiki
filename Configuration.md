# Configuration

Tourbine reads configuration from environment variables in `server.js`, `src/db.js`, `src/upload.js`, and `src/routes/dashboard.js`.

## `PORT`

`server.js` uses `process.env.PORT` and falls back to `3000`:

```text
PORT=3000
```

The application prints the selected local URL when it starts.

## `NODE_ENV`

The session cookie is marked `secure` when `NODE_ENV` equals `production`. The Docker Compose file sets:

```text
NODE_ENV=production
```

The local development path in `README.md` does not set this variable.

## `DB_PATH`

`src/db.js` opens the SQLite database at `DB_PATH`. Its fallback is `data/tourbine.db` relative to the application directory.

## `UPLOADS_DIR`

`src/db.js` and `src/upload.js` use `UPLOADS_DIR` for uploaded media. The fallback is `public/uploads`.

## `TRUST_PROXY`

`server.js` enables Express `trust proxy` only when `TRUST_PROXY` equals `1`:

```text
TRUST_PROXY=1
```

The README says to set this only when a trusted reverse proxy is the only path to the app. The Docker Compose file sets it to `0`.

## Cloudflared settings

Cloudflared values are stored in the SQLite `settings` table rather than environment variables. See [[Cloudflared Settings]].

## Docker defaults

The Compose file sets `PORT=3000`, `NODE_ENV=production`, and `TRUST_PROXY=0`. It publishes `127.0.0.1:3000:3000`, stores database files in `tourbine_data`, and stores uploads in `tourbine_uploads`.

## Source evidence

- `server.js`
- `src/db.js`
- `src/upload.js`
- `src/routes/dashboard.js`
- `docker-compose.yml`
- `README.md`

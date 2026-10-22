# Storage and Operations

## Database location

The default SQLite database is `data/tourbine.db`. `DB_PATH` can override it.

SQLite WAL files can appear beside the database because startup enables `journal_mode = WAL`.

## Upload location

The default upload directory is `public/uploads`. `UPLOADS_DIR` can override it.

## Docker volumes

The Compose file defines:

- `tourbine_data` mounted at `/app/data`.
- `tourbine_uploads` mounted at `/app/public/uploads`.

The Compose service binds host loopback `127.0.0.1:3000` to container port `3000`, uses a 512 MB memory limit, a read-only root filesystem, a `/tmp` tmpfs, drops all capabilities, and enables `no-new-privileges`.

## Container user

The Dockerfile creates a `tourbine` user and runs the application as that user.

## Start and stop

The repository documents:

```bash
docker compose up -d --build
```

The Compose service uses `restart: unless-stopped`.

## Backups

The source code contains no backup command. A backup must include the SQLite data volume or database path and the upload volume or upload directory. This statement follows the paths declared by `docker-compose.yml` and `src/db.js`; it is not an application-provided backup feature.

## Source evidence

- `docker-compose.yml`
- `Dockerfile`
- `src/db.js`
- `src/upload.js`
- `README.md`

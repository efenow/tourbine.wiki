# Cloudflared Settings

The administrator-only Cloudflared page is available at `/dashboard/cloudflared`.

## Stored fields

The page reads and writes these SQLite settings:

- `cloudflared_tunnel_name`, default `tourbine`.
- `cloudflared_tunnel_uuid`, default empty.
- `cloudflared_credentials_file`, default empty.
- `cloudflared_hostname`, default empty.
- `cloudflared_service_url`, default `http://localhost:3000`.

## Validation

The POST handler trims the fields, supplies defaults for tunnel name and service URL, and rejects the submission when any field exceeds its configured length:

- Tunnel name: 120 characters.
- Tunnel UUID: 200 characters.
- Credentials file: 400 characters.
- Hostname: 255 characters.
- Service URL: 255 characters.

The handler saves values with an upsert into the `settings` table and renders a saved state. It does not execute `cloudflared`, create a tunnel, or verify the credentials file.

## Example configuration file

The repository includes `cloudflared-config.example.yml`. The dashboard settings are separate from this example file.

## Screenshot

![Cloudflared settings](wiki-screenshots/cloudflared.png)

## Source evidence

- `src/routes/dashboard.js`, `getCloudflaredConfig()` and Cloudflared routes
- `views/dashboard/cloudflared.ejs`
- `cloudflared-config.example.yml`

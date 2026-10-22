# Screenshots

These screenshots were captured from a local Tourbine instance at `http://localhost:3000` after creating a temporary documentation tour with two uploaded 360-image rooms, one room-to-room hotspot, and one info point.

The screenshots show implemented UI states. They are not product mockups.

## Public pages

![Public tour list](wiki-screenshots/public-tour-list.png)

![Tour viewer](wiki-screenshots/tour-viewer.png)

![Embed viewer](wiki-screenshots/tour-embed.png)

## Dashboard pages

![Dashboard](wiki-screenshots/dashboard.png)

![Rooms](wiki-screenshots/rooms.png)

![Room editor](wiki-screenshots/room-editor.png)

![Analytics](wiki-screenshots/analytics.png)

![Users](wiki-screenshots/users.png)

![Cloudflared settings](wiki-screenshots/cloudflared.png)

![Import form](wiki-screenshots/import.png)

## Reproduction data

The temporary local data used:

- Tour name: `Documentation Demo Tour`.
- Room names: `Room One` and `Room Two`.
- Media: two local 360-image uploads supplied for this documentation session.
- Room hotspot: `Room One` to `Room Two` at pitch `0`, yaw `45`.
- Info point: title `Demo info point`, description `Documentation screenshot content.`, pitch `10`, yaw `-20`.

The feature behavior shown in these screenshots is implemented by the dashboard routes, room form, tour viewer, and database schema.

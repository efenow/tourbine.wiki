# Data Model and Migrations

Tourbine uses `better-sqlite3` and initializes the database in `src/db.js`.

## Tables

The initial schema creates:

- `settings`
- `tours`
- `rooms`
- `hotspots`
- `info_points`
- `users`
- `tour_views`

Foreign keys connect rooms to tours, hotspots to source and target rooms, info points to rooms, and views to tours and optional rooms.

## Room fields

Rooms store names and slugs, image and media paths, media kind, external media URL, initial pitch/yaw, default HFOV, default flag, sort order, auto-rotate flag, and auto-rotate speed.

## Migrations

Startup migrations add missing columns for room ordering, tour covers, media fields, auto-rotation, hotspot URLs and external flags, default HFOV, and user session versions.

Legacy `hotspots.to_room_id` nullability is repaired by creating a replacement table, copying rows, dropping the old table, and renaming the replacement.

Role migration changes legacy `editor` and `viewer` roles to `user`. If no system admin exists, the oldest admin is promoted. Extra system admins are changed to admins.

Existing rooms with zero sort order are backfilled with their IDs. Existing rooms with a null media path receive their legacy image path.

## Session secret

The application creates a random session secret once and stores it in `settings`. Later starts reuse the stored value.

## Source evidence

- `src/db.js`
- `src/routes/dashboard.js`
- `src/auth.js`

# Dashboard

The authenticated dashboard is available at `/dashboard`.

## Summary cards

The dashboard calculates and displays:

- Number of tours.
- Number of rooms.
- Number of recorded views.
- Number of users for administrators.

The tour query includes each tour's room count and orders tours by `created_at DESC`.

## Dashboard actions

The page links to:

- Analytics.
- Users, for administrators.
- Cloudflared settings, for administrators.
- Tour import, for editors.
- New tour, for editors.

Each tour row links to its public slug, edit page, room page, and view page. Editors also receive duplicate and delete controls.

## Public tour list

The root route `/` uses the same `listTours()` helper as the JSON tour list. The public page displays the tour name, optional description, room count, and a cover image when one exists. The cover fallback is implemented in `src/tour-data.js`.

Authenticated editors see a New Tour button and an Edit button for each tour.

## Screenshots

![Dashboard](wiki-screenshots/dashboard.png)

![Public tour list](wiki-screenshots/public-tour-list.png)

## Source evidence

- `src/routes/dashboard.js`, `/dashboard` handler
- `src/routes/index.js`
- `src/tour-data.js`, `listTours()`
- `views/dashboard/index.ejs`
- `views/index.ejs`

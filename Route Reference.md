# Route Reference

## Public routes

| Method | Route | Behavior |
|---|---|---|
| GET | `/` | Render public tour list |
| GET | `/tour/:tourSlug` | Render normal viewer and record a view |
| GET | `/tour/:tourSlug/embed` | Render embed viewer and record an embed view |
| GET | `/api/tours` | Return all tours as JSON |
| GET | `/api/tours/:slug` | Return one tour's JSON scene data |

## Authentication routes

| Method | Route | Behavior |
|---|---|---|
| GET | `/dashboard/setup` | Render setup or redirect to login |
| POST | `/dashboard/setup` | Create the system admin |
| GET | `/dashboard/login` | Render login or redirect |
| POST | `/dashboard/login` | Authenticate and create a session |
| POST | `/dashboard/logout` | Destroy the session |

## Dashboard routes

The dashboard router defines routes for the dashboard, analytics, Cloudflared settings, users, tours, rooms, hotspots, info points, import, export, duplication, deletion, default-room selection, and room ordering.

The authoritative list is the route declarations in `src/routes/dashboard.js`. All mutation routes use `requireAdmin`; room listing itself is authenticated but not administrator-only.

## Method override

`server.js` enables `method-override`, allowing HTML forms to submit POST requests with `_method=PUT` or `_method=DELETE` for update and delete endpoints.

## Source evidence

- `server.js`
- `src/routes/index.js`
- `src/routes/tours.js`
- `src/routes/api.js`
- `src/routes/dashboard.js`

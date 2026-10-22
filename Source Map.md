# Source Map

This map connects wiki topics to the files that implement them.

| Topic | Source files |
|---|---|
| Server and middleware | `server.js` |
| Database schema and migrations | `src/db.js` |
| Authentication and roles | `src/auth.js`, `src/routes/dashboard.js` |
| CSRF | `src/csrf.js`, `server.js` |
| Rate limiting | `src/rate-limit.js`, `src/routes/dashboard.js` |
| Uploads | `src/upload.js`, `src/routes/dashboard.js` |
| Public tour list | `src/routes/index.js`, `src/tour-data.js`, `views/index.ejs` |
| Public viewer | `src/routes/tours.js`, `src/tour-data.js`, `views/tour.ejs` |
| JSON API | `src/routes/api.js` |
| Dashboard | `src/routes/dashboard.js`, `views/dashboard/` |
| Tours | `src/routes/dashboard.js`, `views/dashboard/tour-form.ejs` |
| Rooms | `src/routes/dashboard.js`, `views/dashboard/rooms.ejs`, `views/dashboard/room-form.ejs` |
| Analytics | `src/routes/tours.js`, `src/routes/dashboard.js`, `views/dashboard/analytics.ejs` |
| Import/export | `src/routes/dashboard.js`, `views/dashboard/tour-import.ejs` |
| Cloudflared settings | `src/routes/dashboard.js`, `views/dashboard/cloudflared.ejs` |
| Password reset | `reset-password.js` |
| Docker | `Dockerfile`, `docker-compose.yml` |
| Tests | `tests/app.test.js`, `package.json` |

The repository README supplies the declared runtime requirements, environment variables, local commands, Docker command, and first-run flow.

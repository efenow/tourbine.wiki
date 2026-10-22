# Roles and Permissions

Tourbine stores three role values in `src/routes/dashboard.js`:

- `system_admin`
- `admin`
- `user`

## Dashboard access

All routes after `router.use(requireAuth)` require an authenticated user. The dashboard page itself is available to authenticated users.

The dashboard template treats `admin` and `system_admin` as editors. These roles can see controls for creating, importing, editing, duplicating, deleting, and managing tours and rooms.

Regular `user` accounts can access authenticated read pages, such as the dashboard and room list, but do not receive editor controls in the templates. The route-level mutation handlers also use `requireAdmin`.

## Admin routes

`requireAdmin` allows `system_admin` and `admin`:

- Cloudflared settings
- User management
- Tour creation, editing, importing, duplication, export, and deletion
- Room creation, editing, ordering, default selection, and deletion
- Hotspot and info-point changes

## System-admin-only actions

The code uses `canGrantAdmin`, which returns true only for `system_admin`, for actions involving other administrators:

- Assigning the `admin` role.
- Promoting a user to `admin`.
- Resetting another admin's password.
- Deleting an admin account.

The `system_admin` role cannot be selected when creating or changing another user's role. A system-admin account cannot have its role changed through the role endpoint.

Users cannot delete their own currently logged-in account.

## Password changes

An admin can reset their own password or a regular user's password. Resetting another admin or the system admin is reserved for the system admin. Password updates increment `session_version`, which invalidates sessions using the old version.

## Source evidence

- `src/auth.js`
- `src/routes/dashboard.js`, constants and user routes
- `views/dashboard/index.ejs`
- `views/dashboard/rooms.ejs`
- `views/dashboard/users.ejs`

# Rooms

Rooms belong to a tour and are ordered by `sort_order ASC, created_at ASC`.

## Create and edit

Room forms accept:

- Name.
- Media type.
- Local media upload, external video URL, or iframe URL depending on type.
- Initial pitch.
- Initial yaw.
- Default HFOV.
- Auto-rotate flag.
- Auto-rotate speed.
- Default-room flag.

When the first room is created, the server makes it default even if the checkbox is not selected. Selecting a room as default clears the flag from other rooms in the same tour.

## Room ordering

The room list displays move-up and move-down controls. Each action swaps the selected room's `sort_order` with its adjacent room.

## Default room selection

The explicit set-default endpoint clears all default flags for the tour and sets the selected room. Deleting a default room selects the first remaining room ordered by `sort_order` and `created_at`.

## Room media state

The room list shows a thumbnail for image media, a film icon for local video, provider icons for YouTube and Vimeo, and a no-media state when no usable media exists.

## Room editor screenshot

![Room editor](wiki-screenshots/room-editor.png)

## Room list screenshot

![Room list](wiki-screenshots/rooms.png)

## Source evidence

- `src/routes/dashboard.js`, room routes
- `src/tour-data.js`, room ordering and default-room selection
- `views/dashboard/room-form.ejs`
- `views/dashboard/rooms.ejs`

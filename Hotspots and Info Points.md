# Hotspots and Info Points

## Room-to-room hotspots

A room-to-room hotspot stores a source room, target room, pitch, yaw, label text, and `is_external=0`. The target room must belong to the same tour and cannot equal the source room.

For 360 scenes, renderable target rooms become Pannellum `scene` hotspots. Clicking one changes the active scene.

## External-link hotspots

An external hotspot stores a validated HTTP or HTTPS URL, a null target-room ID, pitch, yaw, label text, and `is_external=1`.

For 360 scenes, external hotspots become `info` hotspots with a URL. The client opens the URL in a new tab with `noopener,noreferrer`.

## Position picker

The room editor provides a Pannellum-based position picker for hotspot coordinates and a separate picker for 360 info-point coordinates. The selected values populate the form fields before submission.

## Info points

Info points can store:

- 360 pitch and yaw.
- Still-image x and y percentages.
- Title.
- Description text.

At least a title or description is required. The server stores the point even when only one coordinate mode is used.

For 360 scenes, points with both pitch and yaw become informational hotspots. For still images, x/y percentages become clickable markers with a tooltip.

## Editing and deletion

Hotspots and info points have update and delete endpoints. Update validation keeps room targets within the same tour and prevents a room from linking to itself.

## Source evidence

- `src/routes/dashboard.js`, hotspot and info-point handlers
- `src/tour-data.js`, scene hotspot construction
- `views/dashboard/room-form.ejs`
- `views/tour.ejs`

# Panorama Viewer

Public tours are available at `/tour/:tourSlug`. Embedded tours use `/tour/:tourSlug/embed`.

## 360 images

360-image rooms are rendered with Pannellum 2.5.6. `src/tour-data.js` creates an equirectangular scene with the room panorama, initial pitch, initial yaw, and hotspot list.

The viewer loads the selected room and marks its room card active. A default room with renderable media is selected first; otherwise the first room with renderable media is used.

## Still images

Still-image rooms use a flat viewer with an image element. Info points can be positioned using `x_percent` and `y_percent` values, clamped to 0–100 in the client.

## Local video

Local-video rooms use an HTML video element with controls, autoplay, and a loop attribute set by the viewer code.

## YouTube, Vimeo, and iframe rooms

YouTube and Vimeo rooms use iframe elements with `allowfullscreen` and provider URLs normalized by the server. Generic embed rooms use an iframe with the stored HTTP or HTTPS URL.

## Viewer controls

The viewer includes controls for:

- Collapsing the room filmstrip.
- Auto-rotation.
- Zooming in and out.
- Fullscreen.
- Copying the public tour link outside embed mode.
- Opening dashboard room management for authenticated non-embed viewers.

The viewer also shows the current room name and room cards. Rooms without media appear as unavailable cards.

## Embed mode

Embed mode removes the public back bar, share button, and dashboard-management link. The route still renders the viewer and records an analytics view with `isEmbed=true`.

## Screenshots

![Public panorama viewer](wiki-screenshots/tour-viewer.png)

![Embedded viewer](wiki-screenshots/tour-embed.png)

## Source evidence

- `src/routes/tours.js`
- `src/tour-data.js`
- `views/tour.ejs`

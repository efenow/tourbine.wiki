# Viewer Controls

The viewer client code in `views/tour.ejs` wires the following controls:

## Room strip

The collapse button toggles the `strip-hidden` class on the bottom UI. Each room card calls `loadRoom()` with its `room-<id>` scene key.

## Auto-rotate

The auto-rotate button toggles Pannellum's auto-rotate state. The configured room speed is read from `auto_rotate_speed`, with a fallback of `1.0` degrees per second.

## Zoom

Zoom-in decreases the current Pannellum HFOV by 10. Zoom-out increases it by 10. These controls are only meaningful while a Pannellum 360 viewer exists.

## Fullscreen

The fullscreen button calls the browser fullscreen API on the document element. A `fullscreenchange` handler changes the icon state.

## Share

The share button exists outside embed mode. It copies `window.location.href` with `navigator.clipboard.writeText`. If the clipboard operation fails, it uses a temporary textarea and `document.execCommand('copy')` fallback.

## Dashboard link

The viewer shows a dashboard room-management link only when the request is not embed mode and the server passes `isAuthenticated` from the session.

## Source evidence

- `views/tour.ejs`, toolbar markup and client script
- `src/routes/tours.js`, `embedMode` and `isAuthenticated` values

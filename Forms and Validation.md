# Forms and Validation

## Tour forms

Tour names are required. Cover images are limited to JPEG, PNG, and WebP by the upload MIME allowlist and byte-signature check.

## Room forms

Room names are required. The selected media kind controls whether the handler expects a local file, YouTube/Vimeo URL, or generic HTTP/HTTPS embed URL.

Pitch and yaw are parsed as numbers with a zero fallback. Auto-rotate speed uses `toNumber()` and falls back to `1.0` when the value is not finite. Default HFOV also uses numeric validation and can remain null.

## Hotspot forms

Room hotspots require a target room in the same tour and reject self-links. External hotspots require a valid HTTP or HTTPS URL.

Hotspot pitch and yaw use numeric parsing with zero fallback.

## Info-point forms

An info point requires a non-empty title or text. Pitch, yaw, x percentage, and y percentage remain nullable when their corresponding form field is empty.

## User forms

Usernames require at least three characters. Passwords require at least eight characters and matching confirmation. Duplicate usernames are rejected.

## Cloudflared form

The Cloudflared form trims input, applies defaults, and enforces per-field maximum lengths. It stores values but does not execute external commands.

## Import validation

Imports validate file size, archive structure, format identifier, required tour and room arrays, record count, expanded bytes, and media signatures. The import transaction rolls database changes back on failure and removes created files.

## Source evidence

- `src/routes/dashboard.js`
- `src/upload.js`
- `src/tour-data.js`
- `src/csrf.js`

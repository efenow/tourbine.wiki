# Security Controls

This page lists controls implemented in the source. It does not claim that the application is a complete security audit.

## Authentication and authorization

Dashboard mutations use authentication and administrator role middleware. System-admin checks protect administrator role grants, administrator password resets, and administrator deletion.

## Passwords

Passwords are stored as bcrypt hashes. The setup and user-management handlers use 12 bcrypt rounds and enforce an eight-character minimum.

## CSRF

Dashboard unsafe methods require a session-bound 64-character hexadecimal token. Multipart handlers validate after Multer processing and remove newly created files when validation fails.

## Upload controls

Uploads use allowlisted MIME types, random filenames, a 100 MB limit, and byte-signature validation. Import uploads have separate archive and expanded-size limits.

## Rate limiting

Public pages and the JSON API share a 300-request-per-minute limiter. The dashboard has a 300-request-per-minute limiter. Login has a 10-attempt-per-15-minute limiter that skips successful requests.

## Response headers

`server.js` sends `X-Content-Type-Options: nosniff` and `Referrer-Policy: same-origin`.

## Viewer data escaping

Tour data embedded in the viewer script escapes `<`, `>`, `&`, U+2028, and U+2029 before insertion into the inline script.

## URL validation

External URLs and generic embed URLs accept only HTTP and HTTPS protocols. YouTube and Vimeo inputs are restricted to recognized host formats and normalized player URLs.

## Source evidence

- `server.js`
- `src/auth.js`
- `src/csrf.js`
- `src/rate-limit.js`
- `src/upload.js`
- `src/routes/dashboard.js`
- `src/routes/tours.js`
- `src/tour-data.js`

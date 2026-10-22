# Media and Uploads

## Supported upload formats

`src/upload.js` accepts these MIME types:

- `image/jpeg`
- `image/png`
- `image/webp`
- `video/mp4`
- `video/webm`
- `video/ogg`
- `video/quicktime`

The upload limit is 100 MB. Files receive a random 24-hex-character name followed by an extension derived from the MIME type.

## Signature validation

The server checks file bytes rather than trusting only the MIME type. It recognizes JPEG, PNG, WebP, OGG, WebM, MP4, and QuickTime signatures. The detected extension must match the submitted MIME type.

Invalid files are removed after upload and the request renders an error.

## Media kinds

The dashboard supports six room media kinds:

- `360_image`
- `still_image`
- `local_video`
- `youtube_video`
- `vimeo_video`
- `embed`

Images and local video use stored upload paths. YouTube and Vimeo use normalized provider URLs. Embed rooms accept an HTTP or HTTPS URL.

## YouTube and Vimeo URLs

YouTube input accepts `youtu.be`, `youtube.com`, and `m.youtube.com` forms for watch, embed, and shorts paths. The extracted video ID must be exactly 11 characters using the configured pattern. The stored URL becomes a `youtube.com/embed/<id>` URL.

Vimeo input accepts `vimeo.com` and subdomains ending in `.vimeo.com`, then extracts a numeric path ID and stores a `player.vimeo.com/video/<id>` URL.

## Embed URLs

Embed URLs must parse as HTTP or HTTPS URLs. Other protocols are rejected.

## Privacy editor

The room form includes blur and mosaic tools. It exposes brush-size and strength sliders, a reset button, and a canvas-based editor. The edited image is uploaded when the room is saved.

## Source evidence

- `src/upload.js`
- `src/routes/dashboard.js`, media normalization and room handlers
- `views/dashboard/room-form.ejs`
- `views/tour.ejs`

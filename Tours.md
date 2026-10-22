# Tours

## Create a tour

`GET /dashboard/tours/new` renders the form. `POST /dashboard/tours` accepts a tour name, description, and optional cover image.

The name is required. Tour slugs are generated with `slugify` using lowercase, strict, trimmed output. If a slug already exists, a numeric suffix is appended until it is unique.

Cover uploads use the normal media uploader. The accepted image MIME types are JPEG, PNG, and WebP, and the upload limit is 100 MB. The server validates file signatures after upload and removes invalid files.

## Edit a tour

`GET /dashboard/tours/:id/edit` loads the tour by numeric ID. `PUT /dashboard/tours/:id` updates its name, generated slug, description, and optional cover image.

An existing cover can be removed. Uploading a replacement deletes the old stored file after the new file passes validation.

## Duplicate a tour

`POST /dashboard/tours/:id/duplicate` creates a new tour named `Copy of <original name>` with a unique slug.

The duplicate copies room records, media kinds, external media URLs, initial view values, default flags, order, auto-rotate values, hotspots, and info points. It does not copy image or video files. The new tour's cover path is null.

## Delete a tour

`DELETE /dashboard/tours/:id` removes stored room media and the cover file, then deletes the tour row. SQLite foreign-key cascade behavior handles related records through the database schema.

## Import and export

Tour import and export are documented in [[Import and Export]].

## Source evidence

- `src/routes/dashboard.js`, tour handlers
- `src/tour-data.js`, `listTours()` and `buildTourData()`
- `views/dashboard/tour-form.ejs`
- `views/dashboard/index.ejs`

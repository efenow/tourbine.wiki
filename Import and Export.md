# Import and Export

## Export format

`GET /dashboard/tours/:id/export` creates a ZIP download with filename `<safe-slug>.tourbine.zip`.

The ZIP contains `tour.json` with format identifier `tourbine-tour-export-v2`. The JSON contains:

- Export timestamp.
- Tour name, description, and slug.
- Room names, slugs, media kinds, external media URLs, initial view values, auto-rotate settings, default flags, and order.
- Hotspots using source and target room slugs, coordinates, labels, external URLs, and external flags.
- Info points using room slugs, coordinates, title, and text.

Local cover media and local room media are added under `media/`. The export reads stored files from disk instead of base64-encoding them into the metadata.

The export limit is 250 MB. An oversized metadata buffer or stored media set returns HTTP 413.

## Import formats

The import handler supports:

- `tourbine-tour-export-v1` legacy JSON.
- `tourbine-tour-export-v2` ZIP exports containing `tour.json`.

ZIP imports require a root `tour.json` entry. ZIP media entries use the `media/` prefix.

## Import limits

The server limits:

- Uploaded import file: 150 MB.
- Archive entries: 500.
- Expanded import bytes: 250 MB.
- Imported records across rooms, hotspots, and info points: 5,000.

The import code also applies a 250 MB limit to individual metadata and media operations.

## Import behavior

Imports create a new tour with a unique slug. Room references are mapped from source room slugs to new room IDs. Invalid or missing local media is skipped. External YouTube, Vimeo, and iframe URLs are normalized according to their media kind.

If no imported room is marked default, the first room by sort order becomes default. Database inserts run inside one transaction. Files created before a failed import are removed in the failure handler.

## Screenshot

![Tour import form](wiki-screenshots/import.png)

## Source evidence

- `src/routes/dashboard.js`, import and export handlers
- `src/upload.js`, media signature validation
- `views/dashboard/tour-import.ejs`

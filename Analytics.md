# Analytics

## View recording

Every successful public tour page request calls `recordView`. The route records:

- Tour ID.
- Initial room ID when available.
- Whether the request used embed mode.
- User-Agent header.
- Referer header.

Analytics failures are caught so they do not block the tour view.

## Retention

The tours route attempts to delete rows older than 90 days. Pruning runs at most once per hour and only when a tour is viewed. The pruning operation is best effort.

## Dashboard values

The analytics page displays:

- All-time views.
- Views in the last 7 days.
- Views in the last 24 hours.
- Per-tour totals for the same periods.

The time windows use SQLite `datetime('now', '-7 days')` and `datetime('now', '-1 day')`.

## Embed distinction

Normal tour requests record `is_embed=0`. Embed requests record `is_embed=1`.

## Screenshot

![Analytics](wiki-screenshots/analytics.png)

## Source evidence

- `src/routes/tours.js`, `recordView()` and `pruneOldViews()`
- `src/routes/dashboard.js`, analytics query
- `views/dashboard/analytics.ejs`
- `src/db.js`, `tour_views` schema

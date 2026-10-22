# JSON API

The JSON API is mounted at `/api` and uses the public rate limiter.

## List tours

```http
GET /api/tours
```

Response shape:

```json
{
  "tours": []
}
```

The value comes from the same `listTours()` helper used by the public home page.

## Get one tour

```http
GET /api/tours/:slug
```

If the slug does not exist, the response is JSON with HTTP 404 and `{ "error": "Tour not found" }`.

For an existing tour, the response includes:

- `tour`
- `rooms`
- `hotspots`
- `scenes`
- `firstScene`

The route uses `buildTourData()`, so scene data follows the same media and hotspot normalization as the HTML viewer.

## Rate limit

The API shares the public limiter: 300 requests per 60-second window, with standard rate-limit headers enabled and legacy headers disabled.

## Source evidence

- `src/routes/api.js`
- `src/rate-limit.js`
- `src/tour-data.js`

# Rate limits

Each API key can make up to 60 requests per UTC minute across current conditions, forecasts and alerts. Clients sharing a key share its quota. When the quota is exhausted, the API returns `429 Too Many Requests` with code `RATE_LIMITED`.

## Retry after the limit resets

Read the `Retry-After` response header as a number of seconds. If the value is `12`, wait at least 12 seconds before trying again. Add a small random delay when several workers share a key so they do not all retry together. Bound the number of retries so persistent failures are visible.

## Reduce request volume

Cache recent observations and share them between requests for the same city. For forecasts, fetch several hours in one [request](../reference/forecast.md) rather than polling for each hour. Subscribe to [alert webhooks](webhooks.md) if you need changes as they happen.

This is a fictional example project showing a GitDoco site.

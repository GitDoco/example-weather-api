# Errors

When a request fails, check the HTTP status and the JSON `code`. Use the code in program logic; the human-readable `message` may change.

| HTTP status | Code | What to do |
| --- | --- | --- |
| 400 Bad Request | `INVALID_REQUEST` | Supply the required `city` or correct an invalid parameter, such as an `hours` value outside 1–48. |
| 401 Unauthorised | `UNAUTHENTICATED` | Check that your bearer token is present and that the key is active. |
| 404 Not Found | `CITY_NOT_FOUND` | Check the city name. A recognised city with no active alerts returns a successful response with an empty array. |
| 429 Too Many Requests | `RATE_LIMITED` | Wait for the number of seconds in the `Retry-After` header before retrying. |
| 503 Service Unavailable | `SERVICE_UNAVAILABLE` | Retry after a short delay, increasing it between attempts. |

For example, omitting `city` from `GET /v1/current` returns `400 Bad Request`:

```json
{
  "code": "INVALID_REQUEST",
  "message": "The city parameter is required."
}
```

Do not automatically retry a 400, 401 or 404 without correcting the request. See [Rate limits](../guides/rate-limits.md) for handling 429 responses.

This is a fictional example project showing a GitDoco site.

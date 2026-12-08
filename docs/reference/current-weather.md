# Current weather

`GET /v1/current` returns the latest observation for a city. The observation can be older than the request; use `observed_at` to tell readers how recent it is.

## Query parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `city` | Yes | City name, such as `London`. Names are case-insensitive. URL-encode spaces and other special characters. |

## Example request

```bash
curl --header 'Authorization: Bearer YOUR_API_KEY' \
  'https://weather.example/v1/current?city=London'
```

## Example response

`200 OK` returns a JSON object. Temperatures are in degrees Celsius and timestamps are in UTC.

```json
{
  "city": "London",
  "temperature_c": 12.4,
  "condition": "cloudy",
  "observed_at": "2026-12-07T12:00:00Z"
}
```

For estimates beyond the latest observation, use [Forecast](forecast.md). For missing or unrecognised city names, see [Errors](errors.md).

This is a fictional example project showing a GitDoco site.

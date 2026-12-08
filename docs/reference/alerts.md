# Alerts

`GET /v1/alerts` lists severe-weather alerts that are active for a city at the time of the request.

## Query parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `city` | Yes | Case-insensitive city name. URL-encode spaces and other special characters. |

## Example request

```bash
curl --header 'Authorization: Bearer YOUR_API_KEY' \
  'https://weather.example/v1/alerts?city=London'
```

## Example response

`200 OK` returns an `alerts` array. A city with no active alerts returns an empty array, not a 404. Times are in UTC. Severity is `moderate`, `severe` or `extreme`.

```json
{
  "city": "London",
  "alerts": [
    {
      "id": "alert_london_20261207_01",
      "type": "heavy_rain",
      "severity": "severe",
      "headline": "Heavy rain expected across London",
      "starts_at": "2026-12-07T11:00:00Z",
      "ends_at": "2026-12-07T18:00:00Z"
    }
  ]
}
```

Use the alert ID to match updates from [Webhooks](../guides/webhooks.md).

This is a fictional example project showing a GitDoco site.

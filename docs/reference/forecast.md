# Forecast

`GET /v1/forecast` returns hourly predictions for a city. The list starts at the next whole hour in UTC and is ordered from earliest to latest.

## Query parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `city` | Yes | Case-insensitive city name. URL-encode spaces and other special characters. |
| `hours` | No | Number of hourly predictions, from 1 to 48. Defaults to 24. |

## Example request

```bash
curl --header 'Authorization: Bearer YOUR_API_KEY' \
  'https://weather.example/v1/forecast?city=London&hours=2'
```

## Example response

`200 OK` returns one entry per hour requested. Temperatures are in degrees Celsius, and `precipitation_probability_percent` ranges from 0 to 100.

```json
{
  "city": "London",
  "hours": [
    {
      "time": "2026-12-07T13:00:00Z",
      "temperature_c": 12.1,
      "condition": "cloudy",
      "precipitation_probability_percent": 30
    },
    {
      "time": "2026-12-07T14:00:00Z",
      "temperature_c": 11.8,
      "condition": "rain",
      "precipitation_probability_percent": 75
    }
  ]
}
```

An out-of-range or non-integer `hours` value returns `400 INVALID_REQUEST`. See [Errors](errors.md) for the response format.

This is a fictional example project showing a GitDoco site.

# Getting started

Make your first request to the Example Weather API and get the current conditions for a city.

## Get an API key

In the example dashboard, open **API keys** and choose **Create key**. Copy the key and store it somewhere safe. Send it in the `Authorization` header of each request.

Use `YOUR_API_KEY` as a placeholder in the examples below. The example host does not accept real requests.

## Make your first request

Call `GET /v1/current` with a city name. This example looks up London and returns temperatures in degrees Celsius.

### curl

```bash
curl --header 'Authorization: Bearer YOUR_API_KEY' \
  'https://weather.example/v1/current?city=London'
```

### JavaScript

```javascript
const response = await fetch(
  'https://weather.example/v1/current?city=London',
  { headers: { Authorization: 'Bearer YOUR_API_KEY' } },
);

if (!response.ok) throw new Error(`Request failed: ${response.status}`);
console.log(await response.json());
```

### Python

```python
import json
from urllib.request import Request, urlopen

request = Request(
    "https://weather.example/v1/current?city=London",
    headers={"Authorization": "Bearer YOUR_API_KEY"},
)
with urlopen(request) as response:
    print(json.load(response))
```

## Read the response

A successful response returns `200 OK` and includes the observation time in UTC.

```json
{
  "city": "London",
  "temperature_c": 12.4,
  "condition": "cloudy",
  "observed_at": "2026-12-07T12:00:00Z"
}
```

See the [current weather reference](reference/current-weather.md) for parameters, or [Errors](reference/errors.md) if the request fails.

This is a fictional example project showing a GitDoco site.

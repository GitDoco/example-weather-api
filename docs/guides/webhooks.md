# Webhooks

Use a webhook to receive changes to a city's weather alerts without polling. In the example dashboard, open **Webhooks**, choose **Add endpoint**, enter an HTTPS URL and select a city. Subscribe to `alert.updated` for new or revised alerts and `alert.cleared` when an alert is withdrawn or expires. Save the signing secret shown when you register the endpoint.

## Example delivery

The API sends an HTTP POST with a JSON body. This example is an update to the same London alert shown in the [alerts reference](../reference/alerts.md).

```json
{
  "id": "evt_london_20261207_01",
  "type": "alert.updated",
  "created_at": "2026-12-07T11:00:00Z",
  "city": "London",
  "alert": {
    "id": "alert_london_20261207_01",
    "type": "heavy_rain",
    "severity": "severe",
    "headline": "Heavy rain expected across London",
    "starts_at": "2026-12-07T11:00:00Z",
    "ends_at": "2026-12-07T18:00:00Z"
  }
}
```

## Verify and acknowledge

Verify the `X-Weather-Signature` header before parsing the payload. Its value is the hex-encoded HMAC-SHA256 of the raw request body, keyed with the signing secret. Compare it with the expected value in constant time.

Queue valid events for processing and return a 2xx response promptly. The API may retry timed-out or unsuccessful deliveries, so persist the event `id` and process it only once. Use `created_at` to avoid overwriting a newer alert state with a delayed event.

This is a fictional example project showing a GitDoco site.

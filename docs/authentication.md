# Authentication

Every request to `https://weather.example` needs an API key. In the example dashboard, open **API keys**, choose **Create key** and save the key in a secret manager. Send it as a bearer token in the HTTP `Authorization` header; do not put it in a query string or a browser bundle.

```http
Authorization: Bearer YOUR_API_KEY
```

## Request flow

```mermaid
sequenceDiagram
    participant Client
    participant API as Weather API
    participant Keys as Key store
    Client->>API: GET /v1/current with bearer token
    API->>Keys: Validate key
    Keys-->>API: Key status
    alt Key is active
        API-->>Client: 200 OK for a valid city within quota
    else Key is missing, invalid or revoked
        API-->>Client: 401 UNAUTHENTICATED
    end
```

## Rotate a key

Create a replacement key, update your clients and verify that the new key works before revoking the old one. If you suspect a key has been exposed, revoke it immediately. For other request failures, see [Errors](reference/errors.md).

This is a fictional example project showing a GitDoco site.

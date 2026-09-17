# JSON:API

Learn how Laravel ApiRoute renders version and endpoint errors as [JSON:API](https://jsonapi.org/format/#errors) error documents, and how to add version metadata to JSON:API resources.

---

## Negotiation

When a request declares it speaks JSON:API, version and endpoint errors are rendered as JSON:API error documents instead of the package's plain JSON error body. The legacy plain body is returned unchanged when the client does not negotiate JSON:API.

A request is considered to want JSON:API when either is true:

- the `Accept` header **contains** `application/vnd.api+json`
- the `Content-Type` header **starts with** `application/vnd.api+json`

```http
GET /api/v1/things
Accept: application/vnd.api+json
```

---

## Error document shape

Errors follow the [JSON:API errors format](https://jsonapi.org/format/#errors): a single object under `errors`, with `status`, `code`, `title`, and optionally `detail`, `links`, and `meta` (each omitted when empty).

### Example: endpoint sunset (410)

```json
{
    "errors": [
        {
            "status": "410",
            "code": "endpoint_sunset",
            "title": "Endpoint sunset",
            "detail": "Use things v2",
            "links": {
                "about": "https://docs.example.com/legacy",
                "successor": "http://localhost/api/v2/things"
            },
            "meta": {
                "sunset_at": "2020-01-01T00:00:00+00:00"
            }
        }
    ]
}
```

The response's `Content-Type` is set to `application/vnd.api+json`.

---

## Error codes

`code` is one of the following four values, one per exception:

| `code` | Exception | Status | `links` | `meta` |
|--------|-----------|--------|---------|--------|
| `version_not_found` | `VersionNotFoundException` | `404` | — | `requested_version`, `available_versions` |
| `invalid_version` | `InvalidVersionException` | `400` | — | — |
| `version_sunset` | `VersionSunsetException` | `apiroute.sunset.status_code` (default `410`) | `successor` (version name), `about` (migration guide URL) | `sunset_date`, `successor`, `migration_guide` |
| `endpoint_sunset` | `EndpointSunsetException` | `apiroute.sunset.status_code` (default `410`) | `about` (docs URL), `successor` (resolved successor URL) | `sunset_at` |

### `version_not_found` example

```json
{
    "errors": [
        {
            "status": "404",
            "code": "version_not_found",
            "title": "API version not found",
            "detail": "API version 'v9' not found.",
            "meta": {
                "requested_version": "v9",
                "available_versions": ["v1"]
            }
        }
    ]
}
```

### `invalid_version` example

```json
{
    "errors": [
        {
            "status": "400",
            "code": "invalid_version",
            "title": "Invalid API version",
            "detail": "Invalid API version 'v-bad'. Must match v{n}."
        }
    ]
}
```

### `version_sunset` example

```json
{
    "errors": [
        {
            "status": "410",
            "code": "version_sunset",
            "title": "API version sunset",
            "detail": "API version v1 is no longer available.",
            "meta": {
                "sunset_date": "2026-09-16T12:00:00+00:00",
                "successor": "v2"
            }
        }
    ]
}
```

---

## Legacy bodies are unchanged

Without JSON:API negotiation, every exception keeps rendering its existing plain JSON body (see [Exceptions](Exceptions)) — the `code`/`status`/`links`/`meta` shape above only applies when the client negotiates JSON:API.

---

## Laravel 13 `JsonApiResource` support

The `InteractsWithApiVersion` trait adds API version metadata to a Laravel 13 `JsonApiResource` document. It's also available on Laravel 12.69+.

```php
use Grazulex\ApiRoute\Http\Resources\InteractsWithApiVersion;
use Illuminate\Http\Resources\JsonApi\JsonApiResource;

class UserResource extends JsonApiResource
{
    use InteractsWithApiVersion;
    // ...
}
```

### Resulting document members

The trait merges into the JSON:API document:

- a top-level `meta.api` object with any of `version`, `status`, `deprecation`, `sunset`, `successor` that resolve to a non-null value;
- a top-level `links.successor` when a successor URL is resolvable (version's or endpoint's).

```json
{
    "data": { "type": "users", "id": "1", "...": "..." },
    "meta": {
        "api": {
            "version": "v1",
            "status": "deprecated",
            "deprecation": "2025-01-01T00:00:00+00:00",
            "sunset": "2030-01-01T00:00:00+00:00",
            "successor": "v2"
        }
    }
}
```

When nothing is deprecated, only the fields that resolve are kept (e.g. an active version with no lifecycle dates only yields `meta.api = {"version": "v1", "status": "active"}` and no `links` member at all).

### Endpoint values override version values

When the current route also carries endpoint-level deprecation (attribute or `->deprecated()` macro), its `deprecation`, `sunset` and `successor` values **replace** the version's corresponding values in `meta.api`, and `links.successor` is set to the endpoint's resolved successor URL:

```json
{
    "meta": {
        "api": {
            "version": "v1",
            "status": "active",
            "deprecation": "2026-03-01T00:00:00+00:00",
            "sunset": "2099-01-01T00:00:00+00:00",
            "successor": "https://api.example.com/v2/items"
        }
    },
    "links": {
        "successor": "https://api.example.com/v2/items"
    }
}
```

Note that `meta.api.status` always reflects the **version's** status — endpoint deprecation never changes it (see [Endpoint Deprecation](Endpoint-Deprecation#precedence-over-version-level-headers) for the equivalent behaviour on HTTP headers).

---

## Next Steps

- [Endpoint Deprecation](Endpoint-Deprecation) - Deprecating a single endpoint
- [Exceptions](Exceptions) - Full exception reference, including JSON:API bodies
- [HTTP Headers](HTTP-Headers) - RFC-compliant response headers

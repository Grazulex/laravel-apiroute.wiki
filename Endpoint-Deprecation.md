# Endpoint Deprecation

Learn how to deprecate a single controller class, action, or route independently of the API version it belongs to.

---

## Overview

Version-level deprecation (see [Version Lifecycle](Version-Lifecycle)) marks an entire API version as deprecated or sunset. Endpoint-level deprecation lets you mark **one specific endpoint** as deprecated or sunset, independently of the version it lives in — useful when only part of an active version is being retired.

Two ways to declare it:

- the `#[Deprecated]` attribute, on a controller class and/or a controller action
- the `->deprecated(...)` route macro, for closures or to override attributes

---

## Attribute

```php
use Grazulex\ApiRoute\Attributes\Deprecated;

#[Deprecated(since: '2026-01-01', successor: '/api/v2/legacy', docs: 'https://docs.example.com/legacy')]
class LegacyController
{
    #[Deprecated(sunset: '2026-06-01', successor: 'api.v2.things.index', reason: 'Use things v2')]
    public function index()
    {
        // ...
    }
}
```

The attribute accepts:

| Field | Type | Description |
|-------|------|--------------|
| `since` | `string\|null` | Deprecation date, parsed with `Carbon::parse()`. Emits the `Deprecation` header. |
| `sunset` | `string\|null` | Sunset date, parsed with `Carbon::parse()`. Emits the `Sunset` header and triggers the sunset policy once reached. |
| `successor` | `string\|null` | Named route, a path starting with `/`, or an absolute URL. See [Successor Resolution](#successor-resolution). |
| `docs` | `string\|null` | Documentation URL. Emits a `Link` entry with `rel="deprecation"`. |
| `reason` | `string\|null` | Human-readable message, used as the sunset error message/detail. |

It can target a class, a method, or both (`Attribute::TARGET_CLASS \| Attribute::TARGET_METHOD`).

### Class vs. method precedence

**Method attributes override class attributes field by field.** Only the fields set on the method attribute replace the corresponding class attribute fields; unset method fields fall back to the class attribute's value. In the example above, the `index` action ends up deprecated `since: '2026-01-01'` (from the class), `sunset: '2026-06-01'` (from the method), `successor: 'api.v2.things.index'` (method overrides the class's `/api/v2/legacy`), `docs: 'https://docs.example.com/legacy'` (from the class, not overridden) and `reason: 'Use things v2'` (from the method).

---

## Route macro

For closures, or to override attributes on a controller route:

```php
Route::get('/api/v2/closure', fn () => response()->json(['ok' => true]))
    ->deprecated(since: '2026-05-05', successor: '/api/v2/closure-v2');
```

The macro accepts the same fields as the attribute (`since`, `sunset`, `successor`, `docs`, `reason`).

**The macro always wins over attributes** — if a route calling a controller action also carries `#[Deprecated]` on the class or method, the macro's fields replace them (it is not merged field-by-field with the attribute; it simply takes precedence when present).

---

## Successor resolution

`successor` is resolved in this order:

1. **A named route.** The URL is generated with the parameters of the current matched route, so `things/{id}` can point to `api.v2.things.show` — only the parameters the successor route actually declares are forwarded (anything else is not appended as a query string). If the successor route cannot be generated (e.g. a required parameter is missing), a warning is logged and no successor `Link` is emitted.
2. **A path starting with `/`.** Resolved with `url()`.
3. **An absolute URL** (contains `://`). Used as-is.

### Unknown named route

When `successor` looks like a dotted route name (no `/`, no `://`, contains a `.`) but no such route is registered:

- in the `local` and `testing` environments, an `InvalidArgumentException` is thrown immediately (`[apiroute] unknown successor route [name].`), to catch typos during development;
- in every other environment, a warning is logged (`[apiroute] unknown successor route`) and the successor is silently skipped — no `Link` header, no exception.

---

## Headers

| Header | When | Notes |
| --- | --- | --- |
| `Deprecation` | `since` is set | RFC 9745 header, same format as the version-level header: RFC 7231 HTTP-date by default, `@<unix-timestamp>` with `headers.deprecation_format` set to `rfc9745` (see [HTTP Headers](HTTP-Headers#deprecation-header-rfc-9745)) |
| `Sunset` | `sunset` is set | RFC 8594 header, RFC 7231 HTTP-date |
| `Link` | `successor` and/or `docs` set | `rel="successor-version"` (resolved successor) and `rel="deprecation"` (docs), combined into a single comma-separated header when both are present |
| `X-API-Endpoint-Status` | endpoint is deprecated or sunset | `deprecated` or `sunset`, gated by `headers.include.endpoint_status` |

Example response:

```http
HTTP/1.1 200 OK
X-API-Version: v1
X-API-Version-Status: active
X-API-Endpoint-Status: deprecated
Deprecation: Sun, 01 Mar 2026 00:00:00 GMT
Sunset: Thu, 01 Jan 2099 00:00:00 GMT
Link: <https://api.example.com/v2/items>; rel="successor-version"
```

When both a successor and `docs` are set, the `Link` header combines both relations:

```http
Link: <http://localhost/api/v2/legacy>; rel="successor-version", <https://docs.example.com/legacy>; rel="deprecation"
```

If `docs` is set but the successor cannot be resolved (or isn't set), only the `deprecation` relation is emitted; if a successor route is unresolvable, no successor relation is added but `docs`, if present, still is.

### Precedence over version-level headers

Endpoint headers are computed **after** version headers and replace them where both apply:

- `Deprecation`, `Sunset` and `Link` take the endpoint's values when the endpoint declares them, overriding whatever the version itself would have emitted.
- `X-API-Version` and `X-API-Version-Status` are **not** affected — they always reflect the version's own state, even when the endpoint (inside an otherwise active version) is itself deprecated or sunset.
- If the endpoint doesn't resolve a successor but the version does, the version's `Link` successor value is kept (only replaced when the endpoint has its own resolvable successor).

---

## Sunset policy

Once `sunset` is reached, the endpoint is handled by the `api.endpoint-sunset` middleware, following the **same policy as version sunsets** (see [Version Lifecycle](Version-Lifecycle)):

```php
// config/apiroute.php
'sunset' => [
    'action' => 'reject',      // 'reject' (default), 'warn', 'allow'
    'status_code' => 410,      // HTTP Gone
],
```

- `reject` (default) — throws `EndpointSunsetException`, rendered as the JSON body below (or a [JSON:API error document](JSON-API) when negotiated), with the status code from `apiroute.sunset.status_code`.
- `warn` — the request goes through; the `Sunset` and `X-API-Endpoint-Status: sunset` headers are still added.
- `allow` — the request goes through; headers are still reported the same as `warn`.

### 410 body example

```json
{
    "error": "endpoint_sunset",
    "message": "Use things v2",
    "sunset_at": "2020-01-01T00:00:00+00:00",
    "successor": "http://localhost/api/v2/things",
    "docs": "https://docs.example.com/legacy"
}
```

`message` is the attribute/macro's `reason`, or `"This endpoint is no longer available."` when no reason is given.

---

## Scope: where the sunset middleware applies

The `api.endpoint-sunset` middleware is **added automatically only to routes registered inside `ApiRoute::version()` groups**.

Outside those groups, a deprecated route still gets all the headers described above, but the sunset policy (410 rejection) is **not** enforced automatically — add `api.endpoint-sunset` to the route or group yourself:

```php
Route::get('/legacy-endpoint', LegacyController::class)
    ->deprecated(sunset: '2026-06-01')
    ->middleware('api.endpoint-sunset');
```

---

## `api:status` output

`php artisan api:status` lists deprecated endpoints (method, URI, version, since/sunset dates, successor) in a dedicated table, below the versions table:

```
Deprecated endpoints
┌────────┬────────────┬─────────┬────────────┬───────────────────────┬─────────────────────────┐
│ Method │ URI        │ Version │ Since      │ Sunset                │ Successor                │
├────────┼────────────┼─────────┼────────────┼───────────────────────┼─────────────────────────┤
│ GET    │ api/v1/things │ v1   │ 2026-01-01 │ 2020-01-01 (SUNSET)   │ http://localhost/api/v2/things │
└────────┴────────────┴─────────┴────────────┴───────────────────────┴─────────────────────────┘
```

With `--json`, the output keeps its historical shape — an object keyed by version — when there are no deprecated endpoints. As soon as at least one deprecated endpoint exists, the payload becomes:

```json
{
    "versions": { "v1": { "version": "v1", "...": "..." } },
    "deprecated_endpoints": [
        {
            "method": "GET",
            "uri": "api/v1/things",
            "version": "v1",
            "since": "2026-01-01",
            "sunset": "2020-01-01",
            "successor": "http://localhost/api/v2/things",
            "is_sunset": true
        }
    ]
}
```

See [Artisan Commands](Artisan-Commands) for the full command reference.

---

## PHP 8.4 native `#[\Deprecated]`

PHP 8.4's native `#[\Deprecated]` attribute can be used alongside `Grazulex\ApiRoute\Attributes\Deprecated` on the same class or method. They serve different purposes and do not conflict:

- `#[\Deprecated]` is an IDE/runtime deprecation notice (static analysis, `E_DEPRECATED` at call time).
- `#[Grazulex\ApiRoute\Attributes\Deprecated]` drives the HTTP lifecycle (headers, sunset enforcement, `api:status`).

```php
class LegacyController
{
    #[\Deprecated('Use ThingsController::index() instead', since: '8.4')]
    #[Grazulex\ApiRoute\Attributes\Deprecated(since: '2026-01-01', successor: 'api.v2.things.index')]
    public function index()
    {
        // ...
    }
}
```

---

## Next Steps

- [JSON:API](JSON-API) - Error documents for deprecated/sunset endpoints
- [Version Lifecycle](Version-Lifecycle) - Version-level deprecation and sunset
- [HTTP Headers](HTTP-Headers) - Full header reference
- [Middleware](Middleware) - `api.endpoint-sunset` middleware
- [Exceptions](Exceptions) - `EndpointSunsetException`
- [Artisan Commands](Artisan-Commands) - `api:status`

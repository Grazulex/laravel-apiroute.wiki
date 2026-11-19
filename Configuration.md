# Configuration

Complete reference for all configuration options in `config/apiroute.php`.

---

## Publish Configuration

```bash
php artisan vendor:publish --tag="apiroute-config"
```

---

## API Versions (v2.0+)

Define your API versions directly in configuration. This is the **recommended approach** as it ensures versions are properly registered on every application boot, including between tests.

```php
'versions' => [
    'v1' => [
        'routes' => base_path('routes/api/v1.php'),
        'middleware' => ['auth:sanctum'],
        'status' => 'deprecated',
        'deprecated_at' => '2025-06-01',
        'sunset_at' => '2025-12-01',
        'successor' => 'v2',
        'documentation' => 'https://docs.myapp.com/api/v1',
        'rate_limit' => 100,
    ],
    'v2' => [
        'routes' => base_path('routes/api/v2.php'),
        'middleware' => ['auth:sanctum'],
        'status' => 'active',
        'documentation' => 'https://docs.myapp.com/api/v2',
        'rate_limit' => 1000,
    ],
],
```

### Version Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `routes` | `string` | required | Path to route file |
| `middleware` | `array` | `[]` | Additional middleware |
| `status` | `string` | `active` | `active`, `beta`, `deprecated`, `sunset` |
| `deprecated_at` | `string\|null` | `null` | Deprecation date (Y-m-d) |
| `sunset_at` | `string\|null` | `null` | Sunset date (Y-m-d) |
| `successor` | `string\|null` | `null` | Successor version name |
| `documentation` | `string\|null` | `null` | Documentation URL |
| `rate_limit` | `int\|null` | `null` | Requests per minute |

See [Version Declaration](Version-Declaration) for detailed examples.

---

## Detection Strategy

How the API version should be detected from incoming requests.

```php
'strategy' => env('API_VERSION_STRATEGY', 'uri'),
```

| Value | Description |
|-------|-------------|
| `uri` | Version in URL path (default): `/api/v1/users` |
| `header` | Version in HTTP header: `X-API-Version: 1` |
| `query` | Version in query parameter: `?api_version=1` |
| `accept` | Version in Accept header: `application/vnd.api.v1+json` |

See [Detection Strategies](Detection-Strategies) for detailed information.

---

## Strategy Configuration

Customize each detection strategy:

### URI Strategy

```php
'strategies' => [
    'uri' => [
        'prefix' => 'api',           // URL prefix (use '' for no prefix)
        'pattern' => 'v{version}',   // Version pattern (v1, v2, etc.)
        'domain' => null,            // Subdomain (e.g., 'api.example.com')
    ],
],
```

**Examples:**
- Default: `/api/v1/users`
- Custom prefix `'prefix' => 'service'`: `/service/v1/users`
- Subdomain routing: see [Subdomain-Based Routing](#subdomain-based-routing) below

### Header Strategy

```php
'strategies' => [
    'header' => [
        'name' => 'X-API-Version',   // Header name
    ],
],
```

**Usage:**
```http
GET /api/users
X-API-Version: 2
```

### Query Strategy

```php
'strategies' => [
    'query' => [
        'parameter' => 'api_version', // Query parameter name
    ],
],
```

**Usage:**
```
GET /api/users?api_version=2
```

### Accept Strategy

```php
'strategies' => [
    'accept' => [
        'pattern' => 'application/vnd.{vendor}.{version}+json',
        'vendor' => env('API_VENDOR', 'api'),
    ],
],
```

**Usage:**
```http
GET /api/users
Accept: application/vnd.api.v2+json
```

---

## Subdomain-Based Routing

For applications that use subdomains for API separation (e.g., `api.example.com` instead of `example.com/api`), you can configure domain-based routing.

### Configuration

```php
'strategies' => [
    'uri' => [
        'prefix' => '',                    // No URL prefix needed
        'pattern' => 'v{version}',
        'domain' => 'api.example.com',     // Your API subdomain
    ],
],
```

### Result

| Configuration | URL Pattern |
|---------------|-------------|
| `prefix: 'api'`, `domain: null` | `example.com/api/v1/users` |
| `prefix: ''`, `domain: 'api.example.com'` | `api.example.com/v1/users` |
| `prefix: 'v1-api'`, `domain: 'api.example.com'` | `api.example.com/v1-api/v1/users` |

### Dynamic Subdomains

You can use environment variables for different environments:

```php
'strategies' => [
    'uri' => [
        'prefix' => '',
        'domain' => env('API_DOMAIN', 'api.example.com'),
    ],
],
```

```env
# .env.development
API_DOMAIN=dev-api.example.com

# .env.production
API_DOMAIN=api.example.com
```

### Laravel Route Configuration

When using subdomain routing, ensure your Laravel application is configured to handle the subdomain. In `bootstrap/app.php`:

```php
->withRouting(
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
    // Routes are registered by laravel-apiroute package
)
```

---

## Multi-Domain Routing

For resilience or redundancy scenarios where the same API needs to be accessible from multiple domains (e.g., for country-level blocking workarounds), you can configure multiple domains.

### Configuration

```php
'strategies' => [
    'uri' => [
        'prefix' => '',
        'pattern' => 'v{version}',
        'domain' => ['api.main.com', 'api.backup.com', 'api.proxy.com'],
    ],
],
```

### Result

All domains will serve the same versioned routes:

```
https://api.main.com/v1/users
https://api.backup.com/v1/users
https://api.proxy.com/v1/users
```

### Environment Variable Configuration

Use a comma-separated list for flexible deployment:

```php
'strategies' => [
    'uri' => [
        'prefix' => '',
        'domain' => array_filter(
            array_map('trim', explode(',', env('API_DOMAINS', '')))
        ),
    ],
],
```

```env
# .env
API_DOMAINS=api.main.com,api.backup.com,api.proxy.com
```

### Use Cases

- **Resilience**: Multiple domains for failover
- **Country-level blocking**: Alternative domains when some are blocked
- **CDN/Proxy**: Different entry points to the same API
- **Testing**: Staging domains alongside production

---

## Default Version

Version to use when none is specified in the request.

```php
'default_version' => env('API_DEFAULT_VERSION', 'latest'),
```

| Value | Description |
|-------|-------------|
| `latest` | Use the most recent non-beta version |
| `v1`, `v2`, etc. | Use a specific version |

---

## Fallback Behavior

When a route doesn't exist in the requested version, should we fallback to a previous version?

```php
'fallback' => [
    'enabled' => true,
    'strategy' => 'previous',  // 'previous', 'latest', 'none'
    'add_header' => true,      // Add X-API-Version-Fallback header
],
```

| Option | Description |
|--------|-------------|
| `enabled` | Enable/disable fallback |
| `strategy` | `previous` = fallback to previous version, `latest` = fallback to latest, `none` = no fallback |
| `add_header` | Add `X-API-Version-Fallback` header when fallback is used |

---

## Sunset Behavior

How to handle requests to sunset (end-of-life) versions.

```php
'sunset' => [
    'action' => 'reject',      // 'reject', 'warn', 'allow'
    'status_code' => 410,      // HTTP status code
    'include_migration_url' => true,
],
```

| Action | Description |
|--------|-------------|
| `reject` | Return error response (default) |
| `warn` | Allow request but add warning headers |
| `allow` | Allow request without warning |

---

## Response Headers

Automatically add version-related headers to responses.

```php
'headers' => [
    'enabled' => true,
    'deprecation_format' => env('API_DEPRECATION_HEADER_FORMAT', 'rfc7231'),
    'include' => [
        'version' => true,           // X-API-Version
        'status' => true,            // X-API-Version-Status
        'deprecation' => true,       // Deprecation (RFC 9745)
        'sunset' => true,            // Sunset (RFC 8594, HTTP-date)
        'successor_link' => true,    // Link rel="successor-version"
        'endpoint_status' => true,   // X-API-Endpoint-Status (deprecated|sunset)
    ],
],
```

`deprecation_format` sets the value format of the `Deprecation` header, for both version-level and endpoint-level deprecation:

| Value | Example | Description |
|-------|---------|-------------|
| `rfc7231` (default) | `Deprecation: Sun, 01 Jun 2025 00:00:00 GMT` | HTTP-date, kept for backward compatibility |
| `rfc9745` | `Deprecation: @1748736000` | Structured Field Date (`@` + Unix timestamp), as required by RFC 9745 |

Unknown values fall back to `rfc7231`. The option can also be set with the `API_DEPRECATION_HEADER_FORMAT` environment variable. The `Sunset` header always uses the HTTP-date format, as required by RFC 8594.

`endpoint_status` gates the `X-API-Endpoint-Status` header (`deprecated` or `sunset`), emitted for endpoints marked with the `#[Deprecated]` attribute or the `->deprecated(...)` route macro. See [Endpoint Deprecation](Endpoint-Deprecation).

See [HTTP Headers](HTTP-Headers) for detailed information about each header.

---

## Usage Tracking

Track API version usage for analytics and monitoring.

```php
'tracking' => [
    'enabled' => env('API_VERSION_TRACKING', false),
    'driver' => 'database',      // 'database', 'redis', 'null'
    'table' => 'api_version_stats',
    'aggregate' => 'hourly',     // 'realtime', 'hourly', 'daily'
    'consumers' => [
        'enabled' => env('API_VERSION_TRACK_CONSUMERS', false),
        'table' => 'api_version_consumers',
        'resolver' => Grazulex\ApiRoute\Tracking\DefaultConsumerResolver::class,
        'header' => null,            // e.g. 'X-Client-Id'
        'hash_key' => env('API_VERSION_CONSUMER_HASH_KEY'),
        'only_deprecated' => false,
    ],
],
```

| Option | Description |
|--------|-------------|
| `enabled` | Enable/disable tracking |
| `driver` | Storage driver (`database`, `redis`, `null`) |
| `table` | Database table name (for database driver) |
| `aggregate` | Aggregation level |
| `consumers.enabled` | Track which consumers call each version (database driver only) |
| `consumers.table` | Table storing per-consumer stats |
| `consumers.resolver` | Class implementing `ConsumerResolverInterface` that identifies the consumer |
| `consumers.header` | Request header identifying anonymous clients (default resolver) |
| `consumers.hash_key` | HMAC key used to hash identifiers (falls back to `app.key`) |
| `consumers.only_deprecated` | Only track consumers of deprecated or sunset versions |

See [Usage Tracking](Usage-Tracking) for detailed information.

---

## Notifications

Get notified about version lifecycle events.

```php
'notifications' => [
    'enabled' => false,
    'channels' => ['mail'],
    'recipients' => [],
    'events' => [
        'approaching_deprecation' => [7, 1],  // days before
        'approaching_sunset' => [30, 7, 1],
        'high_deprecated_usage' => 50,        // percentage threshold
    ],
],
```

---

## Documentation

URLs for API documentation (used in error responses).

```php
'documentation' => [
    'base_url' => env('API_DOCS_URL'),
    'migration_guides' => [
        // 'v1' => 'https://docs.example.com/api/migration/v1-to-v2',
    ],
],
```

---

## Middleware

Middleware configuration for API version handling.

```php
'middleware' => [
    'group' => 'api',            // Apply to this middleware group
    'alias' => 'api.version',    // Middleware alias
],
```

---

## Environment Variables

Quick reference for environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `API_VERSION_STRATEGY` | `uri` | Detection strategy |
| `API_DEFAULT_VERSION` | `latest` | Default version |
| `API_VERSION_TRACKING` | `false` | Enable tracking |
| `API_VERSION_TRACK_CONSUMERS` | `false` | Enable per-consumer tracking |
| `API_VERSION_CONSUMER_HASH_KEY` | `null` | Key used to hash consumer identifiers (falls back to `APP_KEY`) |
| `API_VENDOR` | `api` | Vendor name for Accept header |
| `API_DOCS_URL` | `null` | Documentation base URL |

---

## Complete Example

```php
<?php

return [
    'strategy' => 'uri',

    'strategies' => [
        'uri' => [
            'prefix' => 'api',
            'pattern' => 'v{version}',
        ],
        'header' => [
            'name' => 'X-API-Version',
        ],
        'query' => [
            'parameter' => 'api_version',
        ],
        'accept' => [
            'pattern' => 'application/vnd.{vendor}.{version}+json',
            'vendor' => 'myapp',
        ],
    ],

    'default_version' => 'latest',

    'fallback' => [
        'enabled' => true,
        'strategy' => 'previous',
        'add_header' => true,
    ],

    'sunset' => [
        'action' => 'reject',
        'status_code' => 410,
        'include_migration_url' => true,
    ],

    'headers' => [
        'enabled' => true,
        'include' => [
            'version' => true,
            'status' => true,
            'deprecation' => true,
            'sunset' => true,
            'successor_link' => true,
            'endpoint_status' => true,
        ],
    ],

    'tracking' => [
        'enabled' => true,
        'driver' => 'database',
        'table' => 'api_version_stats',
        'aggregate' => 'hourly',
    ],

    'documentation' => [
        'base_url' => 'https://docs.myapp.com/api',
        'migration_guides' => [
            'v1' => 'https://docs.myapp.com/api/migration/v1-to-v2',
        ],
    ],

    'middleware' => [
        'group' => 'api',
        'alias' => 'api.version',
    ],
];
```

---

## Next Steps

- [Detection Strategies](Detection-Strategies) - Deep dive into versioning strategies
- [HTTP Headers](HTTP-Headers) - RFC-compliant response headers
- [Endpoint Deprecation](Endpoint-Deprecation) - Deprecating a single endpoint
- [Usage Tracking](Usage-Tracking) - Monitor API usage

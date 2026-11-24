# Artisan Commands

Complete reference for all Artisan commands provided by Laravel ApiRoute.

---

## Overview

| Command | Description |
|---------|-------------|
| `api:status` | Display status of all API versions |
| `api:version` | Scaffold a new API version |
| `api:deprecate` | Mark a version as deprecated |
| `api:sunset` | Mark a version as sunset |
| `api:stats` | Display usage statistics |
| `api:diff` | List the routes added, removed or deprecated between two versions |
| `api:openapi` | Generate the OpenAPI specification of a version |

---

## api:status

Display the status of all registered API versions.

### Basic Usage

```bash
php artisan api:status
```

### Output

```
┌─────────┬────────────┬──────────────┬──────────────┬────────────┐
│ Version │ Status     │ Deprecated   │ Sunset       │ Usage (30d)│
├─────────┼────────────┼──────────────┼──────────────┼────────────┤
│ v3      │ beta       │ -            │ -            │ 2.1%       │
│ v2      │ active     │ -            │ -            │ 78.4%      │
│ v1      │ deprecated │ 2025-06-01   │ 2025-12-01   │ 19.5%      │
└─────────┴────────────┴──────────────┴──────────────┴────────────┘

Warning: v1 will be sunset in 180 days (2025-12-01)
```

### Deprecated Endpoints Table

When at least one route carries endpoint-level deprecation (see [Endpoint Deprecation](Endpoint-Deprecation)), a second table is printed below the versions table:

```
Deprecated endpoints
┌────────┬───────────────┬─────────┬────────────┬─────────────────────┬─────────────────────────────────┐
│ Method │ URI           │ Version │ Since      │ Sunset              │ Successor                        │
├────────┼───────────────┼─────────┼────────────┼─────────────────────┼─────────────────────────────────┤
│ GET    │ api/v1/things │ v1      │ 2026-01-01 │ 2020-01-01 (SUNSET) │ http://localhost/api/v2/things   │
└────────┴───────────────┴─────────┴────────────┴─────────────────────┴─────────────────────────────────┘
```

`Since` and `Sunset` fall back to `-` when unset; `Sunset` gets a ` (SUNSET)` suffix once the endpoint has actually reached its sunset date. `Successor` shows the resolved URL, or `-` when there is none (or it could not be resolved).

### Options

| Option | Description |
|--------|-------------|
| `--api-version=v1` | Show details for a specific version |
| `--json` | Output as JSON |
| `--routes` | Include route list |

### Examples

```bash
# Show details for specific version
php artisan api:status --api-version=v1

# Output as JSON (for scripts)
php artisan api:status --json

# Include routes
php artisan api:status --routes
```

### JSON Shape

With `--json`, the output keeps its historical shape — an object keyed by version name — when there are **no** deprecated endpoints:

```json
{
    "v1": { "version": "v1", "status": "active", "deprecated": "-", "sunset": "-", "usage": "78.4%" }
}
```

As soon as at least one deprecated endpoint exists, the payload becomes `{"versions": {...}, "deprecated_endpoints": [...]}` instead:

```json
{
    "versions": {
        "v1": { "version": "v1", "status": "deprecated", "deprecated": "2025-06-01", "sunset": "2025-12-01", "usage": "19.5%" }
    },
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

### Version Details Output

```bash
php artisan api:status --api-version=v1
```

```
┌─────────────────┬─────────────────────────────────────────┐
│ Property        │ Value                                   │
├─────────────────┼─────────────────────────────────────────┤
│ Name            │ v1                                      │
│ Status          │ deprecated                              │
│ Deprecated      │ 2025-06-01                              │
│ Sunset          │ 2025-12-01                              │
│ Successor       │ v2                                      │
│ Documentation   │ https://docs.example.com/api/v1         │
│ Rate Limit      │ 100/min                                 │
│ Requests (30d)  │ 45,678                                  │
└─────────────────┴─────────────────────────────────────────┘
```

---

## api:version

Scaffold a new API version with controller structure.

### Basic Usage

```bash
php artisan api:version v3
```

### Output

```
Created: V3/Controller.php

API version V3 scaffolded successfully!

Next steps:
  1. Add your routes to routes/api.php using ApiRoute::version('v3', ...)
  2. Create your controllers in app/Http/Controllers/Api/V3/
```

### Options

| Option | Description |
|--------|-------------|
| `--copy-from=v2` | Copy controllers from another version |
| `--controllers=User,Post` | Only copy specific controllers |
| `--force` | Overwrite existing files |

### Examples

```bash
# Create empty version
php artisan api:version v3

# Copy all controllers from v2
php artisan api:version v3 --copy-from=v2

# Copy only specific controllers
php artisan api:version v3 --copy-from=v2 --controllers=User,Post

# Overwrite existing version
php artisan api:version v3 --copy-from=v2 --force
```

### Generated Structure

```
app/Http/Controllers/Api/
├── V2/
│   ├── Controller.php
│   ├── UserController.php
│   └── PostController.php
└── V3/
    ├── Controller.php       (new)
    ├── UserController.php   (copied from V2, namespace updated)
    └── PostController.php   (copied from V2, namespace updated)
```

### Custom Stubs

Create custom stubs in `stubs/apiroute/`:

```php
// stubs/apiroute/controller.stub
<?php

declare(strict_types=1);

namespace {{ namespace }};

use App\Http\Controllers\Controller as BaseController;

abstract class Controller extends BaseController
{
    // Custom base controller code
}
```

---

## api:deprecate

Mark an API version as deprecated.

### Basic Usage

```bash
php artisan api:deprecate v1 --on=2025-06-01
```

### Options

| Option | Description |
|--------|-------------|
| `--on=2025-06-01` | Deprecation date |
| `--sunset=2025-12-01` | Sunset date |
| `--successor=v2` | Successor version |
| `--notify` | Send notifications |

### Examples

```bash
# Simple deprecation
php artisan api:deprecate v1 --on=2025-06-01

# With sunset date
php artisan api:deprecate v1 --on=2025-06-01 --sunset=2025-12-01

# With successor
php artisan api:deprecate v1 --on=2025-06-01 --sunset=2025-12-01 --successor=v2

# With notification
php artisan api:deprecate v1 --on=2025-06-01 --notify
```

---

## api:sunset

Mark an API version as sunset (end-of-life).

### Basic Usage

```bash
php artisan api:sunset v1
```

### Options

| Option | Description |
|--------|-------------|
| `--remove-routes` | Remove routes from configuration |
| `--archive` | Archive controllers |

### Examples

```bash
# Mark as sunset
php artisan api:sunset v1

# Remove routes
php artisan api:sunset v1 --remove-routes

# Archive controllers
php artisan api:sunset v1 --archive
```

---

## api:stats

Display API version usage statistics.

### Basic Usage

```bash
php artisan api:stats
```

### Output

```
API Version Usage Statistics (Last 30 days)

Total Requests: 1,234,567

┌──────────────────────┬────────────┬────────────┬──────────┬────────┐
│ Version              │ Requests   │ Percentage │ Success  │ Errors │
├──────────────────────┼────────────┼────────────┼──────────┼────────┤
│ v2                   │ 967,901    │ 78.4%      │ 960,123  │ 7,778  │
│ v1 (deprecated)      │ 240,741    │ 19.5%      │ 238,456  │ 2,285  │
│ v3                   │ 25,925     │ 2.1%       │ 25,800   │ 125    │
└──────────────────────┴────────────┴────────────┴──────────┴────────┘

Warning: 19.5% of traffic still uses deprecated version v1
```

### Options

| Option | Description |
|--------|-------------|
| `--period=30` | Number of days to analyze (default: 30) |
| `--api-version=v1` | Show stats for specific version |
| `--consumers` | List the (hashed) consumers of the version given with `--api-version` |
| `--json` | Output as JSON |

### Examples

```bash
# Last 30 days (default)
php artisan api:stats

# Last 7 days
php artisan api:stats --period=7

# Specific version
php artisan api:stats --api-version=v1

# Consumers still calling v1 in the last 14 days
php artisan api:stats --api-version=v1 --consumers --period=14

# JSON output
php artisan api:stats --json
```

### Consumer Output

Requires per-consumer tracking (`tracking.consumers.enabled`) and the `database` driver. See [Usage Tracking](Usage-Tracking#per-consumer-tracking).

```bash
php artisan api:stats --api-version=v1 --consumers
```

```
Consumers of version v1 (Last 30 days): 2

┌──────────────────────────────────────────────────────────────────┬──────────┬─────────┬────────┬───────────────────────────┐
│ Consumer                                                         │ Requests │ Success │ Errors │ Last seen                 │
├──────────────────────────────────────────────────────────────────┼──────────┼─────────┼────────┼───────────────────────────┤
│ 3f2a…(64 hex chars)                                              │ 12,408   │ 12,390  │ 18     │ 2026-11-18T09:30:00+00:00 │
│ 9c1d…(64 hex chars)                                              │ 87       │ 87      │ 0      │ 2026-11-02T14:05:00+00:00 │
└──────────────────────────────────────────────────────────────────┴──────────┴─────────┴────────┴───────────────────────────┘
```

### Version-Specific Output

```bash
php artisan api:stats --api-version=v1 --period=7
```

```
Statistics for version v1 (Last 7 days)

┌─────────────────────┬───────────┐
│ Metric              │ Value     │
├─────────────────────┼───────────┤
│ Total Requests      │ 56,789    │
│ Successful Requests │ 56,234    │
│ Failed Requests     │ 555       │
│ Success Rate        │ 99.0%     │
└─────────────────────┴───────────┘
```

---

## api:diff

List the routes added, removed or deprecated between two API versions. Useful when migrating clients from one version to the next, and in CI to catch a route that was dropped by mistake.

### Basic Usage

```bash
php artisan api:diff v1 v2
```

### How Routes Are Compared

- Each version's routes are compared on their **HTTP method** and their **URI relative to the version** (`users/{id}`, not `api/v1/users/{id}`), so the result is the same whatever the detection strategy, URI prefix or domains.
- Parameter names are ignored: `users/{id}` in v1 and `users/{user}` in v2 are the same endpoint.
- A route matching several methods (`Route::match(['GET', 'POST'], ...)`) is compared once per method; `HEAD` is ignored.
- **Added**: in the second version only. **Removed**: in the first version only.
- **Deprecated**: present in both versions, and deprecated in the second one but not in the first one — through the `deprecated()` route macro or the `#[Deprecated]` attribute (see [Endpoint Deprecation](Endpoint-Deprecation)).

The routes are read from the version definitions on a separate router: running the command does not change the application's routes.

### Output

```
Comparing routes of v1 to v2

Added routes
┌────────┬───────┬─────────────┐
│ Method │ URI   │ Name        │
├────────┼───────┼─────────────┤
│ POST   │ users │ users.store │
└────────┴───────┴─────────────┘

Removed routes
┌────────┬────────┬──────┐
│ Method │ URI    │ Name │
├────────┼────────┼──────┤
│ GET    │ legacy │ -    │
└────────┴────────┴──────┘

Deprecated routes
┌────────┬──────────────┬────────────┬────────────┬───────────────┐
│ Method │ URI          │ Since      │ Sunset     │ Successor     │
├────────┼──────────────┼────────────┼────────────┼───────────────┤
│ DELETE │ users/{user} │ 2026-01-01 │ 2027-01-01 │ /api/v3/users │
└────────┴──────────────┴────────────┴────────────┴───────────────┘

Summary: 1 added, 1 removed, 1 deprecated, 2 unchanged
```

When nothing differs, the command prints `No differences between v1 and v2.`

`Successor` is shown as declared (route name, path or URL); it is not resolved to a URL.

### Options

| Option | Description |
|--------|-------------|
| `--json` | Output as JSON |
| `--fail-on-removed` | Exit with code `1` when at least one route was removed |
| `--fail-on-changes` | Exit with code `1` when any route was added, removed or deprecated |

An unknown version also exits with code `1`.

### JSON Shape

```json
{
    "from": "v1",
    "to": "v2",
    "added": [
        { "method": "POST", "uri": "users", "name": "users.store" }
    ],
    "removed": [
        { "method": "GET", "uri": "legacy", "name": null }
    ],
    "deprecated": [
        {
            "method": "DELETE",
            "uri": "users/{user}",
            "name": null,
            "since": "2026-01-01",
            "sunset": "2027-01-01",
            "successor": "/api/v3/users"
        }
    ],
    "summary": { "added": 1, "removed": 1, "deprecated": 1, "unchanged": 2 }
}
```

`uri` is relative to the version and `name` is the route name without the version's name prefix. Removed routes show the first version's URI; added and deprecated routes show the second version's URI.

### Examples

```bash
# Human-readable report
php artisan api:diff v1 v2

# JSON report for scripts
php artisan api:diff v1 v2 --json > api-diff.json

# In CI: fail the build when v3 drops a route that v2 had
php artisan api:diff v2 v3 --fail-on-removed
```

---

## api:openapi

Generate the [OpenAPI](https://spec.openapis.org/oas/v3.0.3) 3.0.3 specification of one API version, as JSON, from its declared routes and its lifecycle. Each version gets its own document, without writing it by hand.

### Basic Usage

```bash
# Print the specification
php artisan api:openapi v1

# Write it to a file (missing directories are created)
php artisan api:openapi v1 --output=docs/openapi-v1.json
```

### Options

| Option | Description |
|--------|-------------|
| `--output=path` | Write the specification to this file instead of printing it |
| `--title="Public API"` | Title of the specification (default: `"<app.name> API"`) |
| `--server=URL` | Server URL to use instead of the derived one (repeatable) |

An unknown version exits with code `1`.

### What Is Generated

| Part | Content |
|------|---------|
| `info` | `title`, `version` (the version name), a `description` summarising the lifecycle, and the lifecycle extensions below |
| `servers` | `app.url` followed by the URI prefix and, with the `uri` strategy, the version (`https://example.com/api/v1`). With `strategies.uri.domain`, one server per domain; a domain parameter such as `{tenant}.example.com` becomes a server variable |
| `externalDocs` | The version's `documentation()` URL, when set |
| `paths` | One entry per route, **relative to the version** (`/users/{id}`, not `/api/v1/users/{id}`), with one operation per HTTP method |

Each operation has:

- an `operationId`: the route name (without the version's name prefix), or a generated one such as `getUsersId`. A route matching several methods gets the method appended (`search.get`, `search.post`);
- a `tags` entry: the first segment of the path (`users`);
- its path `parameters`. Route constraints are translated: `whereNumber('id')` gives `type: integer`, any other `where()` gives `type: string` with a `pattern`;
- with the `header` or `query` strategy, the header or query parameter that selects the version. With the `accept` strategy, the expected `Accept` header is given in `info.description`;
- a `default` response without schema.

A route ending with optional parameters (`posts/{post}/comments/{comment?}`) is exported as two paths, with and without the parameter, since OpenAPI has no optional path parameter. `HEAD` is omitted when the route also answers `GET`.

The routes are read from the version definition on a separate router: running the command does not change the application's routes.

### Lifecycle

| Source | In the specification |
|--------|----------------------|
| Version status | `info.x-api-status`: `active`, `beta`, `deprecated` or `sunset` |
| Version `deprecated()` date | `info.x-deprecated-at` |
| Version `sunset()` date | `info.x-sunset` |
| Version `setSuccessor()` | `info.x-successor` |
| Deprecated or sunset version | `deprecated: true` on **every** operation |
| Deprecated endpoint (`deprecated()` macro or `#[Deprecated]`, see [Endpoint Deprecation](Endpoint-Deprecation)) | `deprecated: true` on the operation |
| Endpoint `since` / `sunset` | `x-deprecated-at` / `x-sunset` on the operation; they fall back to the version's dates when the endpoint has none |
| Endpoint `successor` | `x-successor` on the operation, as declared (route name, path or URL); it is not resolved to a URL |
| Endpoint `docs` | `externalDocs.url` on the operation |
| Endpoint `reason` | `description` of the operation |

Dates are written as `YYYY-MM-DD`, or as an ISO 8601 date-time when they carry a time.

### Output

```bash
php artisan api:openapi v1
```

```json
{
    "openapi": "3.0.3",
    "info": {
        "title": "Acme API",
        "version": "v1",
        "description": "This version is deprecated since 2025-06-01. It will be sunset on 2025-12-01. Use version v2 instead.",
        "x-api-status": "deprecated",
        "x-deprecated-at": "2025-06-01",
        "x-sunset": "2025-12-01",
        "x-successor": "v2"
    },
    "servers": [
        { "url": "https://example.com/api/v1" }
    ],
    "externalDocs": { "url": "https://docs.example.com/api/v1" },
    "paths": {
        "/users/{id}": {
            "get": {
                "tags": ["users"],
                "operationId": "users.show",
                "deprecated": true,
                "x-deprecated-at": "2025-06-01",
                "x-sunset": "2025-12-01",
                "parameters": [
                    { "name": "id", "in": "path", "required": true, "schema": { "type": "integer" } }
                ],
                "responses": {
                    "default": { "description": "Response." }
                }
            }
        }
    }
}
```

### Limitations

- Request bodies, response schemas and security schemes are **not** generated: the command covers paths and metadata. Merge the output with hand-written or generated schemas if you need them.
- The output is JSON only.

### Examples

```bash
# One file per version
php artisan api:openapi v1 --output=docs/openapi-v1.json
php artisan api:openapi v2 --output=docs/openapi-v2.json

# Custom title and public server URLs
php artisan api:openapi v2 --title="Acme Public API" \
    --server=https://api.acme.com/v2 --server=https://sandbox.acme.com/v2
```

---

## Scheduling Commands

Add commands to your scheduler for regular monitoring:

```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule): void
{
    // Daily status report
    $schedule->command('api:status --json')
        ->daily()
        ->sendOutputTo(storage_path('logs/api-status.json'));

    // Weekly usage stats
    $schedule->command('api:stats --period=7 --json')
        ->weekly()
        ->sendOutputTo(storage_path('logs/api-stats.json'));
}
```

---

## Command Output Formats

The reporting commands support JSON output for scripting (`api:openapi` always outputs JSON):

```bash
# Pipe to jq for processing
php artisan api:status --json | jq '.[] | select(.status == "deprecated")'

# Save to file
php artisan api:stats --json > api-stats.json
```

---

## Next Steps

- [Endpoint Deprecation](Endpoint-Deprecation) - Deprecated endpoints listed by `api:status`
- [Usage Tracking](Usage-Tracking) - Set up tracking for stats
- [Version Lifecycle](Version-Lifecycle) - Manage version transitions
- [Configuration](Configuration) - Configure commands behavior

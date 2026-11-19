# Laravel ApiRoute

> Complete API versioning lifecycle management for Laravel

[![Latest Version on Packagist](https://img.shields.io/packagist/v/grazulex/laravel-apiroute.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-apiroute)
[![Tests](https://github.com/grazulex/laravel-apiroute/actions/workflows/tests.yml/badge.svg)](https://github.com/grazulex/laravel-apiroute/actions/workflows/tests.yml)
[![Total Downloads](https://img.shields.io/packagist/dt/grazulex/laravel-apiroute.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-apiroute)

---

## What is Laravel ApiRoute?

Laravel ApiRoute is a powerful package that provides **complete API versioning lifecycle management** for Laravel applications. It handles everything from version detection to deprecation headers, making it easy to manage multiple API versions in production.

### Key Features

- **Multi-strategy versioning** - URI path, Header, Query parameter, or Accept header
- **Automatic deprecation headers** - RFC 9745 (Deprecation) and RFC 8594 (Sunset) compliant
- **Version lifecycle management** - Active, Beta, Deprecated, Sunset states
- **Endpoint-level deprecation** - Deprecate a single controller, action, or route with an attribute or a route macro
- **JSON:API error documents** - Version and endpoint errors negotiated as JSON:API when the client asks for it
- **Intelligent fallback** - Route fallback to previous versions when needed
- **Artisan commands** - Scaffold, monitor, and manage API versions
- **Usage tracking** - Optional analytics per API version
- **Zero configuration start** - Works out of the box with sensible defaults

---

## Quick Navigation

| Getting Started | Core Features | Advanced |
|----------------|---------------|----------|
| [Installation](Installation) | [Version Declaration](Version-Declaration) | [Usage Tracking](Usage-Tracking) |
| [Getting Started](Getting-Started) | [Detection Strategies](Detection-Strategies) | [Events](Events) |
| [Configuration](Configuration) | [HTTP Headers](HTTP-Headers) | [Exceptions](Exceptions) |
| | [Version Lifecycle](Version-Lifecycle) | [Advanced Usage](Advanced-Usage) |
| | [Endpoint Deprecation](Endpoint-Deprecation) | |
| | [JSON:API](JSON-API) | |
| | [Middleware](Middleware) | |
| | [Artisan Commands](Artisan-Commands) | |

---

## Learning Paths

### Beginner Path

1. [Installation](Installation) - Install the package
2. [Getting Started](Getting-Started) - First API version in 5 minutes
3. [Examples](Examples) - Common use cases

### Intermediate Path

1. [Configuration](Configuration) - Customize behavior
2. [Detection Strategies](Detection-Strategies) - Choose your versioning strategy
3. [Version Lifecycle](Version-Lifecycle) - Manage deprecation and sunset
4. [Artisan Commands](Artisan-Commands) - CLI tools

### Advanced Path

1. [HTTP Headers](HTTP-Headers) - RFC compliance
2. [Usage Tracking](Usage-Tracking) - Analytics and monitoring
3. [Events](Events) - Hook into version events
4. [Advanced Usage](Advanced-Usage) - Custom implementations

---

## Quick Example

```php
use Grazulex\ApiRoute\Facades\ApiRoute;

// Version 1 - Deprecated, sunset planned
ApiRoute::version('v1', function () {
    Route::apiResource('users', UserController::class);
})
->deprecated('2025-06-01')
->sunset('2025-12-01');

// Version 2 - Current stable version
ApiRoute::version('v2', function () {
    Route::apiResource('users', UserController::class);
})->current();

// Version 3 - Beta/Preview
ApiRoute::version('v3', function () {
    Route::apiResource('users', UserController::class);
})->beta();
```

---

## Requirements

- **PHP:** 8.3+
- **Laravel:** 12.x | 13.x

---

## External Resources

- [GitHub Repository](https://github.com/Grazulex/laravel-apiroute)
- [Packagist](https://packagist.org/packages/grazulex/laravel-apiroute)
- [Issues & Discussions](https://github.com/Grazulex/laravel-apiroute/issues)
- [Changelog](https://github.com/Grazulex/laravel-apiroute/releases)

---

## RFC Standards

This package implements the following RFC standards:

| RFC | Description | Header |
|-----|-------------|--------|
| [RFC 8594](https://datatracker.ietf.org/doc/html/rfc8594) | The Sunset HTTP Header Field | `Sunset` |
| [RFC 9745](https://datatracker.ietf.org/doc/html/rfc9745) | The Deprecation HTTP Response Header Field | `Deprecation` (`@<unix-timestamp>` with `headers.deprecation_format` set to `rfc9745`) |
| [RFC 7231](https://datatracker.ietf.org/doc/html/rfc7231) | HTTP/1.1 Semantics | HTTP-date format of `Sunset` and, by default, `Deprecation` |
| [RFC 8288](https://datatracker.ietf.org/doc/html/rfc8288) | Web Linking | `Link` |

---

## License

The MIT License (MIT). Please see [License File](https://github.com/Grazulex/laravel-apiroute/blob/main/LICENSE.md) for more information.

## Author

Created by [Jean-Marc Strauven (@Grazulex)](https://github.com/Grazulex)

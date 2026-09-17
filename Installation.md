# Installation

This guide will help you install Laravel ApiRoute in your Laravel application.

---

## Requirements

Before installing, make sure your environment meets the following requirements:

| Requirement | Version |
|-------------|---------|
| PHP | 8.3+ |
| Laravel | 12.x \| 13.x |

---

## Install via Composer

Install the package using Composer:

```bash
composer require grazulex/laravel-apiroute
```

---

## Publish Configuration

Publish the configuration file to customize the package behavior:

```bash
php artisan vendor:publish --tag="apiroute-config"
```

This will create `config/apiroute.php` with all available options.

---

## Publish Migrations (Optional)

If you want to use the usage tracking feature, publish the migrations:

```bash
php artisan vendor:publish --tag="apiroute-migrations"
```

Then run the migrations:

```bash
php artisan migrate
```

---

## Service Provider

The package uses Laravel's auto-discovery, so the service provider is automatically registered.

If you have disabled auto-discovery, add the service provider manually to `config/app.php`:

```php
'providers' => [
    // ...
    Grazulex\ApiRoute\ApiRouteServiceProvider::class,
],
```

---

## Facade (Optional)

The `ApiRoute` facade is automatically registered. If needed, you can add it manually:

```php
'aliases' => [
    // ...
    'ApiRoute' => Grazulex\ApiRoute\Facades\ApiRoute::class,
],
```

---

## Verify Installation

Verify the installation by running:

```bash
php artisan api:status
```

You should see:

```
No API versions registered.
```

This confirms the package is installed correctly.

---

## Next Steps

- [Getting Started](Getting-Started) - Create your first API version
- [Configuration](Configuration) - Customize the package behavior

# admin-api/ — REST API (API Platform)

Entry point for the OAuth2-protected REST API. Uses `AdminAPIKernel` and API Platform 3.4+.

## Entry Point

`admin-api/index.php` boots `AdminAPIKernel` with its own cache dir (`var/cache/{env}/admin-api/`).

## Authentication

OAuth2 with client credentials flow:
- Token URL: `/admin-api/access_token`
- Create API clients via console command (required for integration tests)

## API Resources

Defined with PHP 8 attributes in `src/PrestaShopBundle/ApiPlatform/Resources/`:

```php
#[ApiResource(
    operations: [
        new Get(provider: CQRSProvider::class),
        new Put(processor: CQRSProcessor::class),
    ]
)]
class ApiClient { ... }
```

Operations map to CQRS commands/queries. Custom metadata classes (`CQRSGet`, etc.) connect API Platform operations to the domain layer.

## Configuration

```
app/config/admin-api/
├── config.yml          # Imports security + services, API Platform settings
├── routing.yml         # OAuth + API Platform routes
├── security.yml        # OAuth2 security config
└── services.yml        # API-specific services
```

API Platform config in `config.yml`: formats are JSON + JSON-LD + Multipart (file uploads).

## Infrastructure

Key directories under `src/PrestaShopBundle/ApiPlatform/`:
- `Encoder/`, `Normalizer/` — Custom serialization
- `Processor/`, `Provider/` — CQRS bridge (execute commands/queries from API requests)
- `Metadata/` — Custom metadata factories for resource/property mapping
- `OpenApi/` — OpenAPI schema generation

## Gotchas

- **API Platform config is loaded by all kernels** (in `config.yml`), but **routes are only accessible through `AdminAPIKernel`**. The other kernels have the config but not the routing.
- **Resources live in `src/`, not `admin-api/`.** The `admin-api/` directory is just the front controller entry point.
- **CQRS mapping is the bridge.** API operations don't hit controllers — they go through `CQRSProvider`/`CQRSProcessor` which dispatch domain queries/commands directly.

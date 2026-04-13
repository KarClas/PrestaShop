# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PrestaShop is an open-source e-commerce platform written in PHP (Symfony 6.4), JavaScript, Smarty/Twig templates, and SCSS. It is in an ongoing migration from a legacy ObjectModel architecture to modern Symfony/DDD patterns.

## Build & Development Commands

All commands work both inside Docker (auto-detected) and on bare metal.

```bash
# Docker environment
make docker-start          # Build + start containers (first time)
make docker-up             # Start containers (daily)
make docker-down           # Stop containers
make docker-sh             # Shell into PHP container as www-data

# Dependencies & cache
make composer              # Install PHP dependencies
make cc                    # Clear Symfony cache (required after service/config changes)

# Assets
make assets                # Build ALL assets (admin + front themes)
make admin-new-theme       # Build only new admin theme
make front-classic         # Build only classic front theme
make front-hummingbird     # Build only hummingbird front theme
```

### Access URLs (Docker)

- Frontend: http://localhost:8001
- Admin: http://localhost:8001/admin-dev
- MailDev: http://localhost:1080
- Admin login: `demo@prestashop.com` / `Correct Horse Battery Staple`

## Testing

```bash
# Full suites
make test-unit                      # PHPUnit unit tests
make test-integration               # PHPUnit integration tests (needs DB)
make test-integration-behaviour     # Behat BDD tests (needs DB)
make test-api-module                # API module integration tests

# Single test class/method
composer run unit-tests -- --filter=ClassName
composer run unit-tests -- --filter=ClassName::testMethodName
composer run integration-tests -- --filter=ClassName

# Stop on first failure
composer run unit-tests -- --stop-on-failure

# Single Behat suite
php -d date.timezone=UTC ./vendor/bin/behat -c tests/Integration/Behaviour/behat.yml --suite=product
```

Tests use `AdminKernel` as the kernel class. Integration tests require `composer create-test-db` first (the composer scripts handle this automatically).

## Code Quality

```bash
make cs-fixer              # PHP-CS-Fixer: auto-fix code style
make cs-fixer-dry          # PHP-CS-Fixer: dry run (check only)
make phpstan               # PHPStan level 5 static analysis
make scss-fixer            # Fix SCSS files across themes
make es-linter             # Fix ESLint issues across themes
```

### PHP-CS-Fixer Rules

Uses `@Symfony` ruleset with key overrides: `yoda_style: false`, `concat_space: one`, `phpdoc_align: left`, no `protected_to_private`, classes must use global namespace imports (`use` statements). PSR autoloading rule is disabled due to legacy code. Config: `.php-cs-fixer.dist.php`.

### PHPStan

Level 5, config: `phpstan.neon.dist`. Legacy ObjectModel classes (`Cookie`, `ObjectModel`, `Order`, `OrderInvoice`, `Product`) are registered as universal object crates (dynamic property access allowed). The `modules/` directory is excluded from analysis. Bootstrap: `.github/workflows/phpstan/autoload.php`.

## Branching Strategy

- `develop` — new features (compatible and incompatible)
- `8.x` (and other supported release branches) — bug fixes only
- Core files use OSL-3.0 license; module files use AFL-3.0

## Architecture Overview

PrestaShop runs three separate Symfony kernels from one codebase:

| Kernel | Entry point | Purpose | Cache dir |
|--------|------------|---------|-----------|
| `AdminKernel` | `admin-dev/index.php` | Back office | `var/cache/{env}/admin/` |
| `FrontKernel` | `index.php` | Storefront | `var/cache/{env}/front/` |
| `AdminAPIKernel` | `admin-api/index.php` | REST API (API Platform) | `var/cache/{env}/admin-api/` |

All inherit from abstract `AppKernel` (`app/AppKernel.php`).

**Gotcha: Each kernel has its own cache directory.** Clearing one does not clear the others. `make cc` clears all three.

### The Legacy-to-Modern Boundary

The codebase has two parallel systems:

- **Legacy**: `classes/` (ObjectModel subclasses with direct DB access), `controllers/` (legacy admin controllers), Smarty templates
- **Modern**: `src/Core/Domain/` (CQRS commands/queries), `src/Adapter/` (bridges legacy to modern), `src/PrestaShopBundle/` (Symfony controllers, forms, services)

New features should use the modern architecture. The `Adapter` layer exists to wrap legacy ObjectModel operations behind modern interfaces — do not call ObjectModel directly from Domain code.

### Key Directories

- `src/Core/Domain/{Entity}/` — CQRS: `Command/`, `CommandHandler/`, `Query/`, `QueryHandler/`, `QueryResult/`, `Exception/`
- `src/Adapter/{Entity}/` — Implementations that bridge legacy ObjectModel to CQRS handlers
- `src/PrestaShopBundle/Controller/Admin/` — Symfony controllers organized by admin menu: `Sell/`, `Configure/`, `Improve/`
- `classes/` — Legacy ObjectModel classes (Cart, Product, Order, etc.)
- `modules/` — Plugin modules (each with own composer.json, tests, assets)
- `config/` — Legacy config; `app/config/` — Symfony config (per-kernel: `admin/`, `front/`, `admin-api/`)

### Module System

Modules live in `modules/` and hook into the system via PrestaShop's hook mechanism. Each module can register Symfony services, provide API Platform resources, and override templates. Module files are licensed AFL-3.0.

## Config Gotchas

- **parameters.php is generated, not in git.** Install/setup scripts create it. A fallback in `set_parameters.php` provides dummy values so CI doesn't break.
- **Config loading is NOT merged.** Each kernel loads `config/{kernel}/config_{env}.yml` first; if missing, falls back to `config/config_{env}.yml`. Only one is loaded.
- **Admin folder auto-detection.** The kernel searches root-level folders for PHP files defining `PS_ADMIN_DIR`. If multiple match, alphabetical order wins with `index.php` prioritized.
- **Module services load only from active modules.** Translations load from all present modules. This matters during install.
- **`minimum-stability: dev`** in composer.json with `prefer-stable: true` — dev versions are allowed but stable preferred.
- **Feature flags in `.env`:** `PS_FF_FRONT_CONTAINER_V2=false` (new Symfony front is opt-in), `PS_FF_DEFAULT_THEME=hummingbird`.

## Docker Ports

| Port | Service |
|------|---------|
| 8001 | HTTP |
| 8002 | HTTPS |
| 3306 | MySQL 8.4 |
| 1080 | MailDev UI |
| 1025 | MailDev SMTP |

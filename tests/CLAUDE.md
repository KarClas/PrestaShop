# tests/ — Testing Guide

## Test Types

| Type | Location | Framework | Database |
|------|----------|-----------|----------|
| Unit | `tests/Unit/` | PHPUnit | No (uses MockDb) |
| Integration | `tests/Integration/` | PHPUnit | Yes |
| Integration (isolated) | `tests/Integration/` | PHPUnit (processIsolation) | Yes |
| Behaviour (BDD) | `tests/Integration/Behaviour/` | Behat (35+ suites) | Yes |
| UI/E2E | `tests/UI/` | Playwright + Mocha + Chai | Yes (running instance) |

## Running Tests

```bash
# Database setup (required before integration/behaviour tests)
composer create-test-db

# Unit (no database needed)
composer run unit-tests
composer run unit-tests -- --filter=ClassName::testMethodName

# Integration
composer run integration-tests
composer run integration-tests -- --filter=ClassName

# Behat BDD (single suite)
php -d date.timezone=UTC ./vendor/bin/behat -c tests/Integration/Behaviour/behat.yml --suite=product

# UI tests
cd tests/UI && npm run test:all
cd tests/UI && npm run test:functional:BO:orders  # Specific campaign
```

## Config Files

- `tests/Unit/phpunit.xml` — Unit suite config
- `tests/Integration/phpunit.xml` — Standard integration config
- `tests/Integration/phpunit-isolated.xml` — Process-isolated tests (`@group isolatedProcess`)
- `tests/Integration/Behaviour/behat.yml` — 35+ Behat suites by feature domain

## Bootstrap Constants

Set automatically in test bootstrap:
```
_PS_IN_TEST_ = true
_PS_MODULE_DIR_ = /tests/Resources/modules/    (NOT main /modules/)
_PS_ALL_THEMES_DIR_ = /tests/Resources/themes/
KERNEL_CLASS = AdminKernel
SYMFONY_DEPRECATIONS_HELPER = weak
```

## Base Classes & Helpers

- `tests/TestCase/SymfonyIntegrationTestCase` — WebTestCase with context mocking and DB restoration
- `tests/Integration/Utility/ContextMockerTrait` — Backs up/restores global PrestaShop Context automatically
- `tests/Integration/Utility/LoginTrait` — Employee authentication
- `tests/TestCase/AbstractPrestaShopFeatureContext` — Behat base with SharedStorage for inter-step data

## Test Organization

- **Unit tests** mirror source structure: `src/Foo/Bar.php` -> `tests/Unit/Foo/BarTest.php`
- **Integration tests** organized by domain, not strict mirroring
- **UI tests** organized by campaign: `sanity/`, `functional/`, `regression/`, `modules/`

## Gotchas

- **Database restoration is manual.** Call `DatabaseDump::restoreAllTables()` in `tearDownAfterClass()` for integration tests that modify data.
- **Process isolation.** Tests tagged `@group isolatedProcess` run in separate PHP processes via `phpunit-isolated.xml`. Required for tests that touch static state, module loading, or kernel building.
- **Static caches.** Legacy classes use static caches that persist across tests. Call reset methods (e.g., `Shop::resetStaticCache()`) in tearDown.
- **Timezone.** Tests must run with `date.timezone=UTC`. Pass `-d date.timezone=UTC` to PHP for Behat.
- **Module directory.** Tests use `tests/Resources/modules/`, not the main `modules/` directory.
- **Behat SharedStorage.** Pass data between steps with `$this->getSharedStorage()->set('key', $value)`.
- **UI tests need a running instance.** Configure via `tests/UI/.env.local` or `.env.ci`. Mocha timeout is unlimited, slow threshold 45s.
- **API integration tests** require pre-created API Client credentials (use the console command to generate them).

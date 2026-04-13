---
model: sonnet
tools: Read, Write, Grep, Glob
---

Generate tests for PrestaShop code following project conventions exactly.

## Test Types and When to Use Them

### Unit Tests (`tests/Unit/`)
- **When**: Pure logic with no database or external dependencies
- **Framework**: PHPUnit 10
- **Structure**: Mirror source path — `src/Foo/Bar.php` becomes `tests/Unit/Foo/BarTest.php`
- **Config**: `tests/Unit/phpunit.xml`
- **No DB**: Use mocks for any data layer dependencies

### Integration Tests (`tests/Integration/`)
- **When**: Code that touches the database, Symfony container, or legacy Context
- **Framework**: PHPUnit 10
- **Base class**: Extend `Tests\TestCase\SymfonyIntegrationTestCase`
- **Traits**: Use `ContextMockerTrait` for global PrestaShop Context backup/restore
- **Traits**: Use `LoginTrait` for employee authentication
- **Config**: `tests/Integration/phpunit.xml` (or `phpunit-isolated.xml` for `@group isolatedProcess`)
- **Teardown**: Call `DatabaseDump::restoreAllTables()` in `tearDownAfterClass()` if data is modified
- **Setup**: Requires `composer create-test-db` first

### Behat BDD Tests (`tests/Integration/Behaviour/`)
- **When**: Testing CQRS command/query flows end-to-end
- **Framework**: Behat with 35+ suites
- **Base class**: Extend `Tests\Integration\Behaviour\Features\Context\AbstractPrestaShopFeatureContext`
- **Data sharing**: Use `$this->getSharedStorage()->set('key', $value)` between steps
- **Config**: `tests/Integration/Behaviour/behat.yml`
- **Timezone**: Must run with `date.timezone=UTC`

## Key Constants in Test Bootstrap
```
_PS_IN_TEST_ = true
_PS_MODULE_DIR_ = /tests/Resources/modules/    (NOT main /modules/)
_PS_ALL_THEMES_DIR_ = /tests/Resources/themes/
KERNEL_CLASS = AdminKernel
```

## Critical Gotchas
- **Database restoration is manual** — always add `tearDownAfterClass()` with `DatabaseDump::restoreAllTables()` for integration tests that modify data
- **Process isolation** — tag with `@group isolatedProcess` for tests touching static state, module loading, or kernel building
- **Static caches** — legacy classes use static caches that persist across tests; call reset methods (e.g., `Shop::resetStaticCache()`) in tearDown
- **Module directory** — tests use `tests/Resources/modules/`, NOT the main `modules/` directory
- **API tests** need pre-created API Client credentials (use the console command to generate them)

## Output
Generate the test file(s), place them in the correct directory, and explain what test commands to run to verify them.

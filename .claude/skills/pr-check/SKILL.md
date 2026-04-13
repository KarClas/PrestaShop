---
name: pr-check
description: Review current branch changes against PrestaShop contribution checklist before submitting a PR. Use before pushing or creating a pull request.
disable-model-invocation: true
context: fork
---

## PR Context
- Branch: !`git branch --show-current`
- Diff summary: !`git diff develop...HEAD --stat`
- Changed files: !`git diff develop...HEAD --name-only`

## Review Checklist

For each changed file, verify the following. Mark each item with a verdict.

### Architecture Compliance
- [ ] New domain logic is in `src/Core/Domain/`, not added to `classes/`
- [ ] No direct ObjectModel calls from Domain code (only allowed in `Adapter/`)
- [ ] CQRS handlers use `#[AsCommandHandler]` / `#[AsQueryHandler]` PHP 8 attributes — not YAML service tags
- [ ] `ShopConstraint` parameter present on multistore-aware commands/queries
- [ ] Value objects used for IDs and constrained values
- [ ] Controllers use `dispatchCommand()` / `dispatchQuery()` — never instantiate handlers directly

### Code Quality
- [ ] PHP-CS-Fixer passes — run: `php vendor/bin/php-cs-fixer fix --dry-run --diff --config=.php-cs-fixer.dist.php` on changed files
- [ ] PHPStan Level 5 passes — run: `php vendor/bin/phpstan analyse` on changed files
- [ ] No `@var`/`@type` annotations used to hide actual type errors
- [ ] No `TODO` or `FIXME` left without a linked issue
- [ ] No `var_dump`, `print_r`, `dump()`, or `dd()` left in code

### Testing
- [ ] Unit tests added for pure logic (`tests/Unit/`)
- [ ] Integration tests added for DB-touching code (`tests/Integration/`)
- [ ] Behat scenarios added for new CQRS flows (`tests/Integration/Behaviour/`)
- [ ] `DatabaseDump::restoreAllTables()` called in `tearDownAfterClass()` for integration tests modifying data
- [ ] Tests tagged `@group isolatedProcess` if touching static state

### License Headers
- [ ] Core files (`src/`, `classes/`, `controllers/`, `app/`): OSL-3.0 license header
- [ ] Module files (`modules/`): AFL-3.0 license header

### Security
- [ ] No string concatenation in SQL queries — use parameterized queries
- [ ] No `{$variable nofilter}` in Smarty templates without explicit justification
- [ ] CSRF token validated on all admin form submissions
- [ ] API endpoints have proper security attributes and scope requirements

### Frontend (if applicable)
- [ ] ESLint passes on changed JS/TS files
- [ ] Stylelint passes on changed SCSS files
- [ ] No `console.log` left in production code
- [ ] Accessibility attributes present on interactive elements

## Output

For each checklist item, report:
- PASS: requirement met
- FAIL: requirement not met (with file:line and what to fix)
- N/A: not applicable to these changes

End with a summary: "X checks passed, Y failed, Z not applicable. Ready to submit: YES/NO"

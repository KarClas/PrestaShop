---
name: behat-scenario
description: Generate a Behat BDD scenario with feature file and context class for a PrestaShop CQRS domain flow. Use when adding behavioral tests for command/query handlers.
disable-model-invocation: true
---

Generate a Behat scenario for: $ARGUMENTS

## Step 1: Understand the Existing Setup

1. Read `tests/Integration/Behaviour/behat.yml` to find existing suites and their context classes
2. Read the CQRS Command or Query being tested from `src/Core/Domain/`
3. Look at existing feature files in `tests/Integration/Behaviour/Features/` for style reference

## Step 2: Create the Feature File

Place in `tests/Integration/Behaviour/Features/{Domain}/{feature-name}.feature`

Follow this format:
```gherkin
@restore-all-tables-before-feature
Feature: {Domain} - {description}
  As a BO user
  I need to be able to {action}
  In order to {business reason}

  Scenario: {Happy path description}
    Given {precondition using existing step definitions}
    When I {action matching CQRS command}
    Then {assertion on expected outcome}

  Scenario: {Error case description}
    Given {precondition}
    When I {action that should fail}
    Then I should get an error "{expected error message}"
```

## Step 3: Create or Extend the Context Class

Place in `tests/Integration/Behaviour/Features/Context/Domain/{Entity}FeatureContext.php`

```php
class {Entity}FeatureContext extends AbstractPrestaShopFeatureContext
{
    // Inject CommandBus and QueryBus via constructor
    // Use $this->getSharedStorage()->set() / ->get() for inter-step data
    // Use $this->getCommandBus()->handle() and $this->getQueryBus()->handle()
    // Catch exceptions and store them for "Then" assertion steps
}
```

## Step 4: Register in behat.yml

Add the new context class to the appropriate suite in `tests/Integration/Behaviour/behat.yml`. If a suite for this domain doesn't exist, create one following the existing pattern.

## Step 5: Verify

Run the scenario:
```bash
php -d date.timezone=UTC ./vendor/bin/behat -c tests/Integration/Behaviour/behat.yml --suite={suite-name} --tags={tag}
```

## Key Patterns
- Use `@restore-all-tables-before-feature` tag to auto-restore DB state
- SharedStorage keys should be descriptive: `last_{entity}_id`, `last_exception`
- Step definitions should be reusable across scenarios
- Error scenarios should catch exceptions in "When" step and assert in "Then" step

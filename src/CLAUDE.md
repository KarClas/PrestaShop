# src/ — Modern Symfony/DDD Layer

Three main areas: `Core/` (domain logic), `Adapter/` (legacy bridge), `PrestaShopBundle/` (Symfony integration).

## CQRS Pattern

Commands and queries are **plain data holders** in `Core/Domain/{Entity}/`. Handler **interfaces** live alongside them. Concrete handler **implementations** live in `Adapter/{Entity}/`.

```
src/Core/Domain/Address/
├── Command/DeleteAddressCommand.php        # Data holder
├── CommandHandler/DeleteAddressHandlerInterface.php  # Interface only
├── Query/GetAddressForEditing.php
├── QueryHandler/GetAddressForEditingHandlerInterface.php
└── Exception/AddressException.php

src/Adapter/Address/
├── CommandHandler/DeleteAddressHandler.php  # Implementation
├── QueryHandler/GetAddressForEditingHandler.php
└── AbstractAddressHandler.php              # Shared helpers
```

### Naming Conventions

- Command: `{Action}{Entity}Command` (e.g., `DeleteCombinationCommand`)
- Handler interface: `{Action}{Entity}HandlerInterface`
- Query: `Get{Entity}{Purpose}` (e.g., `GetProductAttributeGroups`)
- Exception: `{Entity}Exception` extends `DomainException`

### Handler Registration

Handlers use PHP 8 attributes for auto-registration (discovered by `CommandAndQueryRegisterPass`):

```php
#[AsCommandHandler]
final class DeleteAddressHandler extends AbstractAddressHandler implements DeleteAddressHandlerInterface
{
    public function handle(DeleteAddressCommand $command): void { ... }
}
```

**Two registration paths exist:** `#[AsCommandHandler]`/`#[AsQueryHandler]` attributes (preferred) or manual YAML with `messenger.message_handler` tag (legacy).

## Adapter Layer — Legacy Bridge

Adapters call legacy `ObjectModel` classes directly and wrap results in modern value objects.

**Pattern — abstract base handler provides helpers:**
```php
// Abstract handler provides getAddress(), deleteAddress() etc.
abstract class AbstractAddressHandler { ... }

// Concrete handler extends abstract + implements domain interface
class DeleteAddressHandler extends AbstractAddressHandler implements DeleteAddressHandlerInterface { ... }
```

**Gotcha — ID validation after load:**
```php
$address = new Address($addressId->getValue());
if ($address->id !== $addressId->getValue()) {
    throw new AddressNotFoundException(); // ObjectModel silently returns empty on bad ID
}
```

## Value Objects

Every domain ID and constraint must be a value object with constructor validation:

```php
class ProductId {
    public function __construct(int $productId) {
        $this->assertIntegerIsGreaterThanZero($productId);
        $this->productId = $productId;
    }
}
```

Commands accept raw ints/strings but wrap them immediately. Query results use generic value objects like `Money` from `Core/Domain/QueryResult/`.

## Exception Hierarchy

All domain exceptions follow: `CoreException` > `DomainException` > `{Entity}Exception` > `{Entity}NotFoundException`. Error codes are constants on exception classes, not standardized globally.

## PrestaShopBundle

### Controllers

Extend `PrestaShopAdminController` (which extends Symfony's `AbstractController`). Key methods:
- `dispatchCommand()` / `dispatchQuery()` — execute CQRS
- `presentGrid()` — render grid views
- Must override `getSubscribedServices()` to declare dependencies

Context objects are auto-injected: `EmployeeContext`, `ShopContext`, `LanguageContext`.

### Forms

Admin forms extend `TranslatorAwareType`. The `CommandBuilder` pattern in `Core/Form/IdentifiableObject/CommandBuilder/` auto-maps form data to command objects.

### Grid System

Implement `AbstractFilterableGridDefinitionFactory` with: `getId()`, `getName()`, `getColumns()`, `getFilters()`, `getActions()`. Traits available: `BulkDeleteActionTrait`, `DeleteActionTrait`. Modules can modify grids via `actionDefineGrid` hook.

## Multistore

Commands and queries require `ShopConstraint $shopConstraint` parameter everywhere. Not optional.

## Service Configuration

- Environment-specific: `services_dev.yml`, `services_prod.yml`, `services_test.yml`
- Service IDs are `snake_case`
- `PrestaShopExtension::prepend()` modifies framework config before normal loading — changes affect all services

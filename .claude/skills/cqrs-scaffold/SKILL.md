---
name: cqrs-scaffold
description: Scaffold a new CQRS domain entity with Command, Query, Handler interfaces, Adapter implementations, and exceptions following PrestaShop conventions. Use when creating a new domain entity or adding CQRS operations to an existing entity.
disable-model-invocation: true
---

Scaffold a new CQRS domain entity for: $ARGUMENTS

## Step 1: Read Reference Pattern

Read an existing well-structured entity for reference. Good examples:
- `src/Core/Domain/Address/` — simple CRUD entity
- `src/Core/Domain/Product/` — complex entity with many operations

Understand the naming conventions and file structure before generating.

## Step 2: Create Domain Layer (`src/Core/Domain/{Entity}/`)

Create these files:

### Value Object
- `ValueObject/{Entity}Id.php` — ID value object extending appropriate base, with `assertIntegerIsGreaterThanZero()` in constructor

### Commands
- `Command/Add{Entity}Command.php` — plain data holder, constructor accepts raw types and wraps in value objects. Include `ShopConstraint` parameter.
- `Command/Edit{Entity}Command.php` — with `{Entity}Id` as first parameter
- `Command/Delete{Entity}Command.php` — with `{Entity}Id` as first parameter

### Command Handler Interfaces
- `CommandHandler/Add{Entity}HandlerInterface.php` — `handle(Add{Entity}Command): {Entity}Id`
- `CommandHandler/Edit{Entity}HandlerInterface.php` — `handle(Edit{Entity}Command): void`
- `CommandHandler/Delete{Entity}HandlerInterface.php` — `handle(Delete{Entity}Command): void`

### Queries
- `Query/Get{Entity}ForEditing.php` — with `{Entity}Id` parameter
- `QueryHandler/Get{Entity}ForEditingHandlerInterface.php`
- `QueryResult/Editable{Entity}.php` — immutable result object

### Exceptions
- `Exception/{Entity}Exception.php` — extends `PrestaShop\PrestaShop\Core\Domain\Exception\DomainException`
- `Exception/{Entity}NotFoundException.php` — extends `{Entity}Exception`
- `Exception/CannotAdd{Entity}Exception.php` — extends `{Entity}Exception`
- `Exception/CannotUpdate{Entity}Exception.php` — extends `{Entity}Exception`
- `Exception/CannotDelete{Entity}Exception.php` — extends `{Entity}Exception`

## Step 3: Create Adapter Layer (`src/Adapter/{Entity}/`)

### Abstract Base Handler (if needed)
- `Abstract{Entity}Handler.php` — shared helper methods like `get{Entity}()` with ID validation:
```php
protected function get{Entity}({Entity}Id $id): \{LegacyClass}
{
    $entity = new \{LegacyClass}($id->getValue());
    if ($entity->id !== $id->getValue()) {
        throw new {Entity}NotFoundException($id);
    }
    return $entity;
}
```

### Handler Implementations
- `CommandHandler/Add{Entity}Handler.php` — `#[AsCommandHandler]`, extends abstract, implements interface
- `CommandHandler/Edit{Entity}Handler.php` — `#[AsCommandHandler]`
- `CommandHandler/Delete{Entity}Handler.php` — `#[AsCommandHandler]`
- `QueryHandler/Get{Entity}ForEditingHandler.php` — `#[AsQueryHandler]`

## Step 4: Verify

- All handler implementations use `#[AsCommandHandler]` or `#[AsQueryHandler]` PHP 8 attributes
- No `use` of ObjectModel classes in `Core/Domain/` files
- All files have OSL-3.0 license header
- Value objects validate constraints in constructors
- Commands include `ShopConstraint` where applicable

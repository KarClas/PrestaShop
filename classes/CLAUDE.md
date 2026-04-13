# classes/ — Legacy ObjectModel Layer

~64 ORM classes extending `ObjectModel`. This is the legacy persistence layer — new features should use the CQRS pattern in `src/` instead, with adapters bridging to these classes.

## ObjectModel Pattern

```php
class AddressCore extends ObjectModel
{
    public static $definition = [
        'table' => 'address',
        'primary' => 'id_address',
        'fields' => [
            'id_country' => ['type' => self::TYPE_INT, 'validate' => 'isUnsignedId', 'required' => true],
            'alias'      => ['type' => self::TYPE_STRING, 'validate' => 'isGenericName', 'size' => 32],
            // ...
        ],
    ];
}
```

## Naming Convention — Core/Override Split

Legacy classes use a two-tier naming system:
- `classes/Address.php` defines `AddressCore`
- `override/classes/Address.php` defines `Address extends AddressCore`

The autoloader resolves `Address` to the override if it exists, otherwise falls back to `AddressCore`. This lets merchants customize behavior without modifying core files.

**This pattern does NOT apply to modules** — module main classes use their plain name.

## Directory Organization

```
classes/
├── *.php                  # ~64 top-level ObjectModel classes
├── controller/            # Admin/Front controller base classes
├── module/                # Module base classes (Module.php, PaymentModule)
├── db/                    # Database abstraction (Db, DbQuery)
├── form/                  # Form helpers
├── product/               # Product-related (SpecificPrice, etc.)
├── order/                 # Order-related
├── stock/                 # Stock management
├── tax/                   # Tax calculation
├── shop/                  # Multistore (Shop, ShopGroup, ShopUrl)
├── cache/                 # Cache backends
├── log/                   # Logging
└── pdf/                   # PDF generation
```

## Key Classes

- `Cart`, `Product`, `Order`, `Customer`, `Category`, `Carrier` — core commerce entities
- `Configuration` — key-value store for settings (accessed via `Configuration::get()`)
- `Db` — database abstraction, accessed via `Db::getInstance()`
- `Context` — global singleton holding current cart, customer, employee, shop, language, currency
- `Tools` — utility class (request params, string helpers, redirects)
- `Validate` — input validation methods

## Gotchas

- **Dynamic properties allowed.** PHPStan treats `Cookie`, `ObjectModel`, `Order`, `OrderInvoice`, and `Product` as universal object crates. These classes use `__get`/`__set` magic methods.
- **Static caches everywhere.** Many classes cache data in static properties. In tests, call `Shop::resetStaticCache()` and similar methods in tearDown.
- **ObjectModel silently returns empty on bad ID.** When you `new Product($id)` with an invalid ID, you get an object with `id = null` instead of an exception. Always verify: `if ($obj->id !== $expectedId)`.
- **`$definition` drives everything.** The `$definition` array controls table mapping, field validation, multilang support, and multishop support. Missing fields here = invisible to ORM.
- **PSR autoloading disabled in CS-Fixer.** These classes use non-PSR naming (`AddressCore` in `Address.php`), so the `psr_autoloading` fixer rule is turned off project-wide.

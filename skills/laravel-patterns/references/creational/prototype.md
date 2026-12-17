# Prototype

Create a new object by cloning an existing configured object when copying its setup is clearer or cheaper than reconstructing it.

## When it fits

Use deliberate cloning for independent query variants or an expensive configured value. Prefer ordinary construction when setup is cheap. Do not clone live connections, clients, or identity-bearing entities and assume the copy is independent.

## Laravel example

The application supplies a `Document` Eloquent model. Clone the scoped base query before adding independent filters:

```php
use App\Models\Document;

$base = Document::query()->where('account_id', $accountId);

$published = (clone $base)
    ->whereNotNull('published_at')
    ->count();

$drafts = (clone $base)
    ->whereNull('published_at')
    ->count();
```

Eloquent's builder clone also clones its underlying query builder. This does not imply every nested object in any PHP clone becomes independent.

## Tradeoffs and failure behavior

PHP cloning is shallow unless `__clone()` deliberately copies referenced objects. Review mutable nested state and resource ownership. Cloning a query does not execute it or snapshot database rows.

For a new Eloquent record based on another record, inspect `replicate()` and explicitly decide which attributes and relationships to copy. A plain `clone $model` retains identity-bearing state and is not a safe generic duplication operation. Neither cloning nor replication grants permission to duplicate records or media.

## Verify

Change one copy and verify the original's observable behavior remains unchanged. For record duplication, verify identity, unique fields, relationship ownership, storage policy, and lifecycle events.

## Public references

- [PHP object cloning](https://www.php.net/manual/en/language.oop5.cloning.php)
- [Laravel model replication](https://laravel.com/docs/13.x/eloquent#replicating-models)
- [Upstream Prototype](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/Prototype)

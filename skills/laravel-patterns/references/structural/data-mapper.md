# Data Mapper

Translate between persistence records and domain objects that do not save or query themselves.

## When it fits

Use it when a persistence-independent domain model is a concrete requirement, or when integrating with an existing mapper-based subsystem. Eloquent follows Active Record: models combine data with persistence behavior. Do not add a mapper to every Eloquent model to enforce an unrelated architecture.

## Laravel example

The example application has a `documents` table with `id`, `account_id`, and `title`. Laravel's database connection performs persistence while the snapshot remains a plain immutable object:

```php
namespace App\Documents;

use Illuminate\Database\ConnectionInterface;

readonly class DocumentSnapshot
{
    public function __construct(
        public int $id,
        public string $title,
    ) {}
}

class DocumentMapper
{
    public function __construct(
        protected ConnectionInterface $database,
    ) {}

    public function find(int $accountId, int $id): ?DocumentSnapshot
    {
        $row = $this->database->table('documents')
            ->where('account_id', $accountId)
            ->where('id', $id)
            ->first();

        return $row === null ? null : new DocumentSnapshot($row->id, $row->title);
    }

    public function update(int $accountId, DocumentSnapshot $document): int
    {
        return $this->database->table('documents')
            ->where('account_id', $accountId)
            ->where('id', $document->id)
            ->update(['title' => $document->title]);
    }
}
```

Bind the intended connection in the service provider. The caller interprets the update result according to its concurrency and absence contract; zero affected rows can also mean unchanged values on some databases.

## Tradeoffs and failure behavior

Query-builder writes bypass Eloquent model events, casts, observers, and automatic timestamps. Explicitly preserve any lifecycle the domain requires. Real aggregate writes may need transactions, version checks, and an identity map; do not build those speculatively for a read-only snapshot.

Mapping external HTTP payloads is an [Adapter](adapter.md) boundary, not automatically a full persistence Data Mapper architecture.

## Verify

Exercise round-trip persistence, account scope, absence, unchanged writes, and the selected concurrency policy against the real database. Check required lifecycle effects instead of assuming Eloquent runs them.

## Public references

- [Laravel query builder](https://laravel.com/docs/13.x/queries)
- [Laravel Eloquent models](https://laravel.com/docs/13.x/eloquent)
- [Upstream Data Mapper](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/DataMapper)

# Repository

Expose domain-oriented access to persisted objects through a boundary whose consumers do not need to know the storage representation.

## When it fits

Use it for an existing persistence-independent aggregate, a genuine interchangeable storage boundary, or a cohesive retrieval policy shared by callers. Eloquent models, custom builders, scopes, and dedicated query classes already solve many Laravel retrieval needs. Avoid a generic CRUD repository around every model or an interface with one method solely to hide Eloquent.

## Laravel example

This uses `DocumentSnapshot` from [Data Mapper](../structural/data-mapper.md). The application supplies an Eloquent `Document` model with `account_id`, `published_at`, and `title` fields. A named query boundary returns a domain value rather than exposing its builder:

```php
namespace App\Documents;

use App\Models\Document;

interface DocumentRepository
{
    public function findPublished(int $accountId, int $id): ?DocumentSnapshot;
}

class EloquentDocumentRepository implements DocumentRepository
{
    public function findPublished(int $accountId, int $id): ?DocumentSnapshot
    {
        $document = Document::query()
            ->where('account_id', $accountId)
            ->whereNotNull('published_at')
            ->find($id);

        return $document === null
            ? null
            : new DocumentSnapshot($document->getKey(), $document->title);
    }
}
```

Bind the interface only when that domain boundary is required. In an ordinary Eloquent feature, a `GetPublishedDocument` query or model scope may express exactly the same policy with less machinery.

## Tradeoffs and failure behavior

The contract must retain access scope, absence semantics, pagination, and necessary transaction behavior. Do not let implementations return unbounded collections or perform hidden writes. Avoid duplicating filters and includes already owned by shared query classes.

Returning a builder makes the caller aware of the storage API; that can be a valid query seam, but is a different promise from a persistence-independent repository. A fake repository must preserve the same domain behavior.

## Verify

Exercise real retrieval, account isolation, publication filtering, and absence. Run shared contract cases across implementations only when multiple implementations actually exist.

## Public references

- [Laravel Eloquent](https://laravel.com/docs/13.x/eloquent)
- [Upstream Repository](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/More/Repository)

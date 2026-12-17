# Iterator

Traverse a sequence without exposing or materializing its whole representation.

## When it fits

Use PHP `iterable`, generators, Laravel lazy collections, or Eloquent's ordered chunking methods before implementing an iterator protocol yourself. A normal collection is fine for a small bounded list.

## Laravel example

The application supplies `Document` and an indexer whose `put()` replaces a document by ID. Process rows in ID order without loading the whole result:

```php
use App\Contracts\DocumentIndexer;
use App\Models\Document;

$indexer = app(DocumentIndexer::class);

foreach (Document::query()->where('account_id', $accountId)->lazyById(500) as $document) {
    $indexer->put((string) $document->getKey(), [
        'title' => $document->title,
    ]);
}
```

This runs in the caller's current process. For long imports or exports, [page jobs](../paginated-api-imports.md) can bound worker occupancy as well as memory.

## Tradeoffs and failure behavior

Lazy iteration is not a database snapshot or a retry checkpoint. Mutating the ordering key while iterating can skip or repeat work. Preserve access scope and choose an ordering-safe strategy for the actual joins and predicates.

Calling `all()`, `collect()`, `sort()`, or another materializing operation later can defeat laziness. Database cursors may still be affected by driver buffering; measure real memory and consider chunked lazy retrieval. Avoid per-row relation queries and unbounded retained output.

## Verify

Cover page boundaries, sparse IDs, failure partway through traversal, and changes allowed during processing. Measure queries and memory separately from correctness fixtures.

## Public references

- [Laravel lazy Eloquent iteration](https://laravel.com/docs/13.x/eloquent#chunking-using-lazy-collections)
- [PHP generators](https://www.php.net/manual/en/language.generators.overview.php)
- [Upstream Iterator](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Iterator)

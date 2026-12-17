# Decorator

Wrap an object with another implementation of the same contract to add behavior without changing callers.

## When it fits

Use it for caching, instrumentation, or another independently composable behavior around a stable service. A normal method is simpler when the behavior is mandatory and inseparable from the service itself. Reuse existing Laravel middleware or SDK hooks when those already own the effect.

## Laravel example

This uses `CatalogGateway` and the immutable `CatalogEntry` from [Adapter](adapter.md). `sourceId` identifies the provider connection, including its owning account; the caller still enforces authorization.

```php
namespace App\Catalog;

use Illuminate\Contracts\Cache\Repository;

class CachedCatalogGateway implements CatalogGateway
{
    public function __construct(
        protected CatalogGateway $inner,
        protected Repository $cache,
        protected int $sourceId,
    ) {}

    public function find(string $id): CatalogEntry
    {
        return $this->cache->remember(
            "catalog:{$this->sourceId}:{$id}",
            300,
            fn (): CatalogEntry => $this->inner->find($id),
        );
    }
}
```

Compose the decorator at the source-selection boundary or use the container's `extend()` mechanism when the scope is known there. Consumers keep depending on `CatalogGateway`. Never resolve that same decorated binding recursively from its own factory.

## Tradeoffs and failure behavior

The cache key must include every input affecting the result, including locale or version if relevant. Define acceptable staleness, invalidation, and storage privacy. A cache outage may fail the call unless an explicit recovery policy says otherwise. It must not turn an upstream failure into an invented success.

Decorator order matters: instrumentation outside caching observes cache hits, while instrumentation inside observes only actual provider calls. Preserve result and exception contracts. Do not retain account-specific decorators in a singleton shared by unrelated accounts.

## Verify

Exercise the same contract through the real service and decorator. Check repeated reads, source isolation, invalidation or expiry, and exception propagation. Test order when more than one decorator is composed.

## Public references

- [Laravel extending bindings](https://laravel.com/docs/13.x/container#extending-bindings)
- [Laravel cache](https://laravel.com/docs/13.x/cache)
- [Upstream Decorator](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Decorator)

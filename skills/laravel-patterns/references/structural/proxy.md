# Proxy

Expose the same contract as another object while controlling when or how the real object is accessed.

## When it fits

Use it for measured lazy construction, a deliberate access boundary, or remote indirection. Prefer normal constructor injection if construction is cheap. A [Decorator](decorator.md) adds behavior; a proxy primarily controls access or realization, although implementations can overlap.

## Laravel example

This uses `CatalogGateway` and `CatalogEntry` from [Adapter](adapter.md). A provider can supply a closure that builds the expensive real gateway only if it is used:

```php
namespace App\Catalog;

use Closure;

class DeferredCatalogGateway implements CatalogGateway
{
    protected ?CatalogGateway $resolved = null;

    public function __construct(
        protected Closure $resolve,
    ) {}

    public function find(string $id): CatalogEntry
    {
        $this->resolved ??= ($this->resolve)();

        return $this->resolved->find($id);
    }
}
```

The supplied closure returns a `CatalogGateway`. It belongs to in-memory composition; do not serialize the proxy or closure into an ordinary queued job. Resolve its service from stable job identifiers instead.

## Tradeoffs and failure behavior

Construction failure occurs at first use, which can move errors later in the request. Cache the real object only for a lifetime compatible with its credentials and account scope. This proxy does not cache results or add authorization; preserve both explicitly where required.

PHP lazy-object facilities vary by version. Do not require them merely to implement this portable PHP 8.2 example.

## Verify

Confirm unused proxies do not build the underlying service, repeated calls use the intended lifetime, and construction or provider exceptions remain visible. Exercise authorization through the real owning boundary.

## Public references

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Upstream Proxy](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Proxy)

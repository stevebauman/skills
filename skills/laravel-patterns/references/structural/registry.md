# Registry

Keep a named set of available implementations when runtime extension is part of the application contract.

## When it fits

Laravel managers and driver extension hooks already provide registries for their domains. Use a small typed registry for a genuine plugin point not owned by those systems. For a fixed pair of choices, an enum and [Simple Factory](../creational/simple-factory.md) are usually easier to inspect.

## Laravel example

This uses `Renderer` from [Simple Factory](../creational/simple-factory.md). Register trusted builders during application boot, then inject the registry into consumers:

```php
namespace App\Rendering;

use Closure;
use InvalidArgumentException;

class RendererRegistry
{
    protected array $builders = [];

    public function register(string $name, Closure $builder): void
    {
        $this->builders[$name] = $builder;
    }

    public function make(string $name): Renderer
    {
        if (! isset($this->builders[$name])) {
            throw new InvalidArgumentException("Unknown renderer [{$name}].");
        }

        return ($this->builders[$name])();
    }
}
```

For example, register `html` with `fn () => new HtmlRenderer`. The registry creates a product on each `make()` call; it does not promise product caching. Decide whether re-registration replaces or rejects an entry; this example deliberately replaces it.

## Tradeoffs and failure behavior

Avoid static global registries that leak between tests or jobs. Bound registration to trusted extensions, define initialization order, and fail unknown names instead of selecting an unrelated default. Do not load class names or executable builders directly from untrusted input.

A focused renderer registry has a domain contract. A universal registry consulted for every dependency becomes [Service Locator](../more/service-locator.md).

## Verify

Exercise registration, replacement policy, unknown names, the product's return contract, and the actual boot path. Check state isolation when the registry is reused in a long-lived process.

## Public references

- [Laravel service providers](https://laravel.com/docs/13.x/providers)
- [Laravel Manager API](https://api.laravel.com/docs/13.x/Illuminate/Support/Manager.html)
- [Upstream Registry](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Registry)

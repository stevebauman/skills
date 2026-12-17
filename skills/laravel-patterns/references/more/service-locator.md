# Service Locator

Find dependencies through a central lookup rather than receiving them explicitly. Recognize this pattern so it does not spread hidden dependencies through application services.

## When it fits

Laravel's container is appropriate at composition boundaries: providers, framework entry points, and factories that choose a known service. Prefer constructor injection in reusable domain services. Injecting the entire container or calling `app()` throughout business methods makes dependencies harder to see and substitute.

## Laravel example

This provider composes `RenderDocument` from [Dependency Injection](../structural/dependency-injection.md) with an existing renderer binding. Container lookup stays in the composition root:

```php
namespace App\Providers;

use App\Documents\RenderDocument;
use App\Rendering\Renderer;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;

class DocumentServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(RenderDocument::class, function (Application $app): RenderDocument {
            return new RenderDocument($app->make(Renderer::class));
        });
    }
}
```

Laravel can automatically construct this particular class once `Renderer` is bound, so the explicit closure is illustrative rather than required. `RenderDocument` itself receives its renderer and has no container dependency.

## Tradeoffs and failure behavior

A universal service locator hides missing bindings until a branch executes. It can also pull request-scoped services into long-lived consumers. Do not introduce a parallel static service registry next to Laravel's container.

A [Registry](../structural/registry.md) for a named domain extension point has a narrower purpose than a universal dependency lookup. Laravel facade calls follow the framework's normal container-backed convention; assess the real ownership and testing seam rather than banning them categorically.

## Verify

Exercise the provider's owning runtime and failure for missing required configuration. Check that reusable services expose their important dependencies and that lifetime choices remain compatible.

## Public references

- [Laravel service providers](https://laravel.com/docs/13.x/providers)
- [PSR-11 recommended container usage](https://www.php-fig.org/psr/psr-11/)
- [Upstream Service Locator](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/More/ServiceLocator)

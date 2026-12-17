# Dependency Injection

Supply collaborators to an object instead of having it discover or construct them internally. The constructor makes reusable dependencies visible; invocation arguments carry the current operation's input.

## When it fits

Use ordinary constructor injection for services and Laravel's supported method injection at entry points such as queued job handlers. Concrete classes can be injected without creating an interface for each one. An interface is useful for a real interchangeable boundary.

## Laravel example

This uses the renderer types from [Simple Factory](../creational/simple-factory.md). Laravel can build `RenderDocument` once the application binds the renderer contract:

```php
namespace App\Documents;

use App\Rendering\Renderer;

class RenderDocument
{
    public function __construct(
        protected Renderer $renderer,
    ) {}

    public function handle(string $body): string
    {
        return $this->renderer->render($body);
    }
}
```

In an existing service provider's `register()` method:

```php
use App\Rendering\HtmlRenderer;
use App\Rendering\Renderer;

$this->app->bind(Renderer::class, HtmlRenderer::class);
```

Pass invocation input to `handle()`. Bind primitive configuration at the composition boundary when a constructor needs it; do not hide request or account lookup inside a reusable service.

## Tradeoffs and failure behavior

Binding and lifetime are separate decisions. See [Container lifetimes](../container-lifetimes.md) before retaining mutable collaborators. A missing required binding should fail visibly. Injecting the whole container into a service usually turns visible dependencies into [Service Locator](../more/service-locator.md).

Laravel does not automatically inject arbitrary extra parameters into every callback or listener method. Use the supported injection seam for the actual entry point.

## Verify

Exercise a real caller through the container and substitute only the boundary under test. Check the owning runtime registers the provider and configuration; successful manual construction alone does not prove activation.

## Public references

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Upstream Dependency Injection](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/DependencyInjection)

# Factory Method

Let a subclass supply a product while the parent owns the workflow that uses it.

## When it fits

Use it for an established extension lifecycle whose subclasses genuinely need different products. A [Simple Factory](simple-factory.md) selects products directly; Factory Method makes product creation an overridable step. Prefer constructor injection when only the dependency changes and inheritance adds no shared workflow.

## Laravel example

This example uses the renderer contract and products defined in [Simple Factory](simple-factory.md). The application supplies the surrounding publishing lifecycle; here the parent only demonstrates the fixed document preparation step.

```php
namespace App\Publishing;

use App\Rendering\HtmlRenderer;
use App\Rendering\Renderer;

abstract class DocumentPublisher
{
    public function prepare(string $body): string
    {
        return $this->renderer()->render(trim($body));
    }

    abstract protected function renderer(): Renderer;
}

class HtmlDocumentPublisher extends DocumentPublisher
{
    protected function renderer(): Renderer
    {
        return new HtmlRenderer;
    }
}
```

Laravel managers use overridable driver-creation methods as a familiar creation extension point. An application should extend its existing manager before adding a parallel factory hierarchy.

## Tradeoffs and failure behavior

The parent must own a real invariant, not incidental shared syntax. Keep construction free of network effects. A failure to create the product should surface instead of substituting an unrelated default. Do not assume the product is cached; document its lifetime separately.

This creation hook can be part of [Template Method](../behavioral/template-method.md), but the patterns answer different questions: who creates the product versus who fixes the algorithm's steps.

## Verify

Exercise the parent workflow with each concrete creator. Confirm the invariant and product behavior both survive extension. Avoid tests that reach into the protected factory method.

## Public references

- [Laravel Manager API](https://api.laravel.com/docs/13.x/Illuminate/Support/Manager.html)
- [Upstream Factory Method](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/FactoryMethod)

# Bridge

Separate two independently varying dimensions so adding one does not require a subclass for every combination.

## When it fits

Consider a bridge when report types and rendering formats, or message types and delivery mechanisms, both vary independently. One varying algorithm generally needs [Strategy](../behavioral/strategy.md). Do not invent a second dimension merely to justify this structure.

## Laravel example

This uses `Renderer` from [Simple Factory](../creational/simple-factory.md). Report subclasses supply content; injected renderers supply the independent format.

```php
namespace App\Reports;

use App\Rendering\Renderer;

abstract class Report
{
    public function __construct(
        protected Renderer $renderer,
    ) {}

    public function render(): string
    {
        return $this->renderer->render($this->content());
    }

    abstract protected function content(): string;
}

class InventorySummary extends Report
{
    protected function content(): string
    {
        return 'Inventory summary';
    }
}
```

The fixed text stands in for the application's scoped summary query. Compose `InventorySummary` with either renderer instead of introducing `HtmlInventorySummary`, `TextInventorySummary`, and another family for every report.

## Tradeoffs and failure behavior

Keep the interface between dimensions stable. If certain reports cannot use certain formats, express that capability instead of advertising every combination. Preserve query authorization and bounded data retrieval inside real reports. The bridge itself adds no retry or transaction semantics.

## Verify

Exercise supported report/renderer combinations and unsupported capabilities. A change to one dimension should not require unrelated changes to the other.

## Public references

- [Laravel dependency injection](https://laravel.com/docs/13.x/container)
- [Upstream Bridge](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Bridge)

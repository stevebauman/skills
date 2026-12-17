# Simple Factory

Put object-selection logic in one injectable factory when several callers need the same choice.

## When it fits

Use it when a format, provider, or capability determines which concrete object to create. Constructor injection is sufficient when each consumer always uses one implementation. Laravel's container or an existing driver manager may already own selection.

## Laravel example

This complete example selects a document renderer. Laravel's `e()` helper escapes the plain text used by the HTML renderer.

```php
namespace App\Rendering;

enum Format: string
{
    case Text = 'text';
    case Html = 'html';
}

interface Renderer
{
    public function render(string $text): string;
}

class TextRenderer implements Renderer
{
    public function render(string $text): string
    {
        return $text;
    }
}

class HtmlRenderer implements Renderer
{
    public function render(string $text): string
    {
        return '<p>'.e($text).'</p>';
    }
}

class RendererFactory
{
    public function make(Format $format): Renderer
    {
        return match ($format) {
            Format::Text => new TextRenderer,
            Format::Html => new HtmlRenderer,
        };
    }
}
```

Inject `RendererFactory` into the caller and call `make($format)->render($body)`. Validate an external format before constructing the enum. If renderers have container-resolved dependencies, inject them into the factory or resolve them in the provider's composition code.

## Tradeoffs and failure behavior

An exhaustive match makes a new format an explicit change. Avoid a fallback that silently renders a different format. Do not accept arbitrary class names from input. Creation and reuse are separate decisions: a factory can return fresh objects or existing instances under a documented lifetime.

Eloquent model factories primarily build test and seed data; they do not require a runtime object-selection factory for every model. Compare [Factory Method](factory-method.md), [Abstract Factory](abstract-factory.md), and [Static Factory](static-factory.md) before adding machinery.

## Verify

Exercise each supported format through a real caller, including HTML escaping and unsupported input. Test the behavior that differs between products rather than only asserting class names.

## Public references

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Laravel Eloquent factories](https://laravel.com/docs/13.x/eloquent-factories)
- [Upstream Simple Factory](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/SimpleFactory)

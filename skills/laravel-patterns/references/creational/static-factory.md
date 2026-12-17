# Static Factory

Select and create a product through a static method. This can be convenient when construction is pure and has no replaceable dependencies.

## When it fits

Use sparingly for deterministic construction. An injectable [Simple Factory](simple-factory.md) is easier to substitute when products depend on services or configuration. A static named constructor such as `fromArray()` creates one type from a named input shape; it is related construction vocabulary, not necessarily a factory selecting several product types.

## Laravel example

This uses the complete renderer products from [Simple Factory](simple-factory.md):

```php
namespace App\Rendering;

class StaticRendererFactory
{
    public static function make(Format $format): Renderer
    {
        return match ($format) {
            Format::Text => new TextRenderer,
            Format::Html => new HtmlRenderer,
        };
    }
}
```

The call is `StaticRendererFactory::make(Format::Html)->render($body)`. It does not use Laravel facade swapping or container resolution merely because its API is static.

## Tradeoffs and failure behavior

Avoid resolving hidden mutable configuration inside the method. Return the declared product contract and let unsupported cases fail explicitly. Moving network clients, credentials, or account selection into a static factory usually makes ordinary dependency injection clearer.

## Verify

Exercise every supported product's output and invalid input at its boundary. If callers need to fake construction itself, reconsider an injectable factory.

## Public references

- [PHP static methods](https://www.php.net/manual/en/language.oop5.static.php)
- [Upstream Static Factory](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/StaticFactory)

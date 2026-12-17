# Template Method

Fix the order of an algorithm in a parent method and let subclasses implement specific steps.

## When it fits

Use it when an established base class genuinely owns a shared lifecycle with stable extension hooks. Prefer composition when independent steps vary separately. Do not add a base class merely because two methods contain similar syntax.

## Laravel example

This small formatter fixes trimming before format-specific wrapping. It illustrates the extension mechanics; a production base class needs a stronger shared responsibility than this example alone.

```php
namespace App\Formatting;

abstract class DocumentFormatter
{
    public function format(string $body): string
    {
        return $this->wrap(trim($body));
    }

    abstract protected function wrap(string $body): string;
}

class HtmlDocumentFormatter extends DocumentFormatter
{
    protected function wrap(string $body): string
    {
        return '<p>'.e($body).'</p>';
    }
}
```

Laravel's framework base classes often expose lifecycle hooks. Follow the actual owning class's hooks rather than replacing its lifecycle. [Factory Method](../creational/factory-method.md) can be one hook when product construction varies.

## Tradeoffs and failure behavior

Protected hooks make customization possible, but public workflow methods remain overridable in this library. Document which lifecycle must be preserved and verify subclasses through that public entry point. Do not assume inheritance enforces the invariant automatically.

Keep unexpected exceptions visible. A shared parent should not catch arbitrary failures and let subclasses appear successful. If subclasses repeatedly skip or reverse the parent's steps, the proposed shared lifecycle probably does not exist.

## Verify

Exercise the public template with each concrete implementation, including escaping and failure behavior. Avoid reflection or direct tests of protected hooks.

## Public references

- [PHP abstract classes](https://www.php.net/manual/en/language.oop5.abstract.php)
- [Upstream Template Method](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/TemplateMethod)

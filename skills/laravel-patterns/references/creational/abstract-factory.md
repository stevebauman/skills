# Abstract Factory

Create a compatible family of products through one contract so callers cannot accidentally mix families.

## When it fits

Use it when related products must agree, such as an encoder and validator for one document format. A single varying product usually needs only a [Simple Factory](simple-factory.md) or injected strategy. Do not group unrelated services merely because they share configuration.

## Laravel example

The renderer types come from [Simple Factory](simple-factory.md). The example application supplies `DocumentValidator` and `HtmlDocumentValidator`, which validate the renderer's output. Only the HTML family is shown; another family implements the same factory contract.

```php
namespace App\Publishing;

use App\Rendering\HtmlRenderer;
use App\Rendering\Renderer;
use App\Validation\DocumentValidator;
use App\Validation\HtmlDocumentValidator;

interface DocumentComponents
{
    public function renderer(): Renderer;

    public function validator(): DocumentValidator;
}

class HtmlDocumentComponents implements DocumentComponents
{
    public function renderer(): Renderer
    {
        return new HtmlRenderer;
    }

    public function validator(): DocumentValidator
    {
        return new HtmlDocumentValidator;
    }
}
```

Bind `DocumentComponents` in a Laravel service provider or compose it explicitly at the format-selection boundary. The consumer uses both products from the same family.

## Tradeoffs and failure behavior

Every family must implement every product role. If some roles are optional capabilities, a single broad factory may misrepresent the domain. Adding a product role changes all families, so reserve this structure for a stable relationship. Do not cache source-specific families across unrelated accounts or jobs.

## Verify

Use each factory's products together through a real rendering and validation call. Cover invalid output and unsupported families. Creating two objects with compatible class names is insufficient evidence that their semantics agree.

## Public references

- [Laravel interface bindings](https://laravel.com/docs/13.x/container#binding-interfaces-to-implementations)
- [Upstream Abstract Factory](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/AbstractFactory)

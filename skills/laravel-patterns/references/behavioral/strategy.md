# Strategy

Give interchangeable algorithms the same interface and let a caller receive the appropriate one. The caller owns the operation; the strategy owns the varying algorithm.

## When it fits

Use it when the same operation has real alternatives, such as document encoding, search ranking, or provider-specific delivery. Laravel drivers and explicit constructor injection are familiar ways to select an implementation. Keep a small conditional when the choices are trivial and local. Do not invent an interface for hypothetical implementations.

## Laravel example

These independent label-normalization strategies use Laravel's string utilities. The caller selects the normalizer; the pipeline applies one algorithm at a time.

```php
namespace App\Text;

use Illuminate\Support\Str;

interface TextNormalizer
{
    public function normalize(string $text): string;
}

class SlugNormalizer implements TextNormalizer
{
    public function normalize(string $text): string
    {
        return Str::slug($text);
    }
}

class TitleNormalizer implements TextNormalizer
{
    public function normalize(string $text): string
    {
        return Str::title(trim($text));
    }
}

class NormalizeLabel
{
    public function __construct(
        protected TextNormalizer $normalizer,
    ) {}

    public function handle(string $label): string
    {
        return $this->normalizer->normalize($label);
    }
}
```

Use `new NormalizeLabel(new SlugNormalizer)` for explicit composition, or bind `TextNormalizer` through the application's service provider when one choice is the configured default. A Laravel Manager is useful for a genuine named-driver lifecycle; it is unnecessary for two local objects.

## Tradeoffs and failure behavior

All implementations must honor the same input, output, and failure contract. A slug is not automatically unique; preserve the application's collision handling where identifiers require uniqueness. Keep tenant configuration out of a process-wide cached strategy. For remote providers, expose capability differences deliberately rather than having unsupported strategies silently succeed.

Strategy replaces an algorithm. [Adapter](../structural/adapter.md) translates an incompatible interface; [Decorator](../structural/decorator.md) adds behavior around the same interface.

## Verify

Run representative inputs through each real strategy and exercise the caller's selection path. Check unsupported configuration and exception propagation. Faking the selected strategy tests delegation, not its algorithm.

## Public references

- [Laravel container bindings](https://laravel.com/docs/13.x/container#binding-basics)
- [Laravel string helpers](https://laravel.com/docs/13.x/strings)
- [Upstream Strategy](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Strategy)

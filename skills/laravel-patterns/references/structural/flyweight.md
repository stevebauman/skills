# Flyweight

Share immutable intrinsic data across many objects while keeping each object's changing context outside the shared value.

## When it fits

Consider it when profiling shows many repeated, materially expensive immutable values, such as report styles or parsed templates. A few small objects rarely justify a cache. A single container singleton and a family of shared flyweights solve different lifetime and identity questions.

## Laravel example

A large report can reuse these two immutable style values. The enum bounds the factory's retained keys; row values and account context are never stored in a style.

```php
namespace App\Reports;

enum StyleName: string
{
    case Heading = 'heading';
    case Body = 'body';
}

readonly class ColumnStyle
{
    public function __construct(
        public bool $bold,
        public string $alignment,
    ) {}
}

class ColumnStyles
{
    protected array $styles = [];

    public function get(StyleName $name): ColumnStyle
    {
        return $this->styles[$name->value] ??= match ($name) {
            StyleName::Heading => new ColumnStyle(true, 'left'),
            StyleName::Body => new ColumnStyle(false, 'left'),
        };
    }
}
```

Inject `ColumnStyles` into the report writer. Choose its lifetime deliberately; the factory's bounded memory can be reused within one report or process without retaining report rows.

## Tradeoffs and failure behavior

Readonly properties do not make nested mutable objects deeply immutable. Keep intrinsic values free of mutable caller data. An unbounded cache of user-supplied keys can consume more memory than the duplication it replaces. Sharing template definitions does not authorize sharing rendered customer content.

## Verify

Check output across different row contexts and confirm shared values cannot be mutated. Measure retained memory and cache cardinality against realistic reports before claiming a performance benefit.

## Public references

- [PHP readonly properties](https://www.php.net/manual/en/language.oop5.properties.php#language.oop5.properties.readonly-properties)
- [Upstream Flyweight](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Flyweight)

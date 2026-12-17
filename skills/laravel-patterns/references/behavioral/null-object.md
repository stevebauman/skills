# Null Object

Represent an intentionally absent optional behavior with an object honoring the normal contract.

## When it fits

Use it when doing nothing is a valid, explicitly selected outcome, such as optional progress output. Prefer a framework or library null implementation where available. Keep a nullable result when absence itself is meaningful to the caller.

## Laravel example

Laravel applications already use PSR logging contracts. A preview renderer can accept a logger, while a caller deliberately selects `NullLogger` for a preview whose optional diagnostics should be discarded:

```php
namespace App\Previews;

use Psr\Log\LoggerInterface;

class PreviewDiagnostics
{
    public function __construct(
        protected LoggerInterface $logger,
    ) {}

    public function rendered(int $sectionCount): void
    {
        $this->logger->debug('Preview rendered.', ['sections' => $sectionCount]);
    }
}
```

```php
use App\Previews\PreviewDiagnostics;
use Psr\Log\NullLogger;

$diagnostics = new PreviewDiagnostics(new NullLogger);
$diagnostics->rendered(3);
```

Alternatively, register a contextual binding for this optional diagnostic consumer. Do not replace the application's general logger merely to suppress one optional effect.

## Tradeoffs and failure behavior

Missing credentials, unsupported required capabilities, and failed persistence are not optional behavior. A null object must not hide those failures. A missing database row should not become a fabricated domain entity. Explicit selection keeps “disabled by intent” distinct from “broken at runtime.”

## Verify

Exercise callers with the real and null implementations. Confirm the optional effect can disappear without changing required business outcomes, and required failures still surface.

## Public references

- [PSR-3 logging and NullLogger](https://www.php-fig.org/psr/psr-3/)
- [Laravel contextual bindings](https://laravel.com/docs/13.x/container#contextual-binding)
- [Upstream Null Object](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/NullObject)

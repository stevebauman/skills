# Facade

Offer a focused entry point to a subsystem so callers do not coordinate its internal steps themselves.

## When it fits

Use a domain service or action when callers repeatedly coordinate the same subsystem lifecycle. A facade should reduce meaningful coupling; wrapping one trivial call in another class rarely helps.

The classic Facade pattern and Laravel facades are different concepts. Laravel's facade classes provide a static-looking API to container services. That service may be a subsystem facade, but extending Laravel's `Facade` class does not by itself establish the classic pattern.

## Laravel example

This subsystem entry point uses `Renderer` from [Simple Factory](../creational/simple-factory.md) and a filesystem supplied by the application. Its caller chooses an authorized, run-specific artifact path.

```php
namespace App\Publishing;

use App\Rendering\Renderer;
use Illuminate\Contracts\Filesystem\Filesystem;
use RuntimeException;

class PublishReport
{
    public function __construct(
        protected Renderer $renderer,
        protected Filesystem $files,
    ) {}

    public function handle(string $path, string $body): string
    {
        $contents = $this->renderer->render($body);

        if (! $this->files->put($path, $contents)) {
            throw new RuntimeException('The report could not be stored.');
        }

        return $path;
    }
}
```

The boolean check handles the filesystem contract's real failure result. A disk configured to throw can instead raise its storage exception. See [Fakes](../fakes.md) for adding a Laravel facade only when that API is useful.

## Tradeoffs and failure behavior

A facade does not make database and external effects atomic. Adding delivery, indexing, or notifications requires an explicit lifecycle and independent retries where appropriate. Keep failure visible and avoid turning the facade into a catch-all service for unrelated operations.

## Verify

Exercise the entry point's outcome, storage failure, path ownership, and repeated invocation. Test each important subsystem contract separately; mocking everything beneath the facade cannot establish end-to-end behavior.

## Public references

- [Laravel facades](https://laravel.com/docs/13.x/facades)
- [Laravel filesystem write failures](https://laravel.com/docs/13.x/filesystem#failed-writes)
- [Upstream Facade](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Facade)

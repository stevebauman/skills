# Pool

Lease expensive reusable resources from a bounded collection and return them when work finishes.

## When it fits

Consider a pool only after measuring repeated resource construction, such as browser sessions or external connections. Reuse the driver's or runtime's existing pool first. Pooling ordinary PHP value objects usually adds bookkeeping without a useful saving. Laravel's `Http::pool()` groups concurrent HTTP requests; it is not a general object-leasing pool.

## Laravel example

The application supplies `BrowserPool` and `BrowserSession`. Its pool owns a maximum size, acquisition deadline, health checks, and safe reset-or-discard behavior on release. A worker leases rather than serializes the live session:

```php
namespace App\Rendering;

use App\Browser\BrowserPool;

class RenderPreview
{
    public function __construct(
        protected BrowserPool $pool,
    ) {}

    public function handle(string $html): string
    {
        $browser = $this->pool->acquire();

        try {
            return $browser->render($html);
        } finally {
            $this->pool->release($browser);
        }
    }
}
```

Register the pool with a lifetime matching the resource owner. A container singleton is local to that process; it does not bound the total resource count across all workers.

## Tradeoffs and failure behavior

Release must reset cookies, credentials, temporary files, and other caller state or discard the session. Returning a poisoned resource creates failures for later callers. Bound acquisition waits and total resources, and define shutdown cleanup. Do not hide the original operation's failure behind an unrelated cleanup failure without an explicit reporting policy.

## Verify

Exercise acquisition failure, exhaustion, exceptions during work, and reuse after release. Check isolation across successive accounts and measure the aggregate resource count across processes.

## Public references

- [Laravel HTTP request pooling](https://laravel.com/docs/13.x/http-client#request-pooling)
- [PHP finally](https://www.php.net/manual/en/language.exceptions.php)
- [Upstream Pool](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/Pool)

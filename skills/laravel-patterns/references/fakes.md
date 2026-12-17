# Fakes

Test the application's normal flow while replacing the boundary that would send a message, write a remote object, or call another system.

## When it fits

Start with Laravel's `Http::fake()`, `Bus::fake()`, `Queue::fake()`, `Storage::fake()`, `Mail::fake()`, or `Notification::fake()` when they own the boundary. Fake only the jobs or events the test intends to intercept.

A custom fake is useful when the application already has a service contract whose behavior callers need to exercise in several tests. It can store data or record effects in memory and expose assertions. Avoid adding a new service layer merely to create a fake.

Use a mock for an exact interaction or a particular failure. A fake is a small working implementation; adding switches for every possible provider error usually makes it harder to understand.

## Shape

Suppose an application already indexes documents through this contract:

```php
namespace App\Contracts;

interface DocumentIndexer
{
    public function put(string $id, array $document): void;
}
```

Its fake retains the latest document for each ID, matching the contract's replacement behavior:

```php
namespace App\Testing;

use App\Contracts\DocumentIndexer;
use PHPUnit\Framework\Assert as PHPUnit;

class DocumentIndexerFake implements DocumentIndexer
{
    protected array $documents = [];

    public function put(string $id, array $document): void
    {
        $this->documents[$id] = $document;
    }

    public function assertIndexed(string $id, array $document): void
    {
        PHPUnit::assertArrayHasKey($id, $this->documents);
        PHPUnit::assertSame($document, $this->documents[$id]);
    }

    public function assertNothingIndexed(): void
    {
        PHPUnit::assertSame([], $this->documents);
    }
}
```

Register it before resolving the consumer:

```php
use App\Contracts\DocumentIndexer;
use App\Testing\DocumentIndexerFake;

$fake = new DocumentIndexerFake;

app()->instance(DocumentIndexer::class, $fake);

app(DocumentIndexer::class)->put('document-1', ['title' => 'Getting started']);

$fake->assertIndexed('document-1', ['title' => 'Getting started']);
```

This illustrates the binding. In a feature test, call the real application entry point instead of invoking `put()` directly. Use a Laravel application test case so bindings and test doubles are reset between tests.

## Optional facade API

If the service already has a facade, `fake()` can swap its container binding just like Laravel's own fakes:

```php
namespace App\Facades;

use App\Contracts\DocumentIndexer;
use App\Testing\DocumentIndexerFake;
use Illuminate\Support\Facades\Facade;

class DocumentIndex extends Facade
{
    public static function fake(): DocumentIndexerFake
    {
        static::swap($fake = new DocumentIndexerFake);

        return $fake;
    }

    protected static function getFacadeAccessor(): string
    {
        return DocumentIndexer::class;
    }
}
```

Call `DocumentIndex::fake()` before the application resolves a consumer. A consumer that has already retained a real service will still hold that object; replacing the binding cannot rewrite its properties. See [Container lifetimes](container-lifetimes.md).

For development, choose an appropriate driver such as `array` or `log` when that is part of the service's normal configuration. Keep test replacement explicit rather than introducing a separate `fake_enabled` flag.

## Failure and fidelity

Fake the external boundary, not the behavior being tested. To test an HTTP client's parsing, normalization, authentication handling, and pagination, keep the real client and fake HTTP responses. To test a controller's delegation, replacing its action may be appropriate.

Do not turn off all events or jobs if some of them produce the state the test asserts. An intercepted dispatch does not establish that a worker can serialize, run, and complete the job.

Keep a custom fake faithful to its public contract, including replacement semantics and return types. It need not reproduce a provider's network or persistence engine. Use shared contract checks when divergence between the real implementation and fake would be costly.

## Verify

Exercise a real caller and assert its result plus the expected boundary effect. Verify no unintended request escapes the HTTP fake. Cover a representative error with a mock or HTTP response fixture while retaining the real error-handling code.

## Public references

- [Laravel mocking and fakes](https://laravel.com/docs/13.x/mocking)
- [Laravel HTTP client testing](https://laravel.com/docs/13.x/http-client#testing)
- [Laravel facade swaps](https://api.laravel.com/docs/13.x/Illuminate/Support/Facades/Facade.html#method_swap)

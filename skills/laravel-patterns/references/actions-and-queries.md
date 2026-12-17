# Actions and queries

A controller, command, and queued job may all need to perform the same operation. Give that operation one home so its callers share the same business behavior.

## When it fits

Use an action for a named operation with business effects, such as publishing a document or scheduling an export. Use a query for retrieving or preparing information without changing business state. Returning a value does not make an operation a query.

This separation does not require separate databases, a command bus, event sourcing, or a full CQRS architecture. Follow the application's existing organization. A method on an owning model or service may already be the right home.

Avoid extracting every line of CRUD into a new class. Introduce an operation when its domain responsibility, shared callers, or orchestration benefits from a clear boundary.

## Shape

Put reusable dependencies in the constructor and invocation-specific inputs in a typed public `handle()` method. Resolve the class through Laravel's container so dependency injection and test replacements use the same path.

The example application supplies `Document`, including its `account_id` and nullable `published_at` fields. Authorization happens at the caller's established boundary; account scoping alone does not grant permission.

```php
namespace App\Actions\Documents;

use App\Models\Document;

class PublishDocument
{
    public function handle(Document $document): Document
    {
        if ($document->published_at !== null) {
            return $document;
        }

        $document->update(['published_at' => now()]);

        return $document;
    }
}
```

A read operation can return a page of results without materializing every matching row:

```php
namespace App\Queries\Documents;

use App\Models\Document;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;

class GetPublishedDocuments
{
    public function handle(int $accountId): LengthAwarePaginator
    {
        return Document::query()
            ->where('account_id', $accountId)
            ->whereNotNull('published_at')
            ->orderByDesc('id')
            ->paginate(50);
    }
}
```

Laravel can inject either class into a caller. Explicit resolution works too:

```php
use App\Actions\Documents\PublishDocument;
use App\Queries\Documents\GetPublishedDocuments;

$document = app(PublishDocument::class)->handle($document);
$documents = app(GetPublishedDocuments::class)->handle($accountId);
```

Keep reusable query construction on the established Eloquent builder or query object. An operation that returns results should not become a second implementation of filtering, includes, authorization, or pagination already owned elsewhere.

## Optional `run()` and `fake()` API

If the application uses [DirectoryTree Runnable](https://github.com/DirectoryTree/Runnable), add its trait to a class with `handle()`:

```php
namespace App\Actions\Documents;

use App\Models\Document;
use DirectoryTree\Runnable\Runnable;

class PublishDocument
{
    use Runnable;

    public function handle(Document $document): Document
    {
        if ($document->published_at !== null) {
            return $document;
        }

        $document->update(['published_at' => now()]);

        return $document;
    }
}
```

Call `PublishDocument::run($document)`. Runnable executes synchronously through the container; it does not enqueue work. Existing base classes may share the trait, but inheritance is not required. The plain and Runnable versions above are alternatives.

In a Laravel application test, register a fake before exercising the caller:

```php
use App\Actions\Documents\PublishDocument;

$fake = PublishDocument::fake($document);

$result = PublishDocument::run($document);

expect($result)->toBe($document);

$fake->shouldHaveReceived('handle')->once()->with($document);
```

This demonstrates substitution. In a feature test, exercise the route, command, or job that calls the action. Test the real action separately without faking it. Runnable fakes are Mockery-backed; distinguish them from working service fakes described in [Fakes](fakes.md).

## Failure and concurrency

Let unexpected exceptions reach the caller. Put transaction boundaries around the business change that must be atomic, and dispatch dependent effects after commit where required.

The early return in `PublishDocument` avoids an ordinary repeat update; it does not serialize concurrent publishers or guarantee a notification is sent once. Add the existing transaction, conditional write, lock, or provider idempotency mechanism when that invariant matters.

Queries should preserve access rules regardless of whether a controller, export, or background job invokes them. Keep per-call input out of reusable instance properties, especially if a class may be shared by the container.

## Verify

Exercise a real caller and assert the observable result. Cover access scope, meaningful input branches, failure rollback, and retry behavior when relevant. A fake proves the caller delegates correctly; it does not prove the operation itself works.

## Public references

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Laravel database transactions](https://laravel.com/docs/13.x/database#database-transactions)
- [DirectoryTree Runnable](https://github.com/DirectoryTree/Runnable)

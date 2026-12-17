# Command

Represent an operation as an object so its invoker does not need to know how the operation is performed. The object can be executed now or carried to another runtime.

## When it fits

Laravel actions, queued jobs, and Artisan command handlers express different parts of this idea. An action owns reusable business behavior; a queued job carries work to a worker; an Artisan command exposes a console entry point. A method named `handle()` does not itself imply asynchronous execution.

Use a command object when invocation, payload, retry, scheduling, or reuse deserves a boundary. Call an existing method directly when there is no useful boundary. See [Actions and queries](../actions-and-queries.md) for synchronous operations.

## Laravel example

The application supplies a `Document` model and the `DocumentIndexer::put(string $id, array $document)` contract used by [Fakes](../fakes.md).

```php
namespace App\Jobs;

use App\Contracts\DocumentIndexer;
use App\Models\Document;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class IndexDocument implements ShouldQueue
{
    use Queueable;

    public function __construct(
        public int $documentId,
    ) {}

    public function handle(DocumentIndexer $indexer): void
    {
        $document = Document::query()->findOrFail($this->documentId);

        $indexer->put((string) $document->getKey(), [
            'title' => $document->title,
        ]);
    }
}
```

Call `IndexDocument::dispatch($document->getKey())` from an authorized entry point. Call `afterCommit()` on the pending dispatch when the job depends on a surrounding database transaction. The worker resolves the indexer at execution time; the payload contains a stable identifier.

## Tradeoffs and failure behavior

The example reads the latest document state, rather than a snapshot captured at dispatch. Decide which contract is intended. Define whether a deleted document should fail or terminate as an expected no-op. Preserve tenant ownership when resolving the identifier.

Queue delivery can repeat. The indexer must replace the document or use another idempotent operation, and any independent effects need their own retry contract. Confirm the chosen queue has workers and compatible timeout and retry settings. Do not serialize clients or closures as ordinary job payloads.

Undo is optional. A business operation involving remote effects generally needs an explicit compensating action rather than assuming a database rollback can undo it.

## Verify

Exercise dispatch from a real caller and run the real handler separately. Cover repeat delivery, deletion, access scope, provider failure, and transaction timing where relevant. A bus fake does not prove a worker can execute the command.

## Public references

- [Laravel queued jobs](https://laravel.com/docs/13.x/queues)
- [Laravel Artisan commands](https://laravel.com/docs/13.x/artisan)
- [Upstream Command](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Command)

# Observer

Let interested consumers react to something that happened without making the producer call every consumer directly.

## When it fits

Use Laravel events and listeners for domain reactions, and Eloquent observers for behavior that genuinely applies to every matching model lifecycle event. Keep flow-specific orchestration in its owning action. Do not use events merely to hide a required call sequence.

## Laravel example

The application supplies a `DocumentPublished` event carrying a public `documentId`, a `Document` model, and the indexer contract used by [Fakes](../fakes.md). Constructor dependencies are resolved when Laravel constructs this queued listener:

```php
namespace App\Listeners;

use App\Contracts\DocumentIndexer;
use App\Events\DocumentPublished;
use App\Models\Document;
use Illuminate\Contracts\Queue\ShouldQueue;

class IndexPublishedDocument implements ShouldQueue
{
    public bool $afterCommit = true;

    public function __construct(
        protected DocumentIndexer $indexer,
    ) {}

    public function handle(DocumentPublished $event): void
    {
        $document = Document::query()->findOrFail($event->documentId);

        $this->indexer->put((string) $document->getKey(), [
            'title' => $document->title,
        ]);
    }
}
```

Register or discover the listener through the application's established event configuration. Dispatch the event only when publication actually occurs. The after-commit property keeps the queued reaction dependent on a successful transaction commit.

## Tradeoffs and failure behavior

Listeners can run later, fail, retry, or run in a different order. The example indexes current state; decide whether stale events should be ignored, reconcile the latest state, or carry a version. Define deletion and unpublication behavior too. Avoid dispatching the same reaction from both an observer and a domain event.

After-commit dispatch is not an atomic transaction between the database and queue broker. Durable delivery requirements may need the existing outbox or reconciliation mechanism. Do not add a new one without that operating case.

## Verify

Exercise the real state transition and listener discovery. Cover rollback, duplicate delivery, later state changes, and permanent failure. Faking the event establishes dispatch intent, not that the reaction ran.

## Public references

- [Laravel events](https://laravel.com/docs/13.x/events)
- [Laravel model observers](https://laravel.com/docs/13.x/eloquent#observers)
- [Upstream Observer](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Observer)

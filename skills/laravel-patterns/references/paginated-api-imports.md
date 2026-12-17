# Paginated API imports

Fetch and import one remote page per job. Each job releases its worker after a bounded amount of work, and the next job carries the provider's continuation cursor.

## When it fits

Use this when an API exposes a paginated dataset that may exceed one worker's memory or execution budget. Other jobs can use the worker between pages, and a retry repeats a page rather than the whole import.

A synchronous request is reasonable for a small, durably bounded response. A lazy HTTP iterator can bound memory, but consuming every page inside one job still holds the worker for the entire import.

## Shape

Keep credentials and live clients out of the job payload. Serialize stable source identifiers and the cursor, then resolve the client while handling the job.

The example application supplies:

- `CatalogClient::page(int $sourceId, ?string $cursor)`, which returns one page with `items` and a nullable `nextCursor`. It normalizes the provider's response and throws on unsuccessful requests.
- `CatalogItem`, with `source_id`, `external_id`, and `name` fields. A unique database index on `(source_id, external_id)` enforces the provider identity within a source.
- The caller's established authorization and source ownership checks.

```php
namespace App\Jobs;

use App\Models\CatalogItem;
use App\Services\CatalogClient;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportCatalogPage implements ShouldQueue
{
    use Queueable;

    public int $timeout = 60;

    public int $tries = 5;

    public function __construct(
        public int $sourceId,
        public ?string $cursor = null,
    ) {}

    public function handle(CatalogClient $client): void
    {
        $page = $client->page($this->sourceId, $this->cursor);

        foreach ($page->items as $item) {
            CatalogItem::query()->updateOrCreate(
                [
                    'source_id' => $this->sourceId,
                    'external_id' => (string) $item['id'],
                ],
                ['name' => $item['name']],
            );
        }

        if ($page->nextCursor !== null) {
            $this->prependToChain(new static(
                sourceId: $this->sourceId,
                cursor: $page->nextCursor,
            ));
        }
    }
}
```

Dispatch the first page with `ImportCatalogPage::dispatch($sourceId)`. `Queueable` supports adding a continuation during execution; the worker dispatches the next chained job after the current job succeeds.

The cursor, rather than the number of returned items, determines whether another page exists. An empty page can still have a continuation. Normalize the provider's terminal value to `null`, preserve valid cursors such as `'0'`, and handle repeated or expired cursors according to its documented contract.

The timeout and attempt values above are illustrative. Size the page against measured provider latency, per-row queries and side effects, payload size, and the worker's available memory.

## Completion and entity work

When the application already tracks an import lifecycle, put its completion job after the first page in a chain:

```php
use App\Jobs\CompleteCatalogImport;
use App\Jobs\ImportCatalogPage;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new ImportCatalogPage($sourceId),
    new CompleteCatalogImport($importId),
])->dispatch();
```

`CompleteCatalogImport` is the application's existing completion transition, not a framework class. Each page prepends its continuation ahead of that transition. Appending would put the next page after completion.

For expensive, independently retryable entity work, a page can dispatch a bounded batch of entity jobs instead of processing entities inline. Advance the cursor only when that page's required entity work has settled. Define whether failures stop the import, remain retryable, or produce a completed-with-errors outcome. A batch's `finally` callback also runs after failures, so reaching it does not mean every entity succeeded. A nested entity batch must participate in the same completion dependency; returning from the page-fetch job alone is insufficient.

Do not put every page or entity in one growing in-memory array before dispatch. With page size `P` and `N` items, retrieval requires roughly `ceil(N / P)` page jobs; optional per-entity jobs add about `N` more. Estimate both costs before choosing the extra fan-out.

## Failure and recovery

Writes must tolerate a page being delivered again after a partial failure. Stable provider identities and a unique index protect row identity; model events, notifications, and other effects need their own retry-safe behavior. `updateOrCreate()` alone does not guarantee an effect happens once.

Use the existing per-source exclusivity mechanism if overlapping runs can corrupt state. Job uniqueness or overlap middleware on an individual page does not automatically own the whole import across all continuations.

Chaining does not make page writes and next-job publication one atomic transaction. For imports requiring durable recovery from a lost continuation, retain a checkpoint in the existing import lifecycle and reconcile unfinished runs. Cursor expiry may require a fresh run or a provider-supported checkpoint. Do not claim exactly-once processing.

Honor provider rate limits at the scope they actually share, such as an API account. Queue releases and rate-limit delays consume time and can consume attempts; align attempts or a retry deadline with the intended import duration. Keep the job timeout below the connection's retry window or visibility timeout, with a margin for the worker to stop. Verify the selected queue is consumed in the owning runtime.

Publish a successful sync checkpoint only when the application's required completion condition holds. Cancellation, permanent failure, and a disabled source must also terminate continuations through the established lifecycle.

## Verify

Exercise the real client with fake HTTP pages. Cover an empty page with a next cursor, the final page, partial writes followed by redelivery, a provider error, rate limiting, and cancellation when supported. Verify completion waits for the last required work unit. A test with `Bus::fake()` proves dispatch shape, not worker execution or recovery.

## Public references

- [Laravel job chaining](https://laravel.com/docs/13.x/queues#job-chaining)
- [Laravel job batching](https://laravel.com/docs/13.x/queues#job-batching)
- [Laravel job rate limiting](https://laravel.com/docs/13.x/queues#rate-limiting)
- [Laravel HTTP error handling](https://laravel.com/docs/13.x/http-client#error-handling)
- [Laravel upserts and unique indexes](https://laravel.com/docs/13.x/eloquent#upserts)

# Sequential exports

Generate a large export in bounded page jobs, then assemble the final artifact after every required page succeeds.

## When it fits

Use this when producing the entire file in one request or job can exceed a runtime or memory budget. Sequential pages also limit database pressure and make ordering explicit.

For a small, durably bounded export, one synchronous response or queued job may be enough. Independent pages can run in parallel when the query, storage, ordering, and operational budget support it. Sequential processing is a choice, not a requirement for all exports.

## Shape

Capture the export's selection criteria when it starts. Pass the same scope, ordering, columns, and formatting to every page. Use a stable keyset when available rather than offsets over changing data.

The example application supplies:

- `CatalogItem`, with numeric `id` and `source_id` columns plus the exported attributes.
- `ExportPageWriter::write(string $exportId, int $page, Collection $rows)`, which replaces a deterministic page artifact and records its ordered completion only after storage succeeds. It uses the export's configured disk and formatting.
- `AssembleCatalogExport`, which assembles the ordered pages through the same export lifecycle.

```php
namespace App\Jobs;

use App\Models\CatalogItem;
use App\Services\ExportPageWriter;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ExportCatalogPage implements ShouldQueue
{
    use Queueable;

    protected const PAGE_SIZE = 1000;

    public function __construct(
        public string $exportId,
        public int $sourceId,
        public int $upperId,
        public int $afterId = 0,
        public int $page = 1,
    ) {}

    public function handle(ExportPageWriter $writer): void
    {
        $rows = CatalogItem::query()
            ->where('source_id', $this->sourceId)
            ->where('id', '>', $this->afterId)
            ->where('id', '<=', $this->upperId)
            ->orderBy('id')
            ->limit(static::PAGE_SIZE)
            ->get(['id', 'name']);

        $writer->write($this->exportId, $this->page, $rows);

        if ($rows->count() === static::PAGE_SIZE) {
            $this->prependToChain(new static(
                exportId: $this->exportId,
                sourceId: $this->sourceId,
                upperId: $this->upperId,
                afterId: $rows->last()->getKey(),
                page: $this->page + 1,
            ));
        }
    }
}
```

An exact multiple of the page size produces a final empty page. The writer must deliberately handle it without duplicate headings or data. This keeps termination independent of a separate count query.

Capture an upper bound with the same scope, then start the chain:

```php
use App\Jobs\AssembleCatalogExport;
use App\Jobs\ExportCatalogPage;
use App\Models\CatalogItem;
use Illuminate\Support\Facades\Bus;

$upperId = CatalogItem::query()
    ->where('source_id', $sourceId)
    ->max('id') ?? 0;

Bus::chain([
    new ExportCatalogPage($exportId, $sourceId, $upperId),
    new AssembleCatalogExport($exportId),
])->dispatch();
```

Each page prepends its successor ahead of assembly. The chain carries only the next page and finalizer rather than a list that grows with the total row count. For a bounded, known page count, a prebuilt chain or an established workflow package may already be the clearest application seam.

An ID upper bound excludes ordinary later inserts; it does not freeze existing rows, joins, or filter membership. Document whether the export reflects changing data or requires a real snapshot. Reuse an existing snapshot mechanism when a fixed dataset is part of the contract.

## Artifacts and finalization

Give each run its own artifact namespace, for example `exports/{exportId}/pages/{page}.csv`. A retry replaces that page; it must not append the same rows to a shared final file. Prevent or serialize overlapping attempts that could publish conflicting page contents.

Use the application's existing export metadata or a durable manifest to preserve page order and expected membership. The writer must replace the artifact before marking that page complete. Page files and database metadata are not one transaction; retries must repair an interrupted write or metadata update.

The assembler consumes pages in order with bounded memory, writes the final artifact to a temporary destination, and publishes completion only after that artifact is available. Replacing a deterministic final artifact and reapplying the completion transition must also tolerate retries. Independent notifications and deliveries need their own retry policy.

CSV can be combined by streaming page contents while emitting headings once. PDF and spreadsheet files require a format-aware library; byte concatenation is not valid assembly for those formats. Quoting does not neutralize spreadsheet formulas in untrusted CSV cells, so preserve the application's export escaping policy.

Page generation being bounded does not make final assembly bounded. Measure the assembler's memory, disk, and runtime against the chosen format and expected export size. A library that loads every workbook or PDF page into memory may need a different strategy.

## Failure and recovery

Laravel chains stop advancing after a job permanently fails. Preserve the application's failed and cancelled states, recovery path, and visibility to the requesting user. A chain does not provide exactly-once delivery or atomically commit storage writes and next-job dispatch.

Keep page artifacts until finalization and required delivery have succeeded, then purge them through the established retention lifecycle. Also expire abandoned runs. Preserve the export owner's authorization scope and storage location on page files, the final artifact, delivery, and deletion.

Choose an index that matches the real scope and keyset predicates, such as `(source_id, id)` for this simplified query. Review joins, selectivity, selected columns, and eager loading in the target application. For `N` rows and page size `P`, expect roughly `ceil(N / P)` page jobs plus finalization, with one possible empty terminal page. Smaller pages trade worker latency and memory for more queries, dispatches, and artifacts.

Verify queue consumption, timeout/retry compatibility, temporary disk capacity, page-level idempotency, and finalization bounds in the owning runtime.

## Verify

Cover no rows, one page, multiple pages, and an exact page-size boundary. Exercise a repeated page, a failed middle page, retried assembly, ordering, cancellation, headings, and cleanup. Verify changes during export follow the documented snapshot semantics. Use representative sizes separately from small correctness fixtures to assess resource bounds.

## Public references

- [Laravel job chaining](https://laravel.com/docs/13.x/queues#job-chaining)
- [Laravel filesystem streams](https://laravel.com/docs/13.x/filesystem#storing-files)
- [Laravel query chunking and ordering](https://laravel.com/docs/13.x/queries#chunking-results)

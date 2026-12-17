# Memento

Capture an object's restorable state without requiring the history keeper to understand how restoration works.

## When it fits

Use it for deliberate undo, editor revisions, or a restorable configuration draft. A database transaction already handles rollback within its transaction; it is not a persistent revision history. Do not snapshot entire models and relations merely to retain a few fields.

## Laravel example

These plain PHP types can be used inside a Laravel editor service. A controller keeps a bounded history of revisions; the draft owns snapshot creation and restoration.

```php
namespace App\Editing;

readonly class DraftRevision
{
    public function __construct(
        public string $body,
    ) {}
}

class DocumentDraft
{
    public function __construct(
        protected string $body,
    ) {}

    public function replace(string $body): void
    {
        $this->body = $body;
    }

    public function snapshot(): DraftRevision
    {
        return new DraftRevision($this->body);
    }

    public function restore(DraftRevision $revision): void
    {
        $this->body = $revision->body;
    }

    public function body(): string
    {
        return $this->body;
    }
}
```

The revision uses an immutable scalar payload. It exposes that payload as a typed value for this example; it is not a protected serialization format or an API resource.

## Tradeoffs and failure behavior

A readonly property containing another mutable object still holds a reference to mutable state. Copy the required values rather than retaining live objects. Persistent revisions need schema compatibility, ownership checks, size limits, and retention and deletion behavior.

Restoring local state does not reverse a sent message, remote upload, or later concurrent edit. Require the application's version or concurrency check before applying a saved revision to live data.

## Verify

Change the originator after taking a snapshot, then restore it and verify the old value. Cover ownership and stale-version rejection for persisted revisions, and bounds on history growth.

## Public references

- [PHP readonly properties](https://www.php.net/manual/en/language.oop5.properties.php#language.oop5.properties.readonly-properties)
- [Laravel transactions](https://laravel.com/docs/13.x/database#database-transactions)
- [Upstream Memento](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Memento)

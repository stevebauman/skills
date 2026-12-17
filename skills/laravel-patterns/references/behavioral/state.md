# State

Put behavior that varies with an object's current state behind a stable interface. State belongs to the domain object; callers should not each maintain their own transition rules.

## When it fits

Start a small lifecycle with an enum and named model operations. Extract state objects when each state has substantial distinct behavior or dependencies. An enum transition table is a practical finite-state model, not the full object-oriented State pattern by itself.

## Laravel example

A backed enum can own the legal transitions for an application's existing Eloquent enum-cast status column:

```php
namespace App\Documents;

enum PublicationStatus: string
{
    case Draft = 'draft';
    case Published = 'published';
    case Archived = 'archived';

    public function canTransitionTo(self $next): bool
    {
        return match ($this) {
            self::Draft => $next === self::Published,
            self::Published => $next === self::Archived,
            self::Archived => $next === self::Draft,
        };
    }
}
```

The application's `publish()`, `archive()`, or `restoreDraft()` operation validates and persists the transition. If behavior grows into state classes, retain one authoritative persisted status and derive the corresponding state object; do not add parallel flags for the same fact.

## Tradeoffs and failure behavior

The illustrative transition graph is a business choice, not a general publication rule. An in-memory enum check is not concurrency protection. The owning operation may need a conditional update or row lock, and its events must describe the transition that actually committed.

Old persisted enum values and queued payloads need compatibility when states change. State differs from [Strategy](strategy.md): the lifecycle determines behavior rather than a caller selecting an interchangeable algorithm.

## Verify

Exercise allowed and rejected transitions, duplicate requests, concurrent changes, rollback, and restoration. Check legacy persisted values when evolving the graph.

## Public references

- [Laravel enum casting](https://laravel.com/docs/13.x/eloquent-mutators#enum-casting)
- [Laravel pessimistic locking](https://laravel.com/docs/13.x/queries#pessimistic-locking)
- [Upstream State](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/State)

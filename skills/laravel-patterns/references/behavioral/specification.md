# Specification

Give a business predicate a name and, when needed, compose it with other predicates.

## When it fits

Use a model predicate, Eloquent scope, policy, validation rule, or named specification according to who owns the decision. A separate specification object helps when real consumers need reusable, composable predicates. Do not create a generic rule engine for one model condition.

## Laravel example

The application supplies `Document` with nullable `published_at` and a string `title`. This illustrative publication rule is independent of the caller's authorization policy:

```php
namespace App\Documents;

use App\Models\Document;

interface DocumentSpecification
{
    public function isSatisfiedBy(Document $document): bool;
}

class ReadyForPublication implements DocumentSpecification
{
    public function isSatisfiedBy(Document $document): bool
    {
        return $document->published_at === null
            && trim($document->title) !== '';
    }
}
```

For a single owner, `Document::isReadyForPublication()` may be the simpler home. Add `AllOf`, `AnyOf`, or `Not` specifications only when callers need that composition. [Composite](../structural/composite.md) supplies a compatible structural idea.

## Tradeoffs and failure behavior

An in-memory predicate does not filter a large database safely. Use an owning query or scope when selecting rows, and avoid letting separate SQL and in-memory definitions drift. Authorization remains at the established boundary; eligibility is not permission.

A passing predicate can become stale before a later write. Enforce important state transitions atomically rather than treating a prior boolean check as a lock.

## Verify

Exercise the business rule's meaningful boundary cases and real consumer. When the rule has both query and object forms, verify they select the same cases and preserve access scope.

## Public references

- [Laravel query scopes](https://laravel.com/docs/13.x/eloquent#query-scopes)
- [Laravel authorization policies](https://laravel.com/docs/13.x/authorization)
- [Upstream Specification](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Specification)

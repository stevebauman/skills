# Builder

Construct a result through explicit steps when one constructor would be difficult to understand. A builder separates preparation from the operation that produces or executes the result.

## When it fits

Laravel query builders already provide incremental construction. Use a custom builder only when a real product has meaningful assembly steps, defaults, and invariants. A small constructor or typed data object is usually enough for a few required values. A fluent API is one possible interface, not a requirement of Builder.

## Laravel example

The application supplies a `Document` Eloquent model with `account_id`, `published_at`, and `title` fields. Build one query, then execute it at a clear boundary:

```php
use App\Models\Document;

$query = Document::query()
    ->where('account_id', $accountId)
    ->whereNotNull('published_at');

if ($title !== null) {
    $query->where('title', 'like', $title.'%');
}

$documents = $query->orderBy('id')->paginate(50);
```

This is Laravel's native incremental query construction. It does not require recreating the textbook Director and product hierarchy. Named scopes or a dedicated query can own repeated selection policy.

## Tradeoffs and failure behavior

Query builders are mutable. Sharing the same instance between callers can accumulate predicates; use a fresh instance or deliberate clone. A custom builder should state whether methods mutate or return a new builder, and when its result becomes valid. Keep side effects out of configuration methods unless the API clearly says they execute work.

Select and paginate at execution time instead of materializing an unbounded result. Check the actual predicate and index shape in production. [Fluent Interface](../structural/fluent-interface.md) addresses readability; [Prototype](prototype.md) addresses cloning an existing object.

## Verify

Exercise optional inputs, repeated builder use, query scope, and the execution boundary. For custom builders, check invalid combinations when building the result.

## Public references

- [Laravel query builder](https://laravel.com/docs/13.x/queries)
- [Upstream Builder](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/Builder)

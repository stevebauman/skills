# Interpreter

Evaluate expressions from a small, defined language instead of scattering its grammar across callers.

## When it fits

Use it for a real saved-filter, rule, or expression language. Prefer existing request filters, validation rules, or query scopes when they already express the problem. A single conditional does not need an abstract syntax tree.

## Laravel example

This interprets a deliberately small filter grammar into an Eloquent query. The request boundary validates the shape, string values, allowed nodes, maximum nesting depth, and total node count before this class runs. The input never controls a raw SQL identifier or expression.

```php
namespace App\Filters;

use Illuminate\Database\Eloquent\Builder;
use InvalidArgumentException;

class DocumentFilterInterpreter
{
    public function apply(Builder $query, array $expression): Builder
    {
        return match ($expression['type']) {
            'published' => $query->whereNotNull('published_at'),
            'title_prefix' => $query->where('title', 'like', $expression['value'].'%'),
            'all' => $query->where(function (Builder $group) use ($expression): void {
                foreach ($expression['rules'] as $rule) {
                    $this->apply($group, $rule);
                }
            }),
            default => throw new InvalidArgumentException('Unsupported filter expression.'),
        };
    }
}
```

Start with the application's already-scoped document query. `title_prefix` uses SQL LIKE semantics: `%` and `_` in the value are wildcards. If the product promises literal prefixes, escape them according to the database contract.

## Tradeoffs and failure behavior

Never evaluate user expressions with PHP `eval()` or concatenate them into SQL. Persisted grammars need version compatibility when operators change. Bound depth and node count to prevent runaway evaluation and huge SQL expressions. Interpret an empty group according to an explicit language rule; this example inherits the query builder's no-added-predicate behavior.

Do not let a filter replace the caller's authorization scope. [Specification](specification.md) names a predicate; Interpreter defines how an expression language combines and evaluates such concepts.

## Verify

Cover each node, nested groups, unknown operators, wildcard semantics, validation bounds, and legacy saved expressions. Verify the generated behavior cannot broaden tenant access.

## Public references

- [Laravel query parameter binding](https://laravel.com/docs/13.x/queries)
- [Laravel request validation](https://laravel.com/docs/13.x/validation)
- [Upstream Interpreter](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Interpreter)

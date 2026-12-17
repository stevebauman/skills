# Chain of Responsibilities

Pass work through ordered handlers, each of which can handle it, delegate it, or stop the chain.

## When it fits

Use it when independent ordered rules decide how a request is handled. Laravel HTTP middleware and `Pipeline` provide familiar chain mechanics. A pipeline may run all stages around a terminal operation, while a classic responsibility chain may stop at the first handler that accepts the work. Define which behavior is intended.

Do not create a pipeline for two ordinary statements or replace FormRequest validation with a parallel rule system.

## Laravel example

The example application supplies a validated input array containing `title`. One stage normalizes it and then delegates:

```php
namespace App\Imports;

use Closure;

class TrimTitle
{
    public function handle(array $row, Closure $next): array
    {
        $row['title'] = trim($row['title']);

        return $next($row);
    }
}
```

Laravel owns construction and execution of the pipeline:

```php
use App\Imports\TrimTitle;
use Illuminate\Pipeline\Pipeline;

$row = app(Pipeline::class)
    ->send(['title' => '  Getting started  '])
    ->through([TrimTitle::class])
    ->thenReturn();
```

Add stages only when there are real ordered processing responsibilities. A handler short-circuits by returning a result without calling `$next`.

## Tradeoffs and failure behavior

Order is observable: normalization, authorization, and side effects cannot be rearranged casually. An exception interrupts downstream work, but does not undo earlier effects. Keep irreversible effects out of preliminary stages or use an explicit transaction and recovery contract. Make a short-circuit's result truthful instead of returning a success-shaped default.

## Verify

Exercise ordering, short-circuiting, failure propagation, and whether the terminal handler runs. Test the composed chain through its actual caller, not only each stage independently.

## Public references

- [Laravel middleware](https://laravel.com/docs/13.x/middleware)
- [Laravel Pipeline API](https://api.laravel.com/docs/13.x/Illuminate/Pipeline/Pipeline.html)
- [Upstream Chain of Responsibilities](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/ChainOfResponsibilities)

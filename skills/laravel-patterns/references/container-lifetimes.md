# Container lifetimes

A service's lifetime determines which callers share its state. Choose that lifetime explicitly when reusing an instance changes behavior.

## When it fits

Use ordinary constructor injection and automatic resolution for concrete classes that need no special registration. Bind interfaces when the application needs to choose their implementation.

| Registration | Lifetime | Typical fit |
| --- | --- | --- |
| Automatic resolution or `bind()` | A fresh object for each resolution | Per-operation services with independent state |
| `singleton()` | One resolved object in the current container until replaced or forgotten | Reusable services whose retained state is safe across callers |
| `scoped()` | One object within a Laravel-managed request or job scope | Context shared within one lifecycle |
| `instance()` | A supplied object reused by that container | An existing instance or an explicit test replacement |

A container singleton is not a distributed singleton. Other worker processes, servers, and independently created containers have their own instances. Use a shared cache lock or database invariant when work must be exclusive across processes.

## Shape

The following service provider illustrates separate choices for example application services. `TemplateCompiler` retains only reusable template configuration. `ImportContext` holds data for one job. `DocumentRenderer` needs a fresh instance. These are illustrative types supplied by the application.

```php
namespace App\Providers;

use App\Services\DocumentRenderer;
use App\Services\ImportContext;
use App\Services\TemplateCompiler;
use Illuminate\Support\ServiceProvider;

class DocumentServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->singleton(TemplateCompiler::class);
        $this->app->scoped(ImportContext::class);
        $this->app->bind(DocumentRenderer::class);
    }
}
```

Register the provider through the target application's established mechanism. Do not add singleton registration to every class merely to avoid construction.

A singleton can still accept invocation-specific input without retaining it:

```php
namespace App\Services;

class TemplateCompiler
{
    public function compile(string $template, array $variables): string
    {
        return strtr($template, $variables);
    }
}
```

This example replaces literal tokens, such as `[':name' => 'Taylor']`; it is not an HTML escaping or template security mechanism. Its constructor cost is negligible, so the example alone does not justify a singleton. A real decision needs a concrete shared lifetime or construction reason.

## Failure and state ownership

Queue workers and Octane are long-lived processes. A singleton that retains a request, user, account, transaction, or previous job's payload may carry that state into later work. Pass such input into methods or use an appropriate scoped binding.

Do not inject a scoped service into a singleton that retains it. The singleton can outlive the scope even though later container resolutions return a new scoped object. Choose a compatible lifetime for the consumer too.

Laravel resets scoped instances at its managed lifecycle boundaries. A custom daemon or manually created container needs an explicit lifecycle; `scoped()` does not invent one. Also bound cache growth in services that intentionally retain process-wide data.

Use the container for shared instances instead of a hand-written static `getInstance()` implementation. Facades resolve container services; their static-looking call sites do not make their backing object a cross-process singleton.

Test fakes should replace the binding before consumers resolve. A previously constructed consumer can retain the old object even after the container is rebound.

## Verify

Check the real owning runtime: HTTP request, queue worker, Octane worker, command, or custom loop. When state isolation is part of the change, exercise successive lifecycles and verify one account's or job's state cannot reach another. Test observable behavior rather than Laravel's binding implementation.

## Public references

- [Laravel binding lifetimes](https://laravel.com/docs/13.x/container#binding-basics)
- [Laravel queue workers](https://laravel.com/docs/13.x/queues#the-queue-work-command)
- [Laravel Octane dependency injection](https://laravel.com/docs/13.x/octane#dependency-injection-and-octane)
- [Laravel atomic locks](https://laravel.com/docs/13.x/cache#atomic-locks)
- [Upstream Singleton](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Creational/Singleton)

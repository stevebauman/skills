# Laravel idioms before new architecture

Begin with the layer Laravel and the application already use. A classic pattern can explain that layer without requiring another implementation beside it.

| Responsibility | Laravel starting point | Related reference |
| --- | --- | --- |
| Persist one entity and its relationships | Eloquent models, casts, relationships, model predicates | [Data Mapper comparison](structural/data-mapper.md) |
| Share query construction | Eloquent builders and named scopes | [Builder](creational/builder.md), [Specification](behavioral/specification.md) |
| Retrieve or execute a focused operation | The existing query/action class or owning service | [Actions and queries](actions-and-queries.md), [Command](behavioral/command.md) |
| Validate and normalize external input | FormRequests, validation rules, boundary data objects | [Interpreter](behavioral/interpreter.md), [Adapter](structural/adapter.md) |
| Enforce access | Policies, gates, middleware, scoped route/query boundaries | [Specification distinctions](behavioral/specification.md) |
| Present API data | JsonResource, the established includes system, pagination | [Facade distinctions](structural/facade.md) |
| Compose and register services | Service providers and the container | [Dependency Injection](structural/dependency-injection.md) |
| Choose a provider or driver | Existing managers, contracts, and capability boundaries | [Strategy](behavioral/strategy.md), [Registry](structural/registry.md) |
| Select or assemble objects | Constructor injection, a focused factory, native builders | [Factory variants](catalog.md), [Builder](creational/builder.md) |
| Add request or service behavior | HTTP middleware, Pipeline, existing client hooks | [Chain of Responsibilities](behavioral/chain-of-responsibilities.md), [Decorator](structural/decorator.md) |
| React to a completed business change | Domain events and appropriately queued listeners | [Observer](behavioral/observer.md) |
| Run independent or ordered background work | Jobs, batches, chains, an established workflow package | [Paginated API imports](paginated-api-imports.md), [Sequential exports](sequential-exports.md) |
| Preserve atomic local writes | Database transactions, constraints, conditional updates or locks | [State](behavioral/state.md) |
| Reuse an object or isolate per-job state | Container singleton/scoped/transient lifetimes | [Container lifetimes](container-lifetimes.md) |
| Traverse large data | Chunking, lazy collections, generators, bounded page jobs | [Iterator](behavioral/iterator.md) |
| Substitute an external boundary in tests | Laravel HTTP, storage, bus, mail, and notification fakes | [Fakes](fakes.md) |

The table is a starting map of common Laravel responsibilities, not a claim that every Laravel architecture has one finite pattern list. Follow the target application's established vocabulary and current framework version.

## Preserve the actual contract

Ownership is more important than a pattern label. Authorization must reach every caller, a transaction does not include a remote broker, and a dispatch does not establish that a worker consumed the work. Keep one authoritative lifecycle and make partial-failure recovery explicit.

Eloquent is Active Record, not a persistence-independent Data Mapper. A Laravel facade is a container-backed access mechanism, not automatically a classic subsystem Facade. An Eloquent test-data factory is not a requirement for a production factory layer. A pipeline, iterator, or singleton may resemble a textbook pattern without providing every textbook property.

For a design decision, name the concrete existing classes or framework seam, identify the variation it owns, and explain why any additional layer is necessary. If no new layer is needed, keep the implementation direct.

## Public references

- [Laravel service container](https://laravel.com/docs/13.x/container)
- [Laravel Eloquent](https://laravel.com/docs/13.x/eloquent)
- [Laravel FormRequests](https://laravel.com/docs/13.x/validation#form-request-validation)
- [Laravel policies](https://laravel.com/docs/13.x/authorization)
- [Laravel API resources](https://laravel.com/docs/13.x/eloquent-resources)
- [Laravel events](https://laravel.com/docs/13.x/events)
- [Laravel queues](https://laravel.com/docs/13.x/queues)

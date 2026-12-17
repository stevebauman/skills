# PHP and Laravel pattern catalog

Choose from the application's real variation, ownership, and failure requirements. Pattern names are search vocabulary, not a requirement to add classes. Read the matching reference and current code before choosing a design.

This catalog covers all 35 entries in [DesignPatternsPHP at commit 54254e0](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03), checked on 2026-10-19. Its taxonomy is the coverage reference; the explanations and examples here are independently written for Laravel applications. The source paths below make coverage reviewable when upstream changes.

For Laravel feature ownership, start with [Laravel idioms](laravel-idioms.md). For the original application workflow references, see [Actions and queries](actions-and-queries.md), [Fakes](fakes.md), [Container lifetimes](container-lifetimes.md), [Paginated API imports](paginated-api-imports.md), and [Sequential exports](sequential-exports.md).

## Common decisions

| Actual variation | Compare |
| --- | --- |
| Choose an algorithm | Strategy; State when lifecycle state owns the choice |
| Create a product | Simple Factory; Factory Method for a creator's extension hook |
| Create a compatible family | Abstract Factory |
| Translate an incompatible provider | Adapter |
| Add behavior around the same contract | Decorator |
| Delay or control access to an object | Proxy |
| Fix workflow steps with subclass hooks | Template Method |
| Execute, schedule, or queue an operation | Command; the existing action/job seam |
| Coordinate one collaboration protocol | Mediator; Observer for independent reactions |
| Reuse a service instance | Container lifetime; a process-local singleton is not a distributed lock |

## Creational

| Pattern | Practical decision / Laravel starting point | Upstream source path |
| --- | --- | --- |
| [Abstract Factory](creational/abstract-factory.md) | Create related compatible products through one family contract | `Creational/AbstractFactory` |
| [Builder](creational/builder.md) | Assemble a query or complex result in explicit steps | `Creational/Builder` |
| [Factory Method](creational/factory-method.md) | Let a subclass supply a product inside an established lifecycle | `Creational/FactoryMethod` |
| [Pool](creational/pool.md) | Lease measured expensive resources with bounded ownership | `Creational/Pool` |
| [Prototype](creational/prototype.md) | Clone configured objects deliberately; inspect shallow references | `Creational/Prototype` |
| [Simple Factory](creational/simple-factory.md) | Select a concrete product through an injectable factory | `Creational/SimpleFactory` |
| [Singleton](container-lifetimes.md) | Prefer Laravel container singleton/scoped lifetimes over static global state | `Creational/Singleton` |
| [Static Factory](creational/static-factory.md) | Use pure static selection only when substitution is unnecessary | `Creational/StaticFactory` |

## Structural

| Pattern | Practical decision / Laravel starting point | Upstream source path |
| --- | --- | --- |
| [Adapter](structural/adapter.md) | Normalize an external interface behind an application contract | `Structural/Adapter` |
| [Bridge](structural/bridge.md) | Separate two independently varying dimensions | `Structural/Bridge` |
| [Composite](structural/composite.md) | Process a leaf or bounded tree through the same contract | `Structural/Composite` |
| [Data Mapper](structural/data-mapper.md) | Separate domain values from persistence when required; Eloquent is Active Record | `Structural/DataMapper` |
| [Decorator](structural/decorator.md) | Add caching or another behavior without changing the contract | `Structural/Decorator` |
| [Dependency Injection](structural/dependency-injection.md) | Expose dependencies and let the Laravel container compose them | `Structural/DependencyInjection` |
| [Facade](structural/facade.md) | Offer a subsystem entry point; distinguish Laravel's facade mechanism | `Structural/Facade` |
| [Fluent Interface](structural/fluent-interface.md) | Use readable configuration chains with an explicit execution boundary | `Structural/FluentInterface` |
| [Flyweight](structural/flyweight.md) | Share measured repeated immutable data with bounded cardinality | `Structural/Flyweight` |
| [Proxy](structural/proxy.md) | Control access or delay construction behind the same interface | `Structural/Proxy` |
| [Registry](structural/registry.md) | Register trusted domain extensions; prefer existing driver hooks | `Structural/Registry` |

## Behavioral

| Pattern | Practical decision / Laravel starting point | Upstream source path |
| --- | --- | --- |
| [Chain of Responsibilities](behavioral/chain-of-responsibilities.md) | Compose ordered handling with middleware or Pipeline | `Behavioral/ChainOfResponsibilities` |
| [Command](behavioral/command.md) | Encapsulate an operation in the existing action, job, or console boundary | `Behavioral/Command` |
| [Interpreter](behavioral/interpreter.md) | Evaluate a bounded, validated expression language | `Behavioral/Interpreter` |
| [Iterator](behavioral/iterator.md) | Traverse with generators or ordered lazy queries | `Behavioral/Iterator` |
| [Mediator](behavioral/mediator.md) | Give one owner a real multi-component collaboration protocol | `Behavioral/Mediator` |
| [Memento](behavioral/memento.md) | Capture immutable restorable state with ownership and history bounds | `Behavioral/Memento` |
| [Null Object](behavioral/null-object.md) | Make deliberately optional behavior a valid no-op implementation | `Behavioral/NullObject` |
| [Observer](behavioral/observer.md) | Use domain events, listeners, and narrowly owned model observers | `Behavioral/Observer` |
| [Specification](behavioral/specification.md) | Name eligibility predicates using their existing model/query/policy owner | `Behavioral/Specification` |
| [State](behavioral/state.md) | Own lifecycle-dependent behavior and legal transitions | `Behavioral/State` |
| [Strategy](behavioral/strategy.md) | Select interchangeable algorithms through a real contract | `Behavioral/Strategy` |
| [Template Method](behavioral/template-method.md) | Preserve a real shared lifecycle with subclass hooks | `Behavioral/TemplateMethod` |
| [Visitor](behavioral/visitor.md) | Add operations across a stable family of document/tree nodes | `Behavioral/Visitor` |

## Additional patterns

| Pattern | Practical decision / Laravel starting point | Upstream source path |
| --- | --- | --- |
| [Entity-Attribute-Value](more/eav.md) | Model genuinely sparse extensible attributes; compare columns and JSON | `More/EAV` |
| [Repository](more/repository.md) | Introduce a meaningful domain persistence boundary, not generic CRUD wrappers | `More/Repository` |
| [Service Locator](more/service-locator.md) | Recognize hidden dependencies; keep container lookup at composition boundaries | `More/ServiceLocator` |

Coverage of a pattern is not a recommendation to use it. Static global singletons and universal service locators usually conflict with Laravel's dependency injection and testing seams. EAV, pools, mappers, repositories, and visitor hierarchies need a concrete operating case.

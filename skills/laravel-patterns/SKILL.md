---
name: laravel-patterns
description: Choose PHP design patterns and Laravel-native architecture for new subsystems, substantial refactors, and design reviews. Covers Strategy, Command, Factory, Adapter, Decorator, service lifetimes, actions, fakes, and queued workflows, with a full PHP pattern catalog. Skip routine edits that do not change the design.
---

# Laravel patterns

Use this library to make an architectural decision in the application being worked on. Read only the relevant references and the application's current implementation.

## Choose a reference

| Decision | Reference |
| --- | --- |
| Locate the Laravel layer that already owns the responsibility | [Laravel idioms](references/laravel-idioms.md) |
| Choose among classic PHP patterns or compare similar patterns | [Full pattern catalog](references/catalog.md) |
| Swap an algorithm or provider implementation | [Strategy](references/behavioral/strategy.md) |
| Encapsulate an operation for execution, dispatch, or scheduling | [Command](references/behavioral/command.md) |
| Select a concrete product; compare factory variants if needed | [Simple Factory](references/creational/simple-factory.md) |
| Translate a provider or legacy interface | [Adapter](references/structural/adapter.md) |
| Add caching or instrumentation around an existing contract | [Decorator](references/structural/decorator.md) |
| Share an operation across callers; distinguish reads from effects | [Actions and queries](references/actions-and-queries.md) |
| Replace an external boundary in a test; add a service fake | [Fakes](references/fakes.md) |
| Reuse a service instance; prevent request or job state leaking | [Container lifetimes](references/container-lifetimes.md) |
| Import a remote dataset page by page; resume bounded queued work | [Paginated API imports](references/paginated-api-imports.md) |
| Generate a large export through ordered page jobs | [Sequential exports](references/sequential-exports.md) |

## Make the decision

1. Identify the required outcome and what must remain true when work fails or retries. Distinguish observed behavior from assumptions about missing application contracts.
2. Read the relevant reference. Use the catalog to find less common patterns; do not load the whole library. Inspect the closest existing implementation and its callers or tests. Read a project pattern index if the application's instructions point to one.
3. Prefer the established application seam and installed framework primitives. Choose a pattern because it fits the actual work; a direct method, query, or synchronous call may be sufficient.
4. Adapt examples to the application's naming, authorization, data ownership, persistence, and runtime. Check installed versions. Optional packages are examples, not required dependencies.
5. For queued work, establish the unit of work, termination condition, retry behavior, ordering, worker consumption, and completion contract. Bound memory and runtime as well as query size and dispatch volume.
6. Briefly state the chosen precedent, why it fits, and any material departure. Verify behavior through the consuming application's normal entry points.

Do not force a pattern when none fits. Do not infer missing business rules from an example, replace a working subsystem solely to match this library, or introduce new tables, interfaces, states, or packages without a concrete need.

# Mediator

Put a real collaboration protocol in one owner so participating components do not each coordinate every other component.

## When it fits

Use a focused action or workflow coordinator when ordering and communication between several components form one business operation. Independent reactions to an event fit [Observer](observer.md) better. A two-line method calling one service needs no mediator abstraction.

## Laravel example

The application supplies a `Document`, `ReviewAssignments::create()` returning an assignment, and `ReviewNotifications::request()` accepting it. Their consumers coordinate through this entry point:

```php
namespace App\Reviews;

use App\Models\Document;

class RequestDocumentReview
{
    public function __construct(
        protected ReviewAssignments $assignments,
        protected ReviewNotifications $notifications,
    ) {}

    public function handle(Document $document): void
    {
        $assignment = $this->assignments->create($document);

        $this->notifications->request($assignment);
    }
}
```

This is Laravel-style centralized orchestration illustrating the mediator's ownership. A strict mediator protocol may also give participating objects a mediator contract for their interactions; do not add that bidirectional machinery unless needed.

## Tradeoffs and failure behavior

Assignment creation may commit before notification fails. If notification needs independent retry, the established action should publish an after-commit event and a queued listener should deliver it. Do not make all participants synchronous merely to keep them in one class.

Keep the mediator limited to one protocol. A central object that handles every domain interaction becomes a maintenance bottleneck. Preserve the domain's authorization, cancellation, and duplicate-request rules.

## Verify

Exercise the real collaboration, including partial failure and repeated requests. Verify independent effects survive a retry without recreating completed work.

## Public references

- [Laravel events and queued listeners](https://laravel.com/docs/13.x/events)
- [Upstream Mediator](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Mediator)

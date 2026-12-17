# Fluent Interface

Make a sequence of calls read as one coherent configuration or query. Method chaining is the mechanism; a meaningful vocabulary is what makes the interface fluent.

## When it fits

Use Laravel's query builders, notification messages, mailables, or pending HTTP requests before creating a competing wrapper. A custom fluent interface helps when callers genuinely assemble a result in several readable steps. A typed constructor is clearer for a small fixed input shape.

## Laravel example

Create a notification message with the existing Laravel API. The surrounding notification supplies the authorized document URL:

```php
use Illuminate\Notifications\Messages\MailMessage;

$message = (new MailMessage)
    ->subject('Your document is ready')
    ->line('The requested document is available.')
    ->action('View document', $documentUrl);
```

This builds a message; it does not itself send the notification. The notification's normal `toMail()` method returns it and the owning delivery lifecycle performs the effect.

## Tradeoffs and failure behavior

State whether custom chain methods mutate the same object or return copies. Keep configuration separate from terminal execution such as `get()`, `send()`, or `dispatch()`. Order-sensitive calls need clear semantics. Avoid a method whose meaning changes from one item to all items when an argument unexpectedly becomes null.

[Builder](../creational/builder.md) concerns constructing a product. Fluent Interface concerns the readability of the API and can exist without a separate builder object.

## Verify

Exercise the built result through its normal consumer. Check optional steps, meaningful call order, and reuse where the object is mutable. Avoid assertions that only mirror the chain's syntax.

## Public references

- [Laravel mail notifications](https://laravel.com/docs/13.x/notifications#mail-notifications)
- [Upstream Fluent Interface](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/FluentInterface)

# Visitor

Add operations over a stable family of node types while keeping those operations outside the nodes themselves.

## When it fits

Use it for a real document or syntax tree with several operations, such as rendering, validation, and indexing. A normal method or small match is clearer for a small one-off operation. Visitor fits stable node types and growing operations; adding node types requires updating visitors.

## Laravel example

A Laravel document renderer can use these plain PHP node contracts. Each node selects the matching visitor operation from `accept()`; the visitor owns output formatting for both node types.

```php
namespace App\Documents\Nodes;

interface Node
{
    public function accept(NodeVisitor $visitor): string;
}

interface NodeVisitor
{
    public function text(TextNode $node): string;

    public function link(LinkNode $node): string;
}

readonly class TextNode implements Node
{
    public function __construct(
        public string $text,
    ) {}

    public function accept(NodeVisitor $visitor): string
    {
        return $visitor->text($this);
    }
}

readonly class LinkNode implements Node
{
    public function __construct(
        public string $label,
        public string $url,
    ) {}

    public function accept(NodeVisitor $visitor): string
    {
        return $visitor->link($this);
    }
}

class PlainTextVisitor implements NodeVisitor
{
    public function text(TextNode $node): string
    {
        return $node->text;
    }

    public function link(LinkNode $node): string
    {
        return "{$node->label} ({$node->url})";
    }
}
```

Compose the visitor at the output boundary rather than storing it on an Eloquent model. A tree traversal can call `accept()` on each bounded node; traversal ownership is a separate decision.

## Tradeoffs and failure behavior

A real visitor earns its interface when more node types and operations exist. All visitors must handle new nodes explicitly. HTML visitors need escaping, links need a URL policy, and user-authored trees need depth and size bounds. A plain-text visitor intentionally produces text, not trusted HTML.

## Verify

Exercise each node/visitor combination, ordering in the owning traversal, unsupported nodes, and output-specific escaping. Include compatibility tests when stored document schemas add new node types.

## Public references

- [PHP interfaces](https://www.php.net/manual/en/language.oop5.interfaces.php)
- [Upstream Visitor](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Behavioral/Visitor)

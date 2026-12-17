# Composite

Give a leaf and a group the same interface so a caller can process either without knowing the tree's shape.

## When it fits

Use it for real trees, such as document sections, menu groups, or composed rules. A flat collection does not need a component hierarchy. Laravel collections can operate on children without replacing the domain's tree structure.

## Laravel example

These objects describe a small, already-authorized navigation tree. Each node exposes its visible labels:

```php
namespace App\Navigation;

interface NavigationNode
{
    public function labels(): array;
}

class NavigationItem implements NavigationNode
{
    public function __construct(
        protected string $label,
    ) {}

    public function labels(): array
    {
        return [$this->label];
    }
}

class NavigationGroup implements NavigationNode
{
    public function __construct(
        protected array $children,
    ) {}

    public function labels(): array
    {
        $labels = [];

        foreach ($this->children as $child) {
            array_push($labels, ...$child->labels());
        }

        return $labels;
    }
}
```

`children` is an application-validated list of `NavigationNode` objects. The same call works on an item or a nested group. Render labels with the normal escaped Blade output.

## Tradeoffs and failure behavior

Enforce acyclic ownership and a practical depth bound for user-authored trees. The returned array materializes the whole small menu; do not apply that design to an unbounded database hierarchy. Bulk-load bounded child data rather than issuing one query per node.

Groups should preserve the same contract as leaves. If leaf-only operations dominate the interface, a common interface may obscure rather than simplify the model.

## Verify

Exercise a leaf, empty group, nested groups, ordering, and authorization filtering. Cover cycles or invalid depth at the boundary that accepts trees.

## Public references

- [Laravel collections](https://laravel.com/docs/13.x/collections)
- [Upstream Composite](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Composite)

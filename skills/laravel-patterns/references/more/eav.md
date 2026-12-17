# Entity-Attribute-Value

Represent sparse, extensible attributes as rows instead of adding one column for each possible attribute.

## When it fits

Consider EAV when users define a large sparse attribute vocabulary that needs its own metadata, constraints, or relationships. Prefer ordinary columns for stable queried fields, and consider a JSON column for a bounded set of flexible settings. EAV makes ad hoc querying and constraints harder; it is not a default way to avoid migrations.

## Laravel example

The example application supplies `products` and `attributes` tables. Attribute definitions own meaning and access scope. This schema illustrates one string value per product/attribute pair:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::create('product_attribute_values', function (Blueprint $table): void {
    $table->id();
    $table->foreignId('product_id')->constrained()->cascadeOnDelete();
    $table->foreignId('attribute_id')->constrained()->cascadeOnDelete();
    $table->string('value');
    $table->unique(['product_id', 'attribute_id']);
});
```

Put real schema changes in the target application's generated migration. Product and attribute ownership must be checked together; these foreign keys do not themselves enforce that both belong to the same tenant.

## Tradeoffs and failure behavior

This string-only illustration cannot truthfully support numeric ordering, dates, or multiple values. A real typed EAV design needs definition-level validation, compatible typed storage, and a deliberate multi-value contract.

The unique index supports one value per pair and product-first lookup. Attribute-first filtering and range predicates require different query/index analysis. Several attribute filters can multiply joins and scans; measure actual cardinality and query plans. SQL constraints are harder to express across arbitrary attribute types.

Define deletion, retention, export, redaction, and compatibility when attribute definitions change. Stable identity belongs to an attribute identifier, not its editable label. Do not silently reinterpret existing values after a type change.

## Verify

Exercise definition and value validation, duplicate pairs, tenant isolation, definition changes, deletion, and representative attribute queries. Small fixtures cannot establish production query cost.

## Public references

- [Laravel schema indexes and foreign keys](https://laravel.com/docs/13.x/migrations)
- [Laravel JSON column queries](https://laravel.com/docs/13.x/queries#json-where-clauses)
- [Upstream EAV](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/More/EAV)

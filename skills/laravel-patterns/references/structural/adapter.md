# Adapter

Translate an external interface into the contract the application expects. Normalize provider vocabulary and failure behavior at this boundary.

## When it fits

Use it for SDKs, HTTP services, storage systems, or legacy code with an incompatible API. Use the installed Laravel adapter or SDK integration when it already owns the boundary. A wrapper that only renames a method without an independent contract may add little value.

## Laravel example

This hypothetical catalog endpoint returns string fields `sku` and `display_name`. The application supplies its base URL in `services.catalog.url`; this is an illustrative provider contract, not a real vendor API.

```php
namespace App\Catalog;

use Illuminate\Http\Client\Factory;

readonly class CatalogEntry
{
    public function __construct(
        public string $id,
        public string $name,
    ) {}
}

interface CatalogGateway
{
    public function find(string $id): CatalogEntry;
}

class HttpCatalogGateway implements CatalogGateway
{
    public function __construct(
        protected Factory $http,
        protected string $baseUrl,
    ) {}

    public function find(string $id): CatalogEntry
    {
        $payload = $this->http->baseUrl($this->baseUrl)
            ->get('/items/'.rawurlencode($id))
            ->throw()
            ->json();

        return new CatalogEntry(
            id: $payload['sku'],
            name: $payload['display_name'],
        );
    }
}
```

Supply `baseUrl` in the service provider's binding and inject `CatalogGateway` into consumers. Add the real provider's authentication, timeout, rate-limit, and payload validation through the established client seam. Callers consume `CatalogEntry`, not provider-shaped arrays.

## Tradeoffs and failure behavior

Laravel's HTTP client does not throw on HTTP error responses until requested; `throw()` preserves a failed request here. Missing or incorrectly typed required fields must not silently become an empty identifier. Define expected absence separately from transport or configuration failures.

Normalize identifiers, dates, units, and capability differences explicitly. Do not promise operations that a provider cannot perform. [Strategy](../behavioral/strategy.md) selects interchangeable behavior; Adapter makes an incompatible system fit the chosen contract.

## Verify

Keep the adapter real and fake its HTTP transport. Cover successful normalization, malformed required fields, an error response, and the documented missing-item behavior. Preserve the provider's public documentation alongside real adapters.

## Public references

- [Laravel HTTP client](https://laravel.com/docs/13.x/http-client)
- [Upstream Adapter](https://github.com/DesignPatternsPHP/DesignPatternsPHP/tree/54254e0f2a59e27280f81304bce9218e12f97a03/Structural/Adapter)

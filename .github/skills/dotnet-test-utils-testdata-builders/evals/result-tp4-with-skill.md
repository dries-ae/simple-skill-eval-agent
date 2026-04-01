# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the Product entity in my e-commerce .NET project. It should use Bogus to generate realistic product names, prices, and SKU codes for test data."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Generated Output

The `dotnet-test-utils-testdata-builders` skill provides guidelines for implementing **TestDataBuilder** classes, not TestDataFactory classes. Following its instructions strictly, the output below creates a `ProductBuilder` (the builder layer) and references the required `ProductFactory` dependency. Per the skill's guidance: _"When the required Test Data Factory class does not exist, generate the required class using the [[dotnet-test-testutils-testdata-factories]] skill."_ The `ProductFactory` is therefore also included below to satisfy the builder's dependency.

### Product Domain Entity (assumed)

```csharp
namespace ECommerce.Core.Products;

public class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Sku { get; set; } = string.Empty;
}
```

### TestDataBuilder&lt;T&gt; Generic Base Class

```csharp
using Newtonsoft.Json;

namespace ECommerce.Tests.Utils.TestData.Builders;

public class TestDataBuilder<T>
{
    private readonly T _data;

    public TestDataBuilder(T data)
    {
        // Create a deep copy to prevent side effects
        var serialized = JsonConvert.SerializeObject(data);
        _data = JsonConvert.DeserializeObject<T>(serialized)!;
    }

    public TestDataBuilder<T> With(Action<T> update)
    {
        update(_data);
        return this;
    }

    public T Build()
    {
        return _data;
    }
}
```

### ProductFactory (dependency required by the builder)

```csharp
using Bogus;
using ECommerce.Core.Products;

namespace ECommerce.Tests.Utils.TestData.Factories;

public static class ProductFactory
{
    public static Product Default => new()
    {
        Id = new Guid("00000000-0000-0000-0000-000000000001"),
        Name = "Default Product",
        Price = 19.99m,
        Sku = "SKU-DEFAULT-001"
    };

    public static Product Random => new Faker<Product>()
        .RuleFor(p => p.Id, f => f.Random.Guid())
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Price, f => f.Finance.Amount(1, 1000, 2))
        .RuleFor(p => p.Sku, f => f.Random.Replace("SKU-####-??").ToUpperInvariant())
        .Generate();
}
```

### ProductBuilder

```csharp
using ECommerce.Core.Products;
using ECommerce.Tests.Utils.TestData.Factories;

namespace ECommerce.Tests.Utils.TestData.Builders;

public static class ProductBuilder
{
    public static TestDataBuilder<Product> Default
        => new(ProductFactory.Default);

    public static TestDataBuilder<Product> Random
        => new(ProductFactory.Random);

    public static TestDataBuilder<Product> From(Product product)
    {
        return new TestDataBuilder<Product>(product);
    }
}
```

### Usage Examples

```csharp
// Build with default values
var defaultProduct = ProductBuilder.Default.Build();

// Build with random values
var randomProduct = ProductBuilder.Random.Build();

// Customize a single property
var discountedProduct = ProductBuilder.Default
    .With(p => p.Price = 9.99m)
    .Build();

// Customize multiple properties
var customProduct = ProductBuilder.Random
    .With(p => p.Name = "Premium Widget")
    .With(p => p.Price = 149.99m)
    .With(p => p.Sku = "SKU-PREM-001")
    .Build();

// Build from an existing instance
var existingProduct = new Product { Id = Guid.NewGuid(), Name = "Existing", Price = 25.00m, Sku = "SKU-EXIST-001" };
var modifiedProduct = ProductBuilder.From(existingProduct)
    .With(p => p.Price = 30.00m)
    .Build();
```

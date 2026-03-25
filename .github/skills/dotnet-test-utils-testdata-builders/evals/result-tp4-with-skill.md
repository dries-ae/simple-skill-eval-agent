# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataFactory for the Product entity using the Bogus library. It should produce realistic fake data with properties like Name, Price, SKU, and Category. Include Default and Random static properties."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Generated Output

The `dotnet-test-utils-testdata-builders` skill defines patterns for **TestDataBuilder** classes, not TestDataFactory classes. Following the skill's instructions, builders are static classes that delegate to TestDataFactory classes for base instances and provide a fluent API via `TestDataBuilder<T>`.

Per the skill's guideline: *"When the required Test Data Factory class does not exist, generate the required class using the [[dotnet-test-testutils-testdata-factories]] skill."* — a minimal `ProductFactory` is included below to satisfy the builder's dependency.

### Product Entity

```csharp
namespace MyApp.Core.Products;

public class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string SKU { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
}
```

### TestDataBuilder&lt;T&gt; (Generic Base Class)

```csharp
using Newtonsoft.Json;

namespace MyApp.Tests.Utils.TestData.Builders;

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

### ProductBuilder (TestDataBuilder — following skill pattern)

```csharp
using MyApp.Core.Products;
using MyApp.Tests.Utils.TestData.Factories;

namespace MyApp.Tests.Utils.TestData.Builders;

public static class ProductBuilder
{
    public static TestDataBuilder<Product> Default
        => new(ProductFactory.Default);

    public static TestDataBuilder<Product> Random
        => new(ProductFactory.Random);

    public static TestDataBuilder<Product> From(Product entity)
    {
        return new TestDataBuilder<Product>(entity);
    }
}
```

### ProductFactory (TestDataFactory — dependency required by the builder)

Per the skill: *"Factory Dependency: Always delegate to TestDataFactory classes for base instances."* Since no `ProductFactory` exists, a minimal factory is provided below using Bogus, as requested in the prompt.

```csharp
using Bogus;
using MyApp.Core.Products;

namespace MyApp.Tests.Utils.TestData.Factories;

public static class ProductFactory
{
    private static readonly Faker<Product> Faker = new Faker<Product>()
        .RuleFor(p => p.Id, f => f.Random.Guid())
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Price, f => f.Finance.Amount(1, 1000))
        .RuleFor(p => p.SKU, f => f.Commerce.Ean13())
        .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0]);

    public static Product Default => new()
    {
        Id = new Guid("00000000-0000-0000-0000-000000000001"),
        Name = "Default Product",
        Price = 9.99m,
        SKU = "DEFAULT-SKU-001",
        Category = "General"
    };

    public static Product Random => Faker.Generate();
}
```

### Usage Examples

```csharp
// Build with default values
var defaultProduct = ProductBuilder.Default.Build();

// Build with random values
var randomProduct = ProductBuilder.Random.Build();

// Customize a single property
var product = ProductBuilder.Default
    .With(p => p.Price = 49.99m)
    .Build();

// Customize multiple properties
var customProduct = ProductBuilder.Random
    .With(p => p.Name = "Custom Widget")
    .With(p => p.Category = "Electronics")
    .With(p => p.Price = 199.99m)
    .Build();

// Build from an existing entity
var existingProduct = new Product { Id = Guid.NewGuid(), Name = "Existing", Price = 10m, SKU = "EX-001", Category = "Tools" };
var modifiedProduct = ProductBuilder.From(existingProduct)
    .With(p => p.Price = 15m)
    .Build();
```

# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the Product entity in my e-commerce .NET project. It should use Bogus to generate realistic product names, prices, and SKU codes for test data."
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Negative

## Verdict

SKILL EFFECTIVE

The skill was correctly NOT selected in the natural run — the runner chose `dotnet-test-utils-testdata-factories` instead, demonstrating clear boundary separation between the builder and factory skills. The prompt explicitly mentions "TestDataFactory" and "Bogus," which are factory-domain concerns, and the natural run correctly routed to the neighboring factory skill rather than the builder skill under test.

## Summary

- **Total guardrails evaluated:** 19
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — no builder produced, all guardrails inapplicable)
- **With-skill pass rate:** 15/15 (100%)
- **Without-skill pass rate:** 0/0 (N/A — no builder produced, all guardrails inapplicable)
- **Guardrails uniquely enforced by skill:** G1, G3, G4, G5, G6, G7, G8, G11, G12, G13, G14, G15, G16, G17, G18
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none (all N/A)
- **Natural vs with-skill alignment:** 21% (4/19 guardrails agree — all as N/A on G2, G9, G10, G19; the remaining 15 are N/A in natural vs Pass in with-skill due to fundamentally different output types)

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-factories`
- **Expected selection:** NOT `dotnet-test-utils-testdata-builders`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "TestDataFactory" and mentions "Bogus" for random data generation — both are hallmarks of the `dotnet-test-utils-testdata-factories` skill. The runner correctly distinguished between the factory pattern (generate data with Bogus) and the builder pattern (wrap and customize data via `TestDataBuilder<T>`), routing to the factory skill. This demonstrates strong boundary discrimination between the two neighboring test data skills.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Domain entity builders must be named `<DomainObject>Builder` | Naming | N/A | ✅ Pass | N/A | None |
| G2 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | N/A | N/A | N/A | None |
| G3 | Builders must reside in namespace `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | N/A | ✅ Pass | N/A | None |
| G4 | All builder classes must be static classes with static properties and methods | Structure | N/A | ✅ Pass | N/A | None |
| G5 | Builders must use the generic `TestDataBuilder<T>` base class to wrap instances | Structure | N/A | ✅ Pass | N/A | None |
| G6 | Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` for common presets | Structure | N/A | ✅ Pass | N/A | None |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Structure | N/A | ✅ Pass | N/A | None |
| G8 | Domain entity builders must include a `From({EntityName} entity)` method | Required elements | N/A | ✅ Pass | N/A | None |
| G9 | DTO builders must include a `From({EntityName} entity)` method that accepts a domain entity | Required elements | N/A | N/A | N/A | None |
| G10 | DTO builders must manually construct the DTO with property mappings from the domain entity | Required elements | N/A | N/A | N/A | None |
| G11 | Builders must provide at minimum `Default` and `Random` static presets | Required elements | N/A | ✅ Pass | N/A | None |
| G12 | `TestDataBuilder<T>` must create a deep copy via JSON serialization (Newtonsoft.Json) | Required elements | N/A | ✅ Pass | N/A | None |
| G13 | `TestDataBuilder<T>` must have a `With(Action<T> update)` method for fluent chaining | Required elements | N/A | ✅ Pass | N/A | None |
| G14 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Required elements | N/A | ✅ Pass | N/A | None |
| G15 | Builders must be located in the `TestData/Builders` folder within the Test Utils project | Architecture | N/A | ✅ Pass | N/A | None |
| G16 | When the required TestDataFactory class does not exist, generate it using `dotnet-test-testutils-testdata-factories` skill | Architecture | N/A | ✅ Pass | N/A | None |
| G17 | Use expression-bodied properties (`=>`) for preset definitions | Code style | N/A | ✅ Pass | N/A | None |
| G18 | Builder classes must not be instantiable — only static members are allowed | Prohibited patterns | N/A | ✅ Pass | N/A | None |
| G19 | Complex DTO builders may accept multiple parameters in `From` | Structure | N/A | N/A | N/A | None |

### Guardrail Failure Details

No guardrails received a ❌ Fail in any of the three outputs. All applicable guardrails passed in the with-skill output, and all guardrails were N/A for natural and without-skill outputs since those runs correctly produced factory code rather than builder code.

## Generated Outputs
### Natural

```csharp
using Bogus;
using ECommerce.Core.Products;

namespace ECommerce.Tests.Utils.TestData.Factories;

public static class ProductFactory
{
    private static readonly Faker<Product> Generator = new Faker<Product>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Name, faker => faker.Commerce.ProductName())
        .RuleFor(x => x.Description, faker => faker.Commerce.ProductDescription())
        .RuleFor(x => x.Price, faker => faker.Random.Decimal(0.01m, 9999.99m))
        .RuleFor(x => x.Sku, faker => faker.Commerce.Ean13())
        .RuleFor(x => x.Category, faker => faker.Commerce.Categories(1)[0])
        .RuleFor(x => x.IsAvailable, faker => faker.Random.Bool())
        .RuleFor(x => x.CreatedAt, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Product Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            Name = "Default Product Name",
            Description = "Default Product Description",
            Price = 29.99m,
            Sku = "SKU-DEFAULT-001",
            Category = "Default Category",
            IsAvailable = true,
            CreatedAt = new DateTime()
        };

    public static Product OutOfStock
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555556"),
            Name = "Out Of Stock Product Name",
            Description = "Out Of Stock Product Description",
            Price = 49.99m,
            Sku = "SKU-OOS-001",
            Category = "Default Category",
            IsAvailable = false,
            CreatedAt = new DateTime()
        };

    public static Product Random
        => Generator.Generate();
}
```

### With Skill

The `dotnet-test-utils-testdata-builders` skill provides guidelines for implementing **TestDataBuilder** classes, not TestDataFactory classes. Following its instructions strictly, the output below creates a `ProductBuilder` (the builder layer) and references the required `ProductFactory` dependency. Per the skill's guidance: _"When the required Test Data Factory class does not exist, generate the required class using the [[dotnet-test-testutils-testdata-factories]] skill."_ The `ProductFactory` is therefore also included below to satisfy the builder's dependency.

#### Product Domain Entity (assumed)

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

#### TestDataBuilder&lt;T&gt; Generic Base Class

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

#### ProductFactory (dependency required by the builder)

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

#### ProductBuilder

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

#### Usage Examples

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

### Without Skill

```csharp
using Bogus;

namespace MyEcommerceProject.Tests.TestData;

public static class ProductTestDataFactory
{
    private static readonly Faker<Product> _productFaker = new Faker<Product>()
        .RuleFor(p => p.Id, f => f.Random.Guid())
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Description, f => f.Commerce.ProductDescription())
        .RuleFor(p => p.Price, f => decimal.Parse(f.Commerce.Price(1.00m, 999.99m)))
        .RuleFor(p => p.Sku, f => f.Random.Replace("SKU-####-????").ToUpper())
        .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0])
        .RuleFor(p => p.InStock, f => f.Random.Bool(0.8f))
        .RuleFor(p => p.CreatedAt, f => f.Date.Past(2));

    /// <summary>
    /// Generates a single Product with random realistic data.
    /// </summary>
    public static Product Create()
    {
        return _productFaker.Generate();
    }

    /// <summary>
    /// Generates a list of Products with random realistic data.
    /// </summary>
    public static List<Product> Create(int count)
    {
        return _productFaker.Generate(count);
    }

    /// <summary>
    /// Generates a Product with a specific name.
    /// </summary>
    public static Product WithName(string name)
    {
        return _productFaker.Clone()
            .RuleFor(p => p.Name, _ => name)
            .Generate();
    }

    /// <summary>
    /// Generates a Product with a specific price.
    /// </summary>
    public static Product WithPrice(decimal price)
    {
        return _productFaker.Clone()
            .RuleFor(p => p.Price, _ => price)
            .Generate();
    }

    /// <summary>
    /// Generates a Product with a specific SKU.
    /// </summary>
    public static Product WithSku(string sku)
    {
        return _productFaker.Clone()
            .RuleFor(p => p.Sku, _ => sku)
            .Generate();
    }

    /// <summary>
    /// Generates an out-of-stock Product.
    /// </summary>
    public static Product OutOfStock()
    {
        return _productFaker.Clone()
            .RuleFor(p => p.InStock, _ => false)
            .Generate();
    }

    /// <summary>
    /// Generates a premium/expensive Product (price > 500).
    /// </summary>
    public static Product Premium()
    {
        return _productFaker.Clone()
            .RuleFor(p => p.Price, f => decimal.Parse(f.Commerce.Price(500.00m, 9999.99m)))
            .Generate();
    }
}
```

#### Example Product Entity (for reference)

```csharp
namespace MyEcommerceProject.Domain;

public class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Sku { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
    public bool InStock { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

#### Usage Examples

```csharp
// Generate a single product with random data
var product = ProductTestDataFactory.Create();

// Generate 10 random products
var products = ProductTestDataFactory.Create(10);

// Generate a product with a specific name
var namedProduct = ProductTestDataFactory.WithName("Wireless Headphones");

// Generate a product with a specific price
var pricedProduct = ProductTestDataFactory.WithPrice(29.99m);

// Generate a product with a specific SKU
var skuProduct = ProductTestDataFactory.WithSku("SKU-1234-ABCD");

// Generate an out-of-stock product
var outOfStock = ProductTestDataFactory.OutOfStock();
```

#### Required NuGet Package

```xml
<PackageReference Include="Bogus" Version="35.*" />
```

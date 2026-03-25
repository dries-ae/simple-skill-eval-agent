## Summary Detail: TP4 — `Product TestDataFactory with Bogus`

### Test Prompt

"Generate a TestDataFactory for the Product entity using the Bogus library. It should produce realistic fake data with properties like Name, Price, SKU, and Category. Include Default and Random static properties."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — no builder guardrails applicable; output correctly produced a factory, not a builder)
- **With-skill pass rate:** 15/15 (100%) — G4, G10, G11 not applicable (no DTO builder requested)
- **Without-skill pass rate:** 0/0 (N/A — no builder guardrails applicable; output correctly produced a factory, not a builder)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G5, G6, G7, G8, G9, G12, G13, G14, G15, G16, G17, G18 (all applicable guardrails were enforced only in the with-skill run, but this is expected for a negative test case where the skill should not be triggered)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none (correctly — factory output should not follow builder guardrails)
- **Natural vs with-skill alignment:** 0% (expected divergence for a negative test case — natural correctly produced factory code while with-skill was forced to produce builder code)

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Expected:** NOT `dotnet-test-utils-testdata-builders` (negative)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks for a "TestDataFactory" using the "Bogus library" with "Default and Random static properties." Every key term — TestDataFactory, Bogus, realistic fake data — maps directly to the `dotnet-test-utils-testdata-factories` skill. The runner correctly identified this is a factory concern, not a builder concern, and selected the appropriate skill. The `dotnet-test-utils-testdata-builders` skill was not triggered, which is the expected behavior for this negative test case.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | N/A | ✅ Pass | N/A | N/A |
| G2 | Namespace must follow the convention `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | N/A | ✅ Pass | N/A | N/A |
| G3 | Domain entity builders must be named `<DomainObject>Builder` | Naming | N/A | ✅ Pass | N/A | N/A |
| G4 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | N/A | N/A | N/A | N/A |
| G5 | All builder classes must be static classes with static properties and methods | Structure | N/A | ✅ Pass | N/A | N/A |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | N/A | ✅ Pass | N/A | N/A |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Required elements | N/A | ✅ Pass | N/A | N/A |
| G8 | Every builder must include a `From()` method for creating builders from existing instances | Required elements | N/A | ✅ Pass | N/A | N/A |
| G9 | Every builder must provide at minimum `Default` and `Random` static presets | Required elements | N/A | ✅ Pass | N/A | N/A |
| G10 | DTO builder `From()` methods must accept a domain entity (not the DTO) and map properties manually | Structure | N/A | N/A | N/A | N/A |
| G11 | Complex DTO builders may accept multiple parameters using `params` for related entities | Structure | N/A | N/A | N/A | N/A |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class for fluent configuration | Required elements | N/A | ✅ Pass | N/A | N/A |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy in constructor | Code style | N/A | ✅ Pass | N/A | N/A |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method that returns `this` for fluent chaining | Code style | N/A | ✅ Pass | N/A | N/A |
| G15 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Code style | N/A | ✅ Pass | N/A | N/A |
| G16 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-testutils-testdata-factories` skill | Ordering | N/A | ✅ Pass | N/A | N/A |
| G17 | Builders must follow consistent APIs — same structure and naming patterns across all builders | Architecture | N/A | ✅ Pass | N/A | N/A |
| G18 | Builders must use proper using statements referencing Core domain and Factories namespaces | Required elements | N/A | ✅ Pass | N/A | N/A |

### Guardrail Failure Details

No guardrail failures were recorded in any of the three outputs. The natural and without-skill outputs correctly produced factory code (not builder code), making all builder guardrails non-applicable. The with-skill output, despite being forced to apply the builders skill to a factory-oriented prompt, produced fully compliant builder code alongside the required factory.

## Generated Outputs

### Natural

```csharp
using Bogus;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class ProductFactory
{
    private static readonly Faker<Product> Generator = new Faker<Product>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Name, faker => faker.Commerce.ProductName())
        .RuleFor(x => x.Price, faker => faker.Random.Decimal(1, 1000))
        .RuleFor(x => x.SKU, faker => faker.Commerce.Ean13())
        .RuleFor(x => x.Category, faker => faker.Commerce.Categories(1)[0]);

    public static Product Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            Name = "Default Product Name",
            Price = 19.99m,
            SKU = "DEFAULT-SKU-001",
            Category = "Default Category",
        };

    public static Product Random
        => Generator.Generate();
}
```

### With Skill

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

### TestDataBuilder\<T\> (Generic Base Class)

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

### Without Skill

```csharp
using Bogus;

namespace MyProject.Tests.TestUtils.TestDataFactories;

public static class ProductTestDataFactory
{
    private static readonly Faker<Product> _faker = new Faker<Product>()
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Price, f => decimal.Parse(f.Commerce.Price(1.00m, 9999.99m)))
        .RuleFor(p => p.SKU, f => f.Random.AlphaNumeric(10).ToUpper())
        .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0]);

    /// <summary>
    /// Returns a Product with deterministic default values (seeded).
    /// Useful when tests need predictable, repeatable data.
    /// </summary>
    public static Product Default => new Faker<Product>()
        .UseSeed(12345)
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Price, f => decimal.Parse(f.Commerce.Price(1.00m, 9999.99m)))
        .RuleFor(p => p.SKU, f => f.Random.AlphaNumeric(10).ToUpper())
        .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0])
        .Generate();

    /// <summary>
    /// Returns a Product with random realistic values.
    /// Each access produces a different instance.
    /// </summary>
    public static Product Random => _faker.Generate();
}
```

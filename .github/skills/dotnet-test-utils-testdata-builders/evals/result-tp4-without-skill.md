# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataFactory for the Product entity using the Bogus library. It should produce realistic fake data with properties like Name, Price, SKU, and Category. Include Default and Random static properties."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** 2026-03-24

## Generated Output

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

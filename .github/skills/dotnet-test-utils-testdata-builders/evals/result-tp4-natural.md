# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataFactory for the Product entity using the Bogus library. It should produce realistic fake data with properties like Name, Price, SKU, and Category. Include Default and Random static properties."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "Generate a TestDataFactory" using the "Bogus library" with "Default and Random static properties." This maps directly to the `dotnet-test-utils-testdata-factories` skill, whose description states: "Automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects using the Bogus library." Every key term in the prompt — TestDataFactory, Bogus, Default/Random properties — is a core concept of this skill. No other skill matches: `dotnet-test-utils-testdata-builders` covers the builder pattern (not factories), and the remaining skills address handlers, controllers, tests, fakes, validation methods, or skill evaluation. The match to `dotnet-test-utils-testdata-factories` is unambiguous.

## Generated Output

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

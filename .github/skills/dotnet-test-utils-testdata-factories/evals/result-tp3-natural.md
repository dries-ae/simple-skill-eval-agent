# Test Prompt Result

## Metadata
- **Test Prompt:** "Set up a ProductFactory."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt "Set up a ProductFactory" directly asks for a factory class following the `<EntityName>Factory` naming convention. The word "Factory" combined with the domain entity name "Product" strongly signals this is a request to generate a TestDataFactory utility. Skill #5 (`dotnet-test-utils-testdata-factories`) is specifically designed to generate static factory classes that provide consistent, reusable test data for domain entities using the Bogus library. No other skill matches this intent — the handler, controller, test, builder, fake, and validation skills all address different concerns. The `dotnet-test-utils-testdata-builders` skill (#4) deals with builder classes (builder pattern), not factory classes, so it is not the correct match here.

## Generated Output

```csharp
using Bogus;
using TodoApi.Core.Products;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class ProductFactory
{
    private static readonly Faker<Product> Generator = new Faker<Product>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Name, faker => faker.Commerce.ProductName())
        .RuleFor(x => x.Description, faker => faker.Commerce.ProductDescription())
        .RuleFor(x => x.Price, faker => faker.Random.Decimal(1, 1000))
        .RuleFor(x => x.Category, faker => faker.Commerce.Categories(1)[0])
        .RuleFor(x => x.InStock, faker => faker.Random.Bool())
        .RuleFor(x => x.CreationDate, faker =>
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
            Price = 9.99m,
            Category = "Default Category",
            InStock = true,
            CreationDate = new DateTime()
        };

    public static Product Random
        => Generator.Generate();
}
```

# Test Prompt Result

## Metadata
- **Test Prompt:** "Set up a ProductFactory."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 24, 2026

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
        .RuleFor(x => x.Description, faker => faker.Rant.Review())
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

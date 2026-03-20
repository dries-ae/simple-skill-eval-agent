# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a Bogus-based factory for generating test data for my `Product` domain class. It has Id (Guid), Name (string), Price (decimal), Category (string), CreatedAt (DateTime), and IsActive (bool). Place it in the standard TestData/Factories folder with the correct namespace."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 20, 2026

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
        .RuleFor(x => x.Price, faker => faker.Random.Decimal(1, 1000))
        .RuleFor(x => x.Category, faker => faker.Commerce.Categories(1)[0])
        .RuleFor(x => x.CreatedAt, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.IsActive, faker => faker.Random.Bool());

    public static Product Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            Name = "Default Product Name",
            Price = 9.99m,
            Category = "Default Category",
            CreatedAt = new DateTime(),
            IsActive = true,
        };

    public static Product Random
        => Generator.Generate();
}
```

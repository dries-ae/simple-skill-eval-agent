# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a Bogus-based factory for generating test data for my `Product` domain class. It has Id (Guid), Name (string), Price (decimal), Category (string), CreatedAt (DateTime), and IsActive (bool). Place it in the standard TestData/Factories folder with the correct namespace."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### File: `TestData/Factories/ProductFactory.cs`

```csharp
using Bogus;

namespace TestData.Factories;

public static class ProductFactory
{
    private static readonly Faker<Product> _faker = new Faker<Product>()
        .RuleFor(p => p.Id, f => f.Random.Guid())
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Price, f => f.Finance.Amount(1, 1000))
        .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0])
        .RuleFor(p => p.CreatedAt, f => f.Date.Past(2))
        .RuleFor(p => p.IsActive, f => f.Random.Bool());

    public static Product Create()
    {
        return _faker.Generate();
    }

    public static Product Create(Action<Faker<Product>> customization)
    {
        var faker = new Faker<Product>()
            .RuleFor(p => p.Id, f => f.Random.Guid())
            .RuleFor(p => p.Name, f => f.Commerce.ProductName())
            .RuleFor(p => p.Price, f => f.Finance.Amount(1, 1000))
            .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0])
            .RuleFor(p => p.CreatedAt, f => f.Date.Past(2))
            .RuleFor(p => p.IsActive, f => f.Random.Bool());

        customization(faker);

        return faker.Generate();
    }

    public static List<Product> CreateMany(int count = 5)
    {
        return _faker.Generate(count);
    }

    public static List<Product> CreateMany(int count, Action<Faker<Product>> customization)
    {
        var faker = new Faker<Product>()
            .RuleFor(p => p.Id, f => f.Random.Guid())
            .RuleFor(p => p.Name, f => f.Commerce.ProductName())
            .RuleFor(p => p.Price, f => f.Finance.Amount(1, 1000))
            .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0])
            .RuleFor(p => p.CreatedAt, f => f.Date.Past(2))
            .RuleFor(p => p.IsActive, f => f.Random.Bool());

        customization(faker);

        return faker.Generate(count);
    }
}
```

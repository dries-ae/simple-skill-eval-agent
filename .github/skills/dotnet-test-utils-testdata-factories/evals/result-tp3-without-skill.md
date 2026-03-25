# Test Prompt Result

## Metadata
- **Test Prompt:** "Set up a ProductFactory."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using Bogus;

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Sku { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
    public int StockQuantity { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
}

public static class ProductFactory
{
    private static readonly Faker<Product> _faker = new Faker<Product>()
        .RuleFor(p => p.Id, f => f.IndexFaker + 1)
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Description, f => f.Commerce.ProductDescription())
        .RuleFor(p => p.Price, f => f.Finance.Amount(1, 1000))
        .RuleFor(p => p.Sku, f => f.Commerce.Ean13())
        .RuleFor(p => p.Category, f => f.Commerce.Categories(1)[0])
        .RuleFor(p => p.StockQuantity, f => f.Random.Int(0, 500))
        .RuleFor(p => p.IsActive, f => f.Random.Bool())
        .RuleFor(p => p.CreatedAt, f => f.Date.Past(2));

    public static Product Create()
    {
        return _faker.Generate();
    }

    public static List<Product> Create(int count)
    {
        return _faker.Generate(count);
    }

    public static Product CreateActive()
    {
        return _faker.Clone()
            .RuleFor(p => p.IsActive, _ => true)
            .Generate();
    }

    public static Product CreateInactive()
    {
        return _faker.Clone()
            .RuleFor(p => p.IsActive, _ => false)
            .Generate();
    }

    public static Product CreateWithPrice(decimal price)
    {
        return _faker.Clone()
            .RuleFor(p => p.Price, _ => price)
            .Generate();
    }

    public static Product CreateWithCategory(string category)
    {
        return _faker.Clone()
            .RuleFor(p => p.Category, _ => category)
            .Generate();
    }
}
```

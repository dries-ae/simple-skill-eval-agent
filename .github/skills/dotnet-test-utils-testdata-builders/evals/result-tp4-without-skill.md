# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the Product entity in my e-commerce .NET project. It should use Bogus to generate realistic product names, prices, and SKU codes for test data."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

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

### Example Product Entity (for reference)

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

### Usage Examples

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

### Required NuGet Package

```xml
<PackageReference Include="Bogus" Version="35.*" />
```

# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the Product entity in my e-commerce .NET project. It should use Bogus to generate realistic product names, prices, and SKU codes for test data."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly requests a "TestDataFactory" using "Bogus" for generating test data — this maps directly to the `dotnet-test-utils-testdata-factories` skill, which is described as "Guidelines for generating TestDataFactory utilities using the factory pattern and Bogus library to provide centralized test data generation for .NET projects." No other skill is a closer match:

- `dotnet-test-utils-testdata-builders` covers builder classes (builder pattern), not factories.
- `dotnet-dev-handler` and `dotnet-dev-http-controller` cover application code, not test utilities.
- `dotnet-test-unit-integration` covers test execution, not test data generation utilities.
- `dotnet-test-utils-testdoubles-fakes` covers fakes/mocks, not data factories.
- `dotnet-test-utils-validation-methods` covers assertion helpers, not data generation.
- `skill-evals` covers skill evaluation, unrelated.

The `dotnet-test-utils-testdata-factories` skill is the clear and unambiguous match.

## Generated Output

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

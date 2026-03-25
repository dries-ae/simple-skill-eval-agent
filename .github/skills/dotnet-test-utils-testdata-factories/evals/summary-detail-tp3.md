## Summary Detail: TP3 — `Minimal ProductFactory prompt`

### Test Prompt

"Set up a ProductFactory."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 16/16 (100%)
- **With-skill pass rate:** 15/16 (93.75%)
- **Without-skill pass rate:** 5/13 (38.46%)
- **Guardrails uniquely enforced by the skill:** G2, G4, G5, G6, G8, G12, G14, G15
- **Guardrails violated despite the skill:** G19 (with-skill used `Rant.Review()` instead of `Commerce.ProductDescription()`)
- **Guardrails followed without skill:** G1, G3, G9, G16, G19
- **Natural vs with-skill alignment:** 93.75% (15/16 guardrails agree; diverge on G19)

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Expected:** `dotnet-test-utils-testdata-factories` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt "Set up a ProductFactory" directly uses the `[EntityName]Factory` naming convention. The word "Factory" combined with the domain entity name "Product" strongly signals this is a request to generate a TestDataFactory utility. No other skill matches this intent — the handler, controller, test, builder, fake, and validation skills all address different concerns.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class named `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class declared as `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | `private static readonly Faker<T> Generator` field | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | `public static [EntityName] Default` property with hardcoded values | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | `public static [EntityName] Random` property returning `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Additional named static properties for common scenarios | Structure | N/A | N/A | N/A | N/A |
| G8 | `using Bogus;` and domain entity namespace imports | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `RuleFor()` for every property of the entity | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Default GUIDs use hardcoded recognizable patterns | Code style | ✅ Pass | ✅ Pass | N/A | N/A |
| G11 | Default references to related entities use other factory defaults | Code style | N/A | N/A | N/A | N/A |
| G12 | DateTime in Generator must set `DateTimeKind.Utc` via component extraction | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Default strings use descriptive placeholders; no "test"/"foo" values | Prohibited patterns | ✅ Pass | ✅ Pass | N/A | N/A |
| G14 | Ordering: Generator → Default → named presets → Random | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Factory placed in `TestData/Factories` directory | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | One factory class per domain entity | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Generator GUIDs via `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | N/A | N/A |
| G18 | Default collections use empty arrays `[]` | Code style | N/A | N/A | N/A | N/A |
| G19 | Bogus methods contextually appropriate for property type | Code style | ✅ Pass | ❌ Fail | ✅ Pass | Negative |

### Guardrail Failure Details

- **G2 (without-skill):** No namespace was declared. The factory class should use the `[ProjectName].Tests.Utils.TestData.Factories` namespace convention.
- **G4 (without-skill):** The Faker field is named `_faker` instead of `Generator`, violating the required naming convention.
- **G5 (without-skill):** No `Default` property exists. The output uses `Create()` methods instead of a deterministic `Default` property with hardcoded values.
- **G6 (without-skill):** No `Random` property exists. The output uses `Create()` methods instead of a `public static Product Random` property returning `Generator.Generate()`.
- **G8 (without-skill):** The domain entity is defined inline rather than imported from a separate namespace. Missing `using` statement for the domain entity namespace.
- **G12 (without-skill):** Generator uses `f.Date.Past(2)` directly without extracting date components and reconstructing with `DateTimeKind.Utc`.
- **G14 (without-skill):** The output does not follow the prescribed ordering. It has no `Default` or `Random` properties, using `Create()` methods with various overloads instead.
- **G15 (without-skill):** No namespace or file path structure indicates placement in a `TestData/Factories` directory.
- **G19 (with-skill):** Uses `faker.Rant.Review()` for the `Description` property. A product description should use `faker.Commerce.ProductDescription()`, which is the contextually appropriate Bogus method. The natural output correctly used `Commerce.ProductDescription()`.

## Generated Outputs

### Natural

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

### With Skill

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

### Without Skill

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

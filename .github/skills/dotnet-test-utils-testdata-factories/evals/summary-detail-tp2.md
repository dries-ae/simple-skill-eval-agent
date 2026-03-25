## Summary Detail: TP2 — `Order factory with Default and Random`

### Test Prompt

"I need a Bogus-based factory for generating test data for an `Order` domain object. Properties are Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Items (List<string>). Keep it simple — just Default and Random."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 16/16 (100%)
- **With-skill pass rate:** 15/16 (93.75%)
- **Without-skill pass rate:** 5/16 (31.25%)
- **Guardrails uniquely enforced by the skill:** G2, G4, G5, G6, G8, G10, G12, G13, G14, G17, G18
- **Guardrails violated despite the skill:** G19
- **Guardrails followed without skill:** G1, G3, G9, G16, G19
- **Natural vs with-skill alignment:** 93.75% (15/16 applicable guardrails agree)

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Expected:** `dotnet-test-utils-testdata-factories` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks for a "Bogus-based factory for generating test data" with `Default` and `Random` properties, which maps directly to the `dotnet-test-utils-testdata-factories` skill's description of generating TestDataFactory utilities leveraging the Bogus library. No other skill is a candidate.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace must follow `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must be declared as `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Must contain a `private static readonly Faker<T> Generator` field | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Must have a `public static [EntityName] Default` property returning a deterministic instance | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Must have a `public static [EntityName] Random` property returning `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | May include additional named static properties for common test scenarios | Structure | N/A | N/A | N/A | N/A |
| G8 | Must include `using Bogus;` and the domain entity namespace | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Generator must configure `.RuleFor()` for EVERY property of the entity | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Default GUIDs must use hardcoded, recognizable patterns | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Default properties referencing related entities must use other factory defaults | Code style | N/A | N/A | N/A | N/A |
| G12 | DateTime values in Generator must always set `DateTimeKind.Utc` by extracting components | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Default string values must use descriptive placeholders; non-descriptive values prohibited | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Generator field first, then Default, then named properties, then Random last | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Factories must be placed in `TestData/Factories` directory | Structure | N/A | N/A | N/A | N/A |
| G16 | One factory class per domain entity | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Generator RuleFor GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Default collections should use empty arrays `[]` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Bogus methods must be contextually appropriate for the property type | Code style | ✅ Pass | ❌ Fail | ✅ Pass | Negative |

### Guardrail Failure Details

- **G2 (Without Skill):** No namespace declaration present. The factory class is defined without any namespace, violating the required `[ProjectName].Tests.Utils.TestData.Factories` convention.
- **G4 (Without Skill):** No `private static readonly Faker<T> Generator` field. Instead, a local `Faker<Order>` is instantiated inside the `Random()` method each time it is called.
- **G5 (Without Skill):** `Default` is declared as a method (`public static Order Default()`) rather than a property (`public static Order Default`).
- **G6 (Without Skill):** `Random` is declared as a method (`public static Order Random()`) rather than a property, and does not reference a `Generator` field since none exists.
- **G8 (Without Skill):** `using Bogus;` is present, but the domain entity namespace import is missing. The `Order` class and `OrderStatus` enum are defined inline rather than imported.
- **G10 (Without Skill):** Default GUIDs use `Guid.Parse("00000000-0000-0000-0000-000000000001")` which is not a recognizable repeating-character pattern like `"11111111-aaaa-aaaa-aaaa-111111111111"`.
- **G12 (Without Skill):** Generator uses `f.Date.Past(1)` without extracting components and reconstructing with `DateTimeKind.Utc`.
- **G13 (Without Skill):** Default Items collection contains `"Item1"` and `"Item2"`, which are non-descriptive numbered values similar to the prohibited pattern `"string1"`.
- **G14 (Without Skill):** No `Generator` field exists, and `Default` and `Random` are methods rather than properties, so the required ordering pattern (Generator → Default → named → Random) is not followed.
- **G17 (Without Skill):** Generator uses `f.Random.Guid()` instead of the required `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.
- **G18 (Without Skill):** Default Items is `new List<string> { "Item1", "Item2" }` instead of an empty array `[]`.
- **G19 (With Skill):** Items RuleFor uses `faker.Lorem.Word()` which generates random Latin words. For order items, `faker.Commerce.ProductName()` would be contextually appropriate.

## Generated Outputs

### Natural

```csharp
using Bogus;
using TodoApi.Core.Orders;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker<Order> Generator = new Faker<Order>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.OrderDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(1, 1000))
        .RuleFor(x => x.Status, faker => faker.PickRandom<OrderStatus>())
        .RuleFor(x => x.Items, faker => faker.Make(3, () => faker.Commerce.ProductName()));

    public static Order Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            OrderDate = new DateTime(),
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            Items = []
        };

    public static Order Random
        => Generator.Generate();
}
```

### With Skill

```csharp
using Bogus;
using TodoApi.Core.Orders;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker<Order> Generator = new Faker<Order>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.OrderDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(1, 1000))
        .RuleFor(x => x.Status, faker => faker.PickRandom<OrderStatus>())
        .RuleFor(x => x.Items, faker => faker.Make(3, () => faker.Lorem.Word()));

    public static Order Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            OrderDate = new DateTime(),
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            Items = []
        };

    public static Order Random
        => Generator.Generate();
}
```

### Without Skill

```csharp
public enum OrderStatus
{
    Pending,
    Confirmed,
    Shipped,
    Delivered,
    Cancelled
}

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; }
    public List<string> Items { get; set; } = new();
}
```

```csharp
using Bogus;

public static class OrderFactory
{
    public static Order Default()
    {
        return new Order
        {
            Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
            CustomerId = Guid.Parse("00000000-0000-0000-0000-000000000002"),
            OrderDate = new DateTime(2026, 1, 1, 12, 0, 0, DateTimeKind.Utc),
            TotalAmount = 100.00m,
            Status = OrderStatus.Pending,
            Items = new List<string> { "Item1", "Item2" }
        };
    }

    public static Order Random()
    {
        var faker = new Faker<Order>()
            .RuleFor(o => o.Id, f => f.Random.Guid())
            .RuleFor(o => o.CustomerId, f => f.Random.Guid())
            .RuleFor(o => o.OrderDate, f => f.Date.Past(1))
            .RuleFor(o => o.TotalAmount, f => f.Finance.Amount(10, 5000))
            .RuleFor(o => o.Status, f => f.PickRandom<OrderStatus>())
            .RuleFor(o => o.Items, f => f.Make(f.Random.Int(1, 5), () => f.Commerce.ProductName()).ToList());

        return faker.Generate();
    }
}
```

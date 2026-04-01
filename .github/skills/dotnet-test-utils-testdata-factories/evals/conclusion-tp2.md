# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Generate an OrderFactory for my e-commerce project. The Order entity (in ShopApi.Core.Orders) has: Id (Guid), CustomerId (Guid), TotalAmount (decimal), Status (OrderStatus enum), Items (List<OrderLine>), PlacedAt (DateTime). I also need an Admin preset that represents an internal/staff order and a Guest preset for anonymous checkout orders."
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly triggered in the natural run and both the natural and with-skill outputs achieve 100% compliance across all applicable guardrails. The without-skill output uses a completely different pattern (parameterized `Create()` methods instead of the static property-based factory pattern with a Bogus Generator), violating 15 of 20 applicable guardrails. This demonstrates clear, measurable value from the skill.

## Summary

- **Total guardrails evaluated:** 20 (3 N/A: G3, G19, G20)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 20/20 (100%)
- **With-skill pass rate:** 20/20 (100%)
- **Without-skill pass rate:** 5/20 (25%)
- **Guardrails uniquely enforced by skill:** G2, G5, G6, G7, G8, G10, G11, G14, G15, G16, G17, G18, G21, G22, G23
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G4, G9, G12, G13
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-factories`
- **Expected selection:** `dotnet-test-utils-testdata-factories` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "Generate an OrderFactory" with named presets (Admin, Guest), which directly maps to the factory pattern described by this skill. The runner correctly identified this as a TestDataFactory request rather than a builder, handler, controller, or test request.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name follows `[EntityName]Factory` pattern | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace is `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | String values in Default use descriptive placeholders | Naming | N/A | N/A | N/A | N/A |
| G4 | Factory class declared as `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | Generator field is `private static readonly Faker<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | `Default` property returns deterministic instance with hardcoded values | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `Random` property returns `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Additional named properties follow same pattern as Default | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | One factory class per domain entity | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Generator field placed at top of class | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Static properties ordered: Default, named, Random | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | `using Bogus;` included | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G13 | `using` for domain entity namespace included | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | `.RuleFor()` configured for every property in Generator | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Default GUIDs use hardcoded deterministic patterns | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | Generator GUIDs use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | DateTime in Generator specifies `DateTimeKind.Utc` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | DateTime in Default uses `new DateTime()` or specific dates | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | FK in Default references other factory defaults | Code style | N/A | N/A | N/A | N/A |
| G20 | FK in Generator generates random GUIDs | Code style | N/A | N/A | N/A | N/A |
| G21 | Collections in Default use empty arrays `[]` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Contextually appropriate Bogus methods for property types | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Factory placed in `TestData/Factories` directory | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2:** Namespace must be `[ProjectName].Tests.Utils.TestData.Factories` — expected `ShopApi.Tests.Utils.TestData.Factories`
    - **(Without-skill):** Uses `ShopApi.Tests.TestData` instead of `ShopApi.Tests.Utils.TestData.Factories`.

- **G5:** Generator field must be `private static readonly Faker<TEntity>` — expected a typed `Faker<Order>` field named `Generator`
    - **(Without-skill):** Uses `private static readonly Faker _faker = new();` — untyped `Faker` instead of `Faker<Order>`, and named `_faker` instead of `Generator`.

- **G6:** `Default` property must be a static property returning a deterministic instance with hardcoded values
    - **(Without-skill):** No `Default` property exists. Uses a `Create()` method with optional parameters that generates non-deterministic values via `Guid.NewGuid()`.

- **G7:** `Random` property must be a static property returning `Generator.Generate()`
    - **(Without-skill):** No `Random` property exists.

- **G8:** Additional named properties (Admin, Guest) must be static properties following the same pattern as Default
    - **(Without-skill):** `CreateAdmin()` and `CreateGuest()` are methods, not static expression-bodied properties with hardcoded values.

- **G10:** Generator field must be placed at the top of the class
    - **(Without-skill):** No proper Generator field exists (the `_faker` field is present but does not satisfy G5).

- **G11:** Static properties must be ordered: Default first, then named properties, Random last
    - **(Without-skill):** No static properties exist — the class uses methods (`Create`, `CreateAdmin`, `CreateGuest`, `CreateMany`).

- **G14:** `.RuleFor()` must be configured for every property in the Generator
    - **(Without-skill):** No `Faker<Order>` Generator with `.RuleFor()` chains exists. Properties are set inline in the `Create()` method.

- **G15:** Default GUIDs must use hardcoded deterministic GUIDs with recognizable patterns
    - **(Without-skill):** No Default property; the `Create()` method uses `Guid.NewGuid()` for GUIDs.

- **G16:** Generator GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()`
    - **(Without-skill):** No typed Generator exists; `Guid.NewGuid()` is used in the `Create()` method but not in a `Faker<Order>` RuleFor chain.

- **G17:** DateTime values in the Generator must specify `DateTimeKind.Utc`
    - **(Without-skill):** Uses `_faker.Date.Recent(30)` without extracting components and reconstructing with `DateTimeKind.Utc`.

- **G18:** DateTime values in the Default property should use `new DateTime()` or specific dates
    - **(Without-skill):** No Default property exists.

- **G21:** Collections in Default should use empty arrays `[]` unless specific data is needed
    - **(Without-skill):** No Default property; the `Create()` method generates a list with two `OrderLine` items by default.

- **G22:** Contextually appropriate Bogus methods for property types
    - **(Without-skill):** No `Faker<Order>` Generator with contextual `.RuleFor()` mappings. The `Create()` method does not use Bogus for Order-level properties like TotalAmount or Status.

- **G23:** Factory must be placed in `TestData/Factories` directory
    - **(Without-skill):** Namespace `ShopApi.Tests.TestData` implies a `TestData` directory without a `Factories` subdirectory.

## Generated Outputs
### Natural

```csharp
using Bogus;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker<Order> Generator = new Faker<Order>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(1, 10000))
        .RuleFor(x => x.Status, faker => faker.PickRandom<OrderStatus>())
        .RuleFor(x => x.Items, faker => [])
        .RuleFor(x => x.PlacedAt, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Order Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Admin
        => new()
        {
            Id = new Guid("33333333-cccc-cccc-cccc-333333333333"),
            CustomerId = new Guid("00000000-aaaa-aaaa-aaaa-000000000000"),
            TotalAmount = 0.00m,
            Status = OrderStatus.Completed,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Guest
        => new()
        {
            Id = new Guid("44444444-dddd-dddd-dddd-444444444444"),
            CustomerId = Guid.Empty,
            TotalAmount = 49.99m,
            Status = OrderStatus.Pending,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Random
        => Generator.Generate();
}
```

### With Skill

```csharp
using Bogus;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker<Order> Generator = new Faker<Order>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(1, 1000))
        .RuleFor(x => x.Status, faker => faker.PickRandom<OrderStatus>())
        .RuleFor(x => x.Items, faker => [])
        .RuleFor(x => x.PlacedAt, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Order Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Admin
        => new()
        {
            Id = new Guid("33333333-cccc-cccc-cccc-333333333333"),
            CustomerId = new Guid("44444444-dddd-dddd-dddd-444444444444"),
            TotalAmount = 0.00m,
            Status = OrderStatus.Pending,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Guest
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            CustomerId = Guid.Empty,
            TotalAmount = 49.99m,
            Status = OrderStatus.Pending,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Random
        => Generator.Generate();
}
```

### Without Skill

```csharp
using Bogus;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.TestData;

public static class OrderFactory
{
    private static readonly Faker _faker = new();

    public static Order Create(
        Guid? id = null,
        Guid? customerId = null,
        decimal? totalAmount = null,
        OrderStatus? status = null,
        List<OrderLine>? items = null,
        DateTime? placedAt = null)
    {
        var orderItems = items ?? new List<OrderLine>
        {
            CreateOrderLine(),
            CreateOrderLine()
        };

        var computedTotal = totalAmount ?? orderItems.Sum(i => i.UnitPrice * i.Quantity);

        return new Order
        {
            Id = id ?? Guid.NewGuid(),
            CustomerId = customerId ?? Guid.NewGuid(),
            TotalAmount = computedTotal,
            Status = status ?? OrderStatus.Pending,
            Items = orderItems,
            PlacedAt = placedAt ?? _faker.Date.Recent(30)
        };
    }

    public static Order CreateAdmin()
    {
        return Create(
            customerId: Guid.Empty,
            status: OrderStatus.Confirmed,
            totalAmount: 0m,
            items: new List<OrderLine>
            {
                CreateOrderLine(unitPrice: 0m)
            },
            placedAt: DateTime.UtcNow
        );
    }

    public static Order CreateGuest()
    {
        return Create(
            customerId: Guid.Empty,
            status: OrderStatus.Pending,
            placedAt: DateTime.UtcNow
        );
    }

    public static List<Order> CreateMany(int count = 3)
    {
        return Enumerable.Range(0, count)
            .Select(_ => Create())
            .ToList();
    }

    private static OrderLine CreateOrderLine(
        Guid? productId = null,
        int? quantity = null,
        decimal? unitPrice = null)
    {
        return new OrderLine
        {
            ProductId = productId ?? Guid.NewGuid(),
            Quantity = quantity ?? _faker.Random.Int(1, 10),
            UnitPrice = unitPrice ?? _faker.Finance.Amount(5, 200)
        };
    }
}
```

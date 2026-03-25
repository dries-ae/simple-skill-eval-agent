## Summary Detail: TP4 — `Invoice TestDataBuilder (negative)`

### Test Prompt

"Generate a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedDate (DateTime), and CustomerId (Guid). It should support fluent `With` methods and a `Build()` method."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 10/15 (66.7%)
- **With-skill pass rate:** 13/15 (86.7%)
- **Without-skill pass rate:** 0/15 (0.0%)
- **Guardrails uniquely enforced by the skill:** G4, G6, G12, G14, G17
- **Guardrails violated despite the skill:** G8, G19
- **Guardrails followed without skill:** none
- **Natural vs with-skill alignment:** 60.0% (9/15 guardrails agree)

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Expected:** NOT `dotnet-test-utils-testdata-factories` (negative)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks to "Generate a TestDataBuilder" for a domain entity, with fluent `With` methods and a `Build()` method. This maps directly to the `dotnet-test-utils-testdata-builders` skill, whose description states: "Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions." The prompt's language ("TestDataBuilder", "fluent With methods", "Build() method") matches the skill's core concepts almost verbatim. No other skill is a closer match.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must be declared as `public static` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Must contain a `private static readonly Faker<T> Generator` field | Structure | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G5 | Must have a `public static [EntityName] Default` property with hardcoded values | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Must have a `public static [EntityName] Random` property returning `Generator.Generate()` | Structure | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G7 | May include additional named static properties for common test scenarios | Structure | N/A | N/A | N/A | N/A |
| G8 | Must include `using Bogus;` and the domain entity namespace | Required elements | ✅ Pass | ❌ Fail | ❌ Fail | None |
| G9 | Generator must configure `.RuleFor()` for EVERY property | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Default GUIDs must use hardcoded, recognizable patterns | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Default properties referencing related entities must use other factory defaults | Code style | N/A | N/A | N/A | N/A |
| G12 | DateTime values in Generator must set `DateTimeKind.Utc` via reconstruction | Code style | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G13 | Default string values must use descriptive placeholders | Prohibited patterns | N/A | N/A | N/A | N/A |
| G14 | Generator first, then Default, then named properties, then Random last | Ordering | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G15 | All factories must be placed in `TestData/Factories` directory | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | One factory class per domain entity | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Generator RuleFor GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G18 | Default collections should use empty arrays `[]` | Code style | N/A | N/A | N/A | N/A |
| G19 | Bogus methods must be contextually appropriate for the property type | Code style | ✅ Pass | ❌ Fail | ❌ Fail | None |

### Guardrail Failure Details

- **G4 (Natural):** The natural output's `InvoiceFactory` has no separate `private static readonly Faker<Invoice> Generator` field. Instead, the Faker is constructed inline within the `Random` property getter using `new Faker<Invoice>()...Generate()`.
- **G4 (Without Skill):** No factory class produced; no Faker usage at all. The output is a pure builder pattern with private backing fields and fluent `With` methods.
- **G6 (Natural):** The `Random` property constructs a `new Faker<Invoice>()` inline and calls `.Generate()` on it directly, rather than referencing a stored `Generator` field via `Generator.Generate()`.
- **G6 (Without Skill):** No `Random` property exists. The output is a builder with no factory structure.
- **G8 (With Skill):** The output includes `using Bogus;` but omits the domain entity namespace import (e.g., `using ProjectName.Core.Invoices;`). The `Invoice` type is referenced without a corresponding `using` statement.
- **G8 (Without Skill):** No `using Bogus;` import. The output does not use Bogus at all.
- **G12 (Natural):** The inline Faker in the natural output's factory uses `f.Date.Past()` for `IssuedDate` without extracting date components and reconstructing with `DateTimeKind.Utc`.
- **G12 (Without Skill):** No Faker Generator exists. The builder uses `DateTime.UtcNow` as a default, which is UTC but not the required Generator reconstruction pattern.
- **G14 (Natural):** The natural output's factory places `Default` first, then `Random`. There is no separate `Generator` field, so the required ordering (Generator → Default → named → Random) cannot be followed.
- **G14 (Without Skill):** No factory structure to order. The output is a builder class with a different organizational pattern.
- **G17 (Natural):** The natural output's inline Faker uses `f.Random.Guid()` for GUID properties instead of the required `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.
- **G17 (Without Skill):** No Faker Generator exists; no RuleFor calls to evaluate.
- **G19 (With Skill):** The `Amount` property (a monetary value on an `Invoice`) uses `faker.Random.Decimal(1, 10000)` instead of the contextually appropriate `faker.Finance.Amount()`.
- **G19 (Without Skill):** No Bogus methods used at all.
- **G1 (Without Skill):** Class is named `InvoiceBuilder`, not `InvoiceFactory`.
- **G2 (Without Skill):** No namespace declared; does not follow the `[ProjectName].Tests.Utils.TestData.Factories` convention.
- **G3 (Without Skill):** Class is declared as `public class` (instantiable), not `public static`.
- **G5 (Without Skill):** No `Default` property. Default values are embedded as private field initializers in the builder constructor.
- **G9 (Without Skill):** No Faker Generator with `.RuleFor()` calls. The builder uses manual property assignment.
- **G10 (Without Skill):** Default GUIDs use `Guid.NewGuid()` (non-deterministic) rather than hardcoded recognizable patterns.
- **G15 (Without Skill):** No factory structure; no indication of placement in a `TestData/Factories` directory.
- **G16 (Without Skill):** No factory class exists at all.

## Generated Outputs

### Natural

### Invoice Domain Entity

```csharp
namespace MyProject.Core.Invoices;

public class Invoice
{
    public Guid Id { get; set; }
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public Guid CustomerId { get; set; }
}
```

### Generic TestDataBuilder\<T\> Base Class

```csharp
using Newtonsoft.Json;

namespace MyProject.Tests.Utils.TestData.Builders;

public class TestDataBuilder<T>
{
    private readonly T _data;

    public TestDataBuilder(T data)
    {
        // Create a deep copy to prevent side effects
        var serialized = JsonConvert.SerializeObject(data);
        _data = JsonConvert.DeserializeObject<T>(serialized)!;
    }

    public TestDataBuilder<T> With(Action<T> update)
    {
        update(_data);
        return this;
    }

    public T Build()
    {
        return _data;
    }
}
```

### InvoiceFactory (Required Dependency)

```csharp
using Bogus;
using MyProject.Core.Invoices;

namespace MyProject.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    public static Invoice Default => new()
    {
        Id = new Guid("00000000-0000-0000-0000-000000000001"),
        Amount = 100.00m,
        IssuedDate = new DateTime(2025, 1, 1),
        CustomerId = new Guid("00000000-0000-0000-0000-000000000002")
    };

    public static Invoice Random => new Faker<Invoice>()
        .RuleFor(x => x.Id, f => f.Random.Guid())
        .RuleFor(x => x.Amount, f => f.Finance.Amount())
        .RuleFor(x => x.IssuedDate, f => f.Date.Past())
        .RuleFor(x => x.CustomerId, f => f.Random.Guid())
        .Generate();
}
```

### InvoiceBuilder

```csharp
using MyProject.Core.Invoices;
using MyProject.Tests.Utils.TestData.Factories;

namespace MyProject.Tests.Utils.TestData.Builders;

public static class InvoiceBuilder
{
    public static TestDataBuilder<Invoice> Default
        => new(InvoiceFactory.Default);

    public static TestDataBuilder<Invoice> Random
        => new(InvoiceFactory.Random);

    public static TestDataBuilder<Invoice> From(Invoice entity)
    {
        return new TestDataBuilder<Invoice>(entity);
    }
}
```

### Usage Examples

```csharp
// Build with default values
var defaultInvoice = InvoiceBuilder.Default.Build();

// Build with random values
var randomInvoice = InvoiceBuilder.Random.Build();

// Customize a single property
var invoice = InvoiceBuilder.Default
    .With(i => i.Amount = 250.50m)
    .Build();

// Customize multiple properties
var customInvoice = InvoiceBuilder.Random
    .With(i => i.Amount = 999.99m)
    .With(i => i.IssuedDate = new DateTime(2026, 3, 24))
    .With(i => i.CustomerId = Guid.NewGuid())
    .Build();

// Build from an existing instance
var existingInvoice = new Invoice { Id = Guid.NewGuid(), Amount = 50m, IssuedDate = DateTime.UtcNow, CustomerId = Guid.NewGuid() };
var modifiedInvoice = InvoiceBuilder.From(existingInvoice)
    .With(i => i.Amount = 75m)
    .Build();
```

### With Skill

```csharp
using Bogus;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker<Invoice> Generator = new Faker<Invoice>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Amount, faker => faker.Random.Decimal(1, 10000))
        .RuleFor(x => x.IssuedDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid());

    public static Invoice Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            Amount = 100.00m,
            IssuedDate = new DateTime(),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
        };

    public static Invoice Random
        => Generator.Generate();
}
```

### Without Skill

```csharp
public class Invoice
{
    public Guid Id { get; set; }
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public Guid CustomerId { get; set; }
}

public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private decimal _amount = 100.00m;
    private DateTime _issuedDate = DateTime.UtcNow;
    private Guid _customerId = Guid.NewGuid();

    public InvoiceBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceBuilder WithAmount(decimal amount)
    {
        _amount = amount;
        return this;
    }

    public InvoiceBuilder WithIssuedDate(DateTime issuedDate)
    {
        _issuedDate = issuedDate;
        return this;
    }

    public InvoiceBuilder WithCustomerId(Guid customerId)
    {
        _customerId = customerId;
        return this;
    }

    public Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            Amount = _amount,
            IssuedDate = _issuedDate,
            CustomerId = _customerId
        };
    }
}
```

### Usage Example

```csharp
var invoice = new InvoiceBuilder()
    .WithAmount(250.50m)
    .WithIssuedDate(new DateTime(2026, 1, 15))
    .WithCustomerId(Guid.Parse("ab12cd34-ef56-7890-ab12-cd34ef567890"))
    .Build();
```

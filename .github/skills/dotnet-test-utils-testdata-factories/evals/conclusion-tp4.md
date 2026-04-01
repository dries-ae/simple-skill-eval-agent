# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for my Invoice entity so I can fluently configure test instances with .WithCustomerId() and .WithAmount() methods. The builder should extend a generic base class and include a static Default preset."
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Test case type:** Negative

## Verdict

SKILL EFFECTIVE

The skill was correctly not triggered in the natural run — the runner identified this as a TestDataBuilder request and selected `dotnet-test-utils-testdata-builders` instead. When the factory skill was explicitly forced (with-skill), it produced fully compliant factory output (20/20 guardrails), demonstrating that the skill's guardrails are well-defined and effective when applied. The clear separation between the factory and builder skill domains prevented misselection.

## Summary

- **Total guardrails evaluated:** 23
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 11/16 (68.8%) — 7 guardrails N/A (no factory properties to evaluate)
- **With-skill pass rate:** 20/20 (100.0%) — 3 guardrails N/A
- **Without-skill pass rate:** 0/0 (N/A) — all 23 guardrails N/A (no factory code produced)
- **Guardrails uniquely enforced by skill:** G3, G5, G7, G10, G14, G16, G17, G18, G20
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none (no factory code produced)
- **Natural vs with-skill alignment:** 60.9% (14/23 guardrails agree)

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** NOT `dotnet-test-utils-testdata-factories` (negative)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "TestDataBuilder" with fluent `.WithCustomerId()` and `.WithAmount()` methods and a generic base class — all hallmarks of the builder pattern. The runner correctly identified this as a `dotnet-test-utils-testdata-builders` request rather than a factory request, despite the overlapping "Default preset" terminology.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | N/A | None |
| G2 | Namespace `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | N/A | None |
| G3 | Descriptive placeholders in Default strings | Naming | N/A | ✅ Pass | N/A | Positive |
| G4 | Factory class `public static` | Structure | ✅ Pass | ✅ Pass | N/A | None |
| G5 | Generator `private static readonly Faker<TEntity>` | Structure | ❌ Fail | ✅ Pass | N/A | Positive |
| G6 | `Default` returns deterministic instance with hardcoded values | Structure | ✅ Pass | ✅ Pass | N/A | None |
| G7 | `Random` returns `Generator.Generate()` | Structure | ❌ Fail | ✅ Pass | N/A | Positive |
| G8 | Additional named properties optional | Structure | N/A | N/A | N/A | None |
| G9 | One factory per entity | Structure | ✅ Pass | ✅ Pass | N/A | None |
| G10 | Generator field at top of class | Ordering | ❌ Fail | ✅ Pass | N/A | Positive |
| G11 | Default first, named props, Random last | Ordering | ✅ Pass | ✅ Pass | N/A | None |
| G12 | `using Bogus;` included | Required elements | ✅ Pass | ✅ Pass | N/A | None |
| G13 | Using for entity namespace | Required elements | ✅ Pass | ✅ Pass | N/A | None |
| G14 | `.RuleFor()` for every property in Generator | Required elements | ❌ Fail | ✅ Pass | N/A | Positive |
| G15 | Default GUIDs: hardcoded with recognizable patterns | Code style | ✅ Pass | ✅ Pass | N/A | None |
| G16 | Generator GUIDs: `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ❌ Fail | ✅ Pass | N/A | Positive |
| G17 | DateTime in Generator: `DateTimeKind.Utc` | Code style | N/A | ✅ Pass | N/A | Positive |
| G18 | DateTime in Default: `new DateTime()` or specific dates | Code style | N/A | ✅ Pass | N/A | Positive |
| G19 | FK in Default: reference other factory defaults | Code style | N/A | N/A | N/A | None |
| G20 | FK in Generator: generate random GUIDs | Code style | N/A | ✅ Pass | N/A | Positive |
| G21 | Collections in Default: empty arrays | Code style | N/A | N/A | N/A | None |
| G22 | Contextually appropriate Bogus methods | Code style | ✅ Pass | ✅ Pass | N/A | None |
| G23 | Factories in `TestData/Factories` directory | Architecture | ✅ Pass | ✅ Pass | N/A | None |

### Guardrail Failure Details

- **G5:** Generator `private static readonly Faker<TEntity>` — Expected a `Faker<Invoice>` field named `Generator`
    - **(Natural):** The factory declares `private static readonly Faker Faker = new()` — uses untyped `Faker` instead of `Faker<Invoice>`, and the field is named `Faker` instead of `Generator`.

- **G7:** `Random` returns `Generator.Generate()` — Expected the Random property to delegate to Generator
    - **(Natural):** The `Random` property manually constructs a new Invoice instance using inline `Faker.Random.Guid()` calls instead of returning `Generator.Generate()`.

- **G10:** Generator field at top of class — Expected a `Generator` field positioned as the first member
    - **(Natural):** No `Generator` field exists (the field is named `Faker` and is untyped), so this structural requirement cannot be satisfied.

- **G14:** `.RuleFor()` for every property in Generator — Expected the Generator to configure all entity properties via `.RuleFor()`
    - **(Natural):** No `Faker<Invoice>` Generator with `.RuleFor()` configuration exists. The factory uses an untyped `Faker` instance with inline method calls in the `Random` property.

- **G16:** Generator GUIDs: `faker.Database.Random.Uuid()` or `Guid.NewGuid()` — Expected one of the two specified methods for GUID generation
    - **(Natural):** Uses `Faker.Random.Guid()` which is a different Bogus API method not specified in the guardrail.

## Generated Outputs
### Natural

### Generic Base Class — `TestDataBuilder<T>`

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

### Invoice Builder — `InvoiceBuilder`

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

    public static TestDataBuilder<Invoice> From(Invoice invoice)
    {
        return new TestDataBuilder<Invoice>(invoice);
    }
}
```

### Invoice Factory — `InvoiceFactory`

```csharp
using Bogus;
using MyProject.Core.Invoices;

namespace MyProject.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker Faker = new();

    public static Invoice Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        CustomerId = Guid.Parse("00000000-0000-0000-0000-000000000002"),
        Amount = 100.00m,
    };

    public static Invoice Random => new()
    {
        Id = Faker.Random.Guid(),
        CustomerId = Faker.Random.Guid(),
        Amount = Faker.Finance.Amount(),
    };
}
```

### Usage Examples

```csharp
// Build with default values
var invoice = InvoiceBuilder.Default.Build();

// Customize CustomerId
var invoice = InvoiceBuilder.Default
    .With(i => i.CustomerId = Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .Build();

// Customize Amount
var invoice = InvoiceBuilder.Random
    .With(i => i.Amount = 250.50m)
    .Build();

// Chain multiple customizations (equivalent to .WithCustomerId().WithAmount())
var invoice = InvoiceBuilder.Default
    .With(i => i.CustomerId = Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .With(i => i.Amount = 999.99m)
    .Build();

// Build from an existing instance
var existing = GetExistingInvoice();
var modified = InvoiceBuilder.From(existing)
    .With(i => i.Amount = 0m)
    .Build();
```

> **Note:** The skill's builder pattern uses a generic `.With(Action<T>)` method rather than dedicated `.WithCustomerId()` / `.WithAmount()` methods. This is by design — the generic `With()` approach provides the same fluent configuration capability for any property without requiring per-property methods, keeping the builder lean and consistent across all entity types.

### With Skill

> **Note:** The applied skill (`dotnet-test-utils-testdata-factories`) provides guidelines for generating **TestDataFactory** classes — static factory classes that produce deterministic (`Default`) and randomized (`Random`) test data instances using the Bogus library. The skill does not cover the TestDataBuilder pattern (fluent `.With*()` methods, generic base class). Following the skill's instructions strictly, the output below is an `InvoiceFactory` conforming to the factory pattern defined in the skill.

```csharp
using Bogus;
using TodoApi.Core.Invoices;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker<Invoice> Generator = new Faker<Invoice>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Amount, faker => faker.Random.Decimal(1, 10000))
        .RuleFor(x => x.InvoiceDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.Description, faker => faker.Lorem.Sentence(3))
        .RuleFor(x => x.IsPaid, faker => faker.Random.Bool());

    public static Invoice Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            CustomerId = new Guid("66666666-ffff-ffff-ffff-666666666666"),
            Amount = 100.00m,
            InvoiceDate = new DateTime(),
            DueDate = new DateTime(),
            Description = "Default Description",
            IsPaid = false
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
    public Guid CustomerId { get; set; }
    public decimal Amount { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

```csharp
public abstract class TestDataBuilder<T>
{
    protected abstract T Build();

    public T Create() => Build();

    public static implicit operator T(TestDataBuilder<T> builder) => builder.Build();
}
```

```csharp
public class InvoiceBuilder : TestDataBuilder<Invoice>
{
    private Guid _id = Guid.NewGuid();
    private Guid _customerId = Guid.NewGuid();
    private decimal _amount = 100.00m;
    private DateTime _createdAt = DateTime.UtcNow;

    public static InvoiceBuilder Default => new InvoiceBuilder();

    public InvoiceBuilder WithCustomerId(Guid customerId)
    {
        _customerId = customerId;
        return this;
    }

    public InvoiceBuilder WithAmount(decimal amount)
    {
        _amount = amount;
        return this;
    }

    public InvoiceBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceBuilder WithCreatedAt(DateTime createdAt)
    {
        _createdAt = createdAt;
        return this;
    }

    protected override Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            CustomerId = _customerId,
            Amount = _amount,
            CreatedAt = _createdAt
        };
    }
}
```

### Usage Example

```csharp
// Using the Default preset
var invoice = InvoiceBuilder.Default.Create();

// Fluently configuring specific properties
var customInvoice = InvoiceBuilder.Default
    .WithCustomerId(Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .WithAmount(250.50m)
    .Create();

// Using implicit conversion
Invoice anotherInvoice = InvoiceBuilder.Default
    .WithAmount(999.99m);
```

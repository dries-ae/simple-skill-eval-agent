## Summary Detail: TP1 — `Invoice domain + DTO builder`

### Test Prompt

"Create a TestDataBuilder for the `Invoice` domain entity in our billing module. The Invoice has properties Id (Guid), InvoiceNumber (string), Amount (decimal), IssuedDate (DateTime), and Status (InvoiceStatus enum). The project namespace is BillingApi. Also create the corresponding InvoiceCreateDtoBuilder that maps from the Invoice entity to InvoiceCreateDto."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 13/13 (100%)
- **With-skill pass rate:** 16/16 (100%)
- **Without-skill pass rate:** 2/16 (12.5%)
- **Guardrails uniquely enforced by skill:** G1, G2, G5, G6, G7, G8, G9, G10, G12, G13, G14, G15, G17, G18
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G4
- **Natural vs with-skill alignment:** 83% (15/18 guardrails agree; G13–G15 are N/A in natural but Pass in with-skill)

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Expected:** `dotnet-test-utils-testdata-builders` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks to "Create a TestDataBuilder" for a domain entity and a corresponding DTO builder. This directly matches the **dotnet-test-utils-testdata-builders** skill. No other skill is a closer match — `dotnet-test-utils-testdata-factories` covers factory generation (a dependency of builders, but the prompt asks for builders, not factories), and the remaining skills are unrelated. The prompt's intent maps 1:1 to the `dotnet-test-utils-testdata-builders` skill.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Domain entity builders named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | DTO builders named `<DomainObject><DtoType>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | All builder classes must be static classes | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Every builder must include a `From()` method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Every builder must provide `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builder `From()` must accept a domain entity and map manually | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Complex DTO builders may accept multiple parameters using `params` | Structure | N/A | N/A | N/A | N/A |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy | Code style | N/A | ✅ Pass | ❌ Fail | Positive |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method | Code style | N/A | ✅ Pass | ❌ Fail | Positive |
| G15 | `TestDataBuilder<T>` must have a `Build()` method | Code style | N/A | ✅ Pass | ❌ Fail | Positive |
| G16 | Missing TestDataFactory must be generated via factories skill | Ordering | N/A | N/A | N/A | N/A |
| G17 | Builders must follow consistent APIs across all builders | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builders must use proper using statements for Core domain and Factories | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1 (Without Skill):** Namespace is `BillingApi.Tests.Builders` instead of placing builders in the `TestData/Builders` folder within a Test Utils project.
- **G2 (Without Skill):** Namespace is `BillingApi.Tests.Builders` instead of the required `BillingApi.Tests.Utils.TestData.Builders`.
- **G5 (Without Skill):** `InvoiceBuilder` and `InvoiceCreateDtoBuilder` are non-static instance classes (`public class`) instead of `public static class`.
- **G6 (Without Skill):** `Default()` is a static method returning `InvoiceBuilder` (the builder class itself) instead of a static property returning `TestDataBuilder<Invoice>`.
- **G7 (Without Skill):** Uses hardcoded default values (e.g., `"INV-001"`, `100.00m`) directly in the builder instead of delegating to a `TestDataFactory` class.
- **G8 (Without Skill):** `InvoiceBuilder` has no `From()` method at all. `InvoiceCreateDtoBuilder` has `FromInvoice()` instead of the required `From()` method.
- **G9 (Without Skill):** `InvoiceBuilder` provides `Default()` but no `Random` preset. `InvoiceCreateDtoBuilder` provides `Default()` but no `Random` preset.
- **G10 (Without Skill):** The method is named `FromInvoice()` instead of `From()`, and it returns `InvoiceCreateDtoBuilder` instead of `TestDataBuilder<InvoiceCreateDto>`.
- **G12 (Without Skill):** Builders use custom instance-based builder pattern with individual `With` methods per property instead of the generic `TestDataBuilder<T>` base class with `With(Action<T>)`.
- **G13 (Without Skill):** No `TestDataBuilder<T>` base class exists; no JSON serialization deep copy mechanism.
- **G14 (Without Skill):** No `TestDataBuilder<T>` base class; uses per-property `WithX()` methods instead of a generic `With(Action<T>)` method.
- **G15 (Without Skill):** `Build()` methods exist on the custom builder classes, but not on a `TestDataBuilder<T>` base class as required.
- **G17 (Without Skill):** `InvoiceBuilder` and `InvoiceCreateDtoBuilder` have inconsistent APIs — different static factory methods (`Default()`, `PaidInvoice()`, `OverdueInvoice()` vs. `Default()`, `FromInvoice()`, `FromInvoiceBuilder()`), different return types, and different patterns.
- **G18 (Without Skill):** No `using` statements referencing Core domain namespaces or Factories namespaces; all classes are in a flat `BillingApi.Tests.Builders` namespace.

## Generated Outputs

### Natural

### InvoiceBuilder.cs

```csharp
using BillingApi.Core.Billing;
using BillingApi.Tests.Utils.TestData.Factories;

namespace BillingApi.Tests.Utils.TestData.Builders;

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

### InvoiceCreateDtoBuilder.cs

```csharp
using BillingApi.Adapters.HttpControllers.Billing;
using BillingApi.Core.Billing;
using BillingApi.Tests.Utils.TestData.Factories;

namespace BillingApi.Tests.Utils.TestData.Builders;

public static class InvoiceCreateDtoBuilder
{
    public static TestDataBuilder<InvoiceCreateDto> Default
        => From(InvoiceFactory.Default);

    public static TestDataBuilder<InvoiceCreateDto> Random
        => From(InvoiceFactory.Random);

    public static TestDataBuilder<InvoiceCreateDto> From(Invoice entity)
    {
        return new TestDataBuilder<InvoiceCreateDto>(new InvoiceCreateDto
        {
            Id = entity.Id,
            InvoiceNumber = entity.InvoiceNumber,
            Amount = entity.Amount,
            IssuedDate = entity.IssuedDate,
            Status = entity.Status,
        });
    }
}
```

### With Skill

### InvoiceBuilder.cs

```csharp
using BillingApi.Core.Invoices;
using BillingApi.Tests.Utils.TestData.Factories;

namespace BillingApi.Tests.Utils.TestData.Builders;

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

### InvoiceCreateDtoBuilder.cs

```csharp
using BillingApi.Adapters.HttpControllers.Invoices;
using BillingApi.Core.Invoices;
using BillingApi.Tests.Utils.TestData.Factories;

namespace BillingApi.Tests.Utils.TestData.Builders;

public static class InvoiceCreateDtoBuilder
{
    public static TestDataBuilder<InvoiceCreateDto> Default
        => From(InvoiceFactory.Default);

    public static TestDataBuilder<InvoiceCreateDto> Random
        => From(InvoiceFactory.Random);

    public static TestDataBuilder<InvoiceCreateDto> From(Invoice entity)
    {
        return new TestDataBuilder<InvoiceCreateDto>(new InvoiceCreateDto
        {
            Id = entity.Id,
            InvoiceNumber = entity.InvoiceNumber,
            Amount = entity.Amount,
            IssuedDate = entity.IssuedDate,
            Status = entity.Status,
        });
    }
}
```

### TestDataBuilder.cs (generic base class, if not already present)

```csharp
using Newtonsoft.Json;

namespace BillingApi.Tests.Utils.TestData.Builders;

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

### Without Skill

### InvoiceStatus.cs

```csharp
namespace BillingApi;

public enum InvoiceStatus
{
    Draft,
    Sent,
    Paid,
    Overdue,
    Cancelled
}
```

### Invoice.cs

```csharp
namespace BillingApi;

public class Invoice
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public InvoiceStatus Status { get; set; }
}
```

### InvoiceCreateDto.cs

```csharp
namespace BillingApi;

public class InvoiceCreateDto
{
    public string InvoiceNumber { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public InvoiceStatus Status { get; set; }
}
```

### InvoiceBuilder.cs

```csharp
namespace BillingApi.Tests.Builders;

public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _invoiceNumber = "INV-001";
    private decimal _amount = 100.00m;
    private DateTime _issuedDate = DateTime.UtcNow;
    private InvoiceStatus _status = InvoiceStatus.Draft;

    public InvoiceBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceBuilder WithInvoiceNumber(string invoiceNumber)
    {
        _invoiceNumber = invoiceNumber;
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

    public InvoiceBuilder WithStatus(InvoiceStatus status)
    {
        _status = status;
        return this;
    }

    public Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            InvoiceNumber = _invoiceNumber,
            Amount = _amount,
            IssuedDate = _issuedDate,
            Status = _status
        };
    }

    public static InvoiceBuilder Default() => new();

    public static InvoiceBuilder PaidInvoice() =>
        new InvoiceBuilder()
            .WithStatus(InvoiceStatus.Paid)
            .WithAmount(250.00m);

    public static InvoiceBuilder OverdueInvoice() =>
        new InvoiceBuilder()
            .WithStatus(InvoiceStatus.Overdue)
            .WithIssuedDate(DateTime.UtcNow.AddDays(-60));
}
```

### InvoiceCreateDtoBuilder.cs

```csharp
namespace BillingApi.Tests.Builders;

public class InvoiceCreateDtoBuilder
{
    private string _invoiceNumber = "INV-001";
    private decimal _amount = 100.00m;
    private DateTime _issuedDate = DateTime.UtcNow;
    private InvoiceStatus _status = InvoiceStatus.Draft;

    public InvoiceCreateDtoBuilder WithInvoiceNumber(string invoiceNumber)
    {
        _invoiceNumber = invoiceNumber;
        return this;
    }

    public InvoiceCreateDtoBuilder WithAmount(decimal amount)
    {
        _amount = amount;
        return this;
    }

    public InvoiceCreateDtoBuilder WithIssuedDate(DateTime issuedDate)
    {
        _issuedDate = issuedDate;
        return this;
    }

    public InvoiceCreateDtoBuilder WithStatus(InvoiceStatus status)
    {
        _status = status;
        return this;
    }

    public InvoiceCreateDto Build()
    {
        return new InvoiceCreateDto
        {
            InvoiceNumber = _invoiceNumber,
            Amount = _amount,
            IssuedDate = _issuedDate,
            Status = _status
        };
    }

    public static InvoiceCreateDtoBuilder FromInvoice(Invoice invoice)
    {
        return new InvoiceCreateDtoBuilder()
            .WithInvoiceNumber(invoice.InvoiceNumber)
            .WithAmount(invoice.Amount)
            .WithIssuedDate(invoice.IssuedDate)
            .WithStatus(invoice.Status);
    }

    public static InvoiceCreateDtoBuilder FromInvoiceBuilder(InvoiceBuilder invoiceBuilder)
    {
        var invoice = invoiceBuilder.Build();
        return FromInvoice(invoice);
    }

    public static InvoiceCreateDtoBuilder Default() => new();
}
```

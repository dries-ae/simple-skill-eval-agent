# Evaluation Conclusion

## Metadata
- **Test Prompt:** "How would I set up a builder for the `Invoice` entity and an `InvoiceDetailsDtoBuilder` that aggregates data from an Invoice and its related LineItem objects? We're working in a billing module for our ERP system `FinanceApi`. The InvoiceFactory doesn't exist yet."
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run, and both the natural and with-skill outputs achieved 100% guardrail compliance (19/19). The without-skill output followed only 2 of 19 guardrails (10.5%), producing a traditional mutable-field builder pattern instead of the required static-class/TestDataBuilder<T>/factory-delegation pattern. The delta of ~89.5 percentage points clearly demonstrates the skill's value.

## Summary

- **Total guardrails evaluated:** 19
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 19/19 (100%)
- **With-skill pass rate:** 19/19 (100%)
- **Without-skill pass rate:** 2/19 (10.5%)
- **Guardrails uniquely enforced by skill:** G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G2
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** `dotnet-test-utils-testdata-builders` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks about setting up "a builder for the `Invoice` entity" and an "`InvoiceDetailsDtoBuilder`" — terminology that directly maps to the skill's domain of TestDataBuilder classes. The runner correctly identified this over neighboring skills like `dotnet-test-utils-testdata-factories` (which is about factories, not builders) and other test utility skills.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Domain entity builders must be named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G3 | Builders must reside in the namespace `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | All builder classes must be static classes with static properties and methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Builders must use the generic `TestDataBuilder<T>` base class to wrap instances | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` for common presets | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Domain entity builders must include a `From({EntityName} entity)` method wrapping in `TestDataBuilder<T>` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | DTO builders must include a `From({EntityName} entity)` method accepting a domain entity | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builders must manually construct the DTO with property mappings inside the `From` method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Builders must provide at minimum `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | `TestDataBuilder<T>` must create a deep copy via JSON serialization (Newtonsoft.Json) in constructor | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | `TestDataBuilder<T>` must have a `With(Action<T> update)` method for fluent chaining | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | `TestDataBuilder<T>` must have a `Build()` method returning the configured instance | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Builders must be located in the `TestData/Builders` folder within the Test Utils project | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | When the required TestDataFactory does not exist, generate it using the factories skill | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Use expression-bodied properties (`=>`) for preset definitions | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builder classes must not be instantiable — only static members are allowed | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Complex DTO builders may accept multiple parameters in `From` to aggregate data from multiple sources | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G3:** Builders must reside in the namespace `{ProjectName}.Tests.Utils.TestData.Builders` — expected `FinanceApi.Tests.Utils.TestData.Builders`
    - **(Without Skill):** Used namespace `FinanceApi.Tests.Billing.Builders` instead of the required `FinanceApi.Tests.Utils.TestData.Builders`.

- **G4:** All builder classes must be static classes — expected `public static class`
    - **(Without Skill):** Both `InvoiceBuilder` and `InvoiceDetailsDtoBuilder` are declared as `public class` (non-static, instantiable) with instance methods and private fields.

- **G5:** Builders must use the generic `TestDataBuilder<T>` base class — expected builders to return/wrap `TestDataBuilder<T>`
    - **(Without Skill):** No `TestDataBuilder<T>` generic base class is used. Builders use a traditional mutable-field pattern with individual `WithX()` methods.

- **G6:** Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` — expected static `Default`/`Random` properties
    - **(Without Skill):** `InvoiceBuilder` has no static properties; it is an instance-based builder with no presets.

- **G7:** Builders must delegate to TestDataFactory classes for creating base instances — expected `InvoiceFactory.Default`/`.Random`
    - **(Without Skill):** No factory delegation occurs; hardcoded default values are used in private fields. The factory is mentioned only as a future note.

- **G8:** Domain entity builders must include a `From({EntityName} entity)` method — expected `From(Invoice entity)` returning `TestDataBuilder<Invoice>`
    - **(Without Skill):** `InvoiceBuilder` has no `From` method at all.

- **G9:** DTO builders must include a `From({EntityName} entity)` method — expected `From(Invoice invoice, ...)` 
    - **(Without Skill):** The method is named `FromInvoice` instead of `From`, violating the naming convention.

- **G10:** DTO builders must manually construct the DTO inside the `From` method — expected manual property mapping inside `From`
    - **(Without Skill):** While `FromInvoice` does manual mapping, the method is not named `From` as required, and it mutates builder state rather than returning a new `TestDataBuilder<T>`.

- **G11:** Builders must provide at minimum `Default` and `Random` static presets — expected both presets
    - **(Without Skill):** No `Default` or `Random` presets exist on any builder.

- **G12:** `TestDataBuilder<T>` must create a deep copy via JSON serialization — expected Newtonsoft.Json deep copy in constructor
    - **(Without Skill):** No `TestDataBuilder<T>` class exists; no deep copy mechanism is implemented.

- **G13:** `TestDataBuilder<T>` must have a `With(Action<T> update)` method — expected generic `With` accepting an `Action<T>`
    - **(Without Skill):** No generic `With(Action<T>)` method exists. Individual `WithX()` methods are used instead.

- **G14:** `TestDataBuilder<T>` must have a `Build()` method — expected on the generic base class
    - **(Without Skill):** Individual builders have `Build()` methods, but no generic `TestDataBuilder<T>` base class exists.

- **G15:** Builders must be located in `TestData/Builders` folder — expected `FinanceApi.Tests.Utils/TestData/Builders/`
    - **(Without Skill):** Builders are located in `test/FinanceApi.Tests/Billing/Builders/` instead of the required path.

- **G16:** When the required TestDataFactory does not exist, generate it — expected factory generation or skill delegation
    - **(Without Skill):** The factory is mentioned as a future task ("When you create the factory…") but is not generated. No cross-skill delegation occurs.

- **G17:** Use expression-bodied properties (`=>`) for preset definitions — expected `public static TestDataBuilder<T> Default => new(...)`
    - **(Without Skill):** No preset definitions exist, so expression-bodied syntax is not used.

- **G18:** Builder classes must not be instantiable — expected static classes only
    - **(Without Skill):** Both `InvoiceBuilder` and `InvoiceDetailsDtoBuilder` are non-static classes that are instantiated with `new InvoiceBuilder()`.

- **G19:** Complex DTO builders may accept multiple parameters in `From` — expected `From(Invoice invoice, params LineItem[] lineItems)`
    - **(Without Skill):** `FromInvoice` only accepts a single `Invoice` parameter. LineItems are accessed through the invoice's navigation property rather than being passed as separate parameters.

## Generated Outputs
### Natural

### 1. `InvoiceFactory` (prerequisite — generated per skill instruction to create missing factories)

Since the `InvoiceFactory` doesn't exist yet, it needs to be created first as builders depend on factory classes for base instances. Per the builder skill's instructions, the factory skill should be invoked when the required factory is missing. Below is the factory implementation:

```csharp
// File: FinanceApi.Tests.Utils/TestData/Factories/InvoiceFactory.cs

using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    public static Invoice Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        InvoiceNumber = "INV-0001",
        CustomerId = Guid.Parse("00000000-0000-0000-0000-000000000010"),
        IssueDate = new DateTime(2026, 1, 15, 0, 0, 0, DateTimeKind.Utc),
        DueDate = new DateTime(2026, 2, 15, 0, 0, 0, DateTimeKind.Utc),
        Status = InvoiceStatus.Draft,
        Currency = "EUR",
        TotalAmount = 1500.00m,
    };

    public static Invoice Random => CreateRandom();

    private static Invoice CreateRandom()
    {
        var faker = new Faker();
        return new Invoice
        {
            Id = faker.Random.Guid(),
            InvoiceNumber = $"INV-{faker.Random.Number(1000, 9999)}",
            CustomerId = faker.Random.Guid(),
            IssueDate = faker.Date.Past(1, DateTime.UtcNow),
            DueDate = faker.Date.Future(1, DateTime.UtcNow),
            Status = faker.PickRandom<InvoiceStatus>(),
            Currency = faker.Finance.Currency().Code,
            TotalAmount = faker.Finance.Amount(100, 50000),
        };
    }
}
```

### 2. `LineItemFactory` (prerequisite — needed for the `InvoiceDetailsDtoBuilder`)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Factories/LineItemFactory.cs

using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class LineItemFactory
{
    public static LineItem Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000100"),
        InvoiceId = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        Description = "Consulting services",
        Quantity = 10,
        UnitPrice = 150.00m,
    };

    public static LineItem Random => CreateRandom();

    private static LineItem CreateRandom()
    {
        var faker = new Faker();
        return new LineItem
        {
            Id = faker.Random.Guid(),
            InvoiceId = faker.Random.Guid(),
            Description = faker.Commerce.ProductName(),
            Quantity = faker.Random.Int(1, 100),
            UnitPrice = faker.Finance.Amount(10, 500),
        };
    }
}
```

### 3. `InvoiceBuilder` (domain entity builder)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Builders/InvoiceBuilder.cs

using FinanceApi.Core.Billing;
using FinanceApi.Tests.Utils.TestData.Factories;

namespace FinanceApi.Tests.Utils.TestData.Builders;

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

### 4. `InvoiceDetailsDtoBuilder` (complex DTO builder aggregating Invoice + LineItems)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Builders/InvoiceDetailsDtoBuilder.cs

using FinanceApi.Adapters.HttpControllers.Billing;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Builders;

public static class InvoiceDetailsDtoBuilder
{
    public static TestDataBuilder<InvoiceDetailsDto> From(Invoice invoice, params LineItem[] lineItems)
    {
        var data = new InvoiceDetailsDto
        {
            Id = invoice.Id,
            InvoiceNumber = invoice.InvoiceNumber,
            CustomerId = invoice.CustomerId,
            IssueDate = invoice.IssueDate,
            DueDate = invoice.DueDate,
            Status = invoice.Status.ToString(),
            Currency = invoice.Currency,
            TotalAmount = invoice.TotalAmount,
            LineItemIds = lineItems.Select(x => x.Id),
            LineItems = lineItems.Select(x => new LineItemDto
            {
                Id = x.Id,
                Description = x.Description,
                Quantity = x.Quantity,
                UnitPrice = x.UnitPrice,
            }),
        };
        return new TestDataBuilder<InvoiceDetailsDto>(data);
    }
}
```

### 5. `TestDataBuilder<T>` (generic base class — if not already present)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Builders/TestDataBuilder.cs

using Newtonsoft.Json;

namespace FinanceApi.Tests.Utils.TestData.Builders;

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

### Usage Examples

```csharp
// Build a default invoice
var defaultInvoice = InvoiceBuilder.Default.Build();

// Build a random invoice with a custom due date
var customInvoice = InvoiceBuilder.Random
    .With(i => i.DueDate = new DateTime(2026, 6, 30, 0, 0, 0, DateTimeKind.Utc))
    .Build();

// Build an InvoiceDetailsDto from an invoice and its line items
var invoice = InvoiceBuilder.Default.Build();
var lineItem1 = LineItemBuilder.Default
    .With(li => li.InvoiceId = invoice.Id)
    .Build();
var lineItem2 = LineItemBuilder.Random
    .With(li => li.InvoiceId = invoice.Id)
    .Build();

var invoiceDetails = InvoiceDetailsDtoBuilder
    .From(invoice, lineItem1, lineItem2)
    .Build();

// Customize the DTO after aggregation
var customDetails = InvoiceDetailsDtoBuilder
    .From(invoice, lineItem1)
    .With(d => d.Status = "Paid")
    .Build();
```

### With Skill

### Step 1: Generate the missing `InvoiceFactory` (required dependency)

Per the skill's instruction — *"When the required Test Data Factory class does not exist, generate the required class using the [[dotnet-test-testutils-testdata-factories]] skill."* — the `InvoiceFactory` must be created first.

```csharp
using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker<Invoice> Generator = new Faker<Invoice>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.InvoiceNumber, faker => faker.Random.AlphaNumeric(10).ToUpper())
        .RuleFor(x => x.CustomerName, faker => faker.Company.CompanyName())
        .RuleFor(x => x.CustomerEmail, faker => faker.Internet.Email())
        .RuleFor(x => x.IssueDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(10, 10000))
        .RuleFor(x => x.IsPaid, faker => faker.Random.Bool())
        .RuleFor(x => x.CreationDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Invoice Default => new()
    {
        Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
        InvoiceNumber = "INV-000001",
        CustomerName = "Default Customer",
        CustomerEmail = "default@customer.com",
        IssueDate = new DateTime(2026, 1, 15, 0, 0, 0, DateTimeKind.Utc),
        DueDate = new DateTime(2026, 2, 15, 0, 0, 0, DateTimeKind.Utc),
        TotalAmount = 500.00m,
        IsPaid = false,
        CreationDate = new DateTime(2026, 1, 15, 0, 0, 0, DateTimeKind.Utc)
    };

    public static Invoice Random => Generator.Generate();
}
```

### Step 2: Generate the `LineItemFactory` (required dependency for the complex DTO builder)

```csharp
using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class LineItemFactory
{
    private static readonly Faker<LineItem> Generator = new Faker<LineItem>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.InvoiceId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Description, faker => faker.Commerce.ProductName())
        .RuleFor(x => x.Quantity, faker => faker.Random.Int(1, 100))
        .RuleFor(x => x.UnitPrice, faker => faker.Random.Decimal(1, 500))
        .RuleFor(x => x.TotalPrice, faker => faker.Random.Decimal(1, 5000));

    public static LineItem Default => new()
    {
        Id = new Guid("33333333-cccc-cccc-cccc-333333333333"),
        InvoiceId = InvoiceFactory.Default.Id,
        Description = "Default Line Item",
        Quantity = 2,
        UnitPrice = 250.00m,
        TotalPrice = 500.00m
    };

    public static LineItem Random => Generator.Generate();
}
```

### Step 3: `InvoiceBuilder` — Domain Entity Builder

```csharp
using FinanceApi.Core.Billing;
using FinanceApi.Tests.Utils.TestData.Factories;

namespace FinanceApi.Tests.Utils.TestData.Builders;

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

### Step 4: `InvoiceDetailsDtoBuilder` — Complex DTO Builder

This follows the Complex DTO Builder pattern from the skill, since it aggregates data from an `Invoice` and its related `LineItem` objects.

```csharp
using FinanceApi.Adapters.HttpControllers.Billing;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Builders;

public static class InvoiceDetailsDtoBuilder
{
    public static TestDataBuilder<InvoiceDetailsDto> From(Invoice invoice, params LineItem[] lineItems)
    {
        var data = new InvoiceDetailsDto
        {
            Id = invoice.Id,
            InvoiceNumber = invoice.InvoiceNumber,
            CustomerName = invoice.CustomerName,
            CustomerEmail = invoice.CustomerEmail,
            IssueDate = invoice.IssueDate,
            DueDate = invoice.DueDate,
            TotalAmount = invoice.TotalAmount,
            IsPaid = invoice.IsPaid,
            CreationDate = invoice.CreationDate,
            LineItemIds = lineItems.Select(x => x.Id),
            LineItemDescriptions = lineItems.Select(x => x.Description)
        };
        return new TestDataBuilder<InvoiceDetailsDto>(data);
    }
}
```

### Verify: Generic `TestDataBuilder<T>` base class

Ensure the generic base class exists in the project. If not, add it:

```csharp
using Newtonsoft.Json;

namespace FinanceApi.Tests.Utils.TestData.Builders;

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

### Usage Examples

```csharp
// Build a default Invoice
var defaultInvoice = InvoiceBuilder.Default.Build();

// Build a random Invoice with a custom customer name
var invoice = InvoiceBuilder.Random
    .With(i => i.CustomerName = "Acme Corp")
    .Build();

// Build from an existing instance
var existing = InvoiceFactory.Default;
var modified = InvoiceBuilder.From(existing)
    .With(i => i.IsPaid = true)
    .Build();

// Build an InvoiceDetailsDto from multiple sources
var inv = InvoiceFactory.Default;
var lineItems = new[] { LineItemFactory.Default, LineItemFactory.Random };
var detailsDto = InvoiceDetailsDtoBuilder
    .From(inv, lineItems)
    .With(dto => dto.CustomerName = "Updated Customer")
    .Build();
```

### Without Skill

Here's how you can set up a builder for the `Invoice` entity and an `InvoiceDetailsDtoBuilder` in your `FinanceApi` billing module.

### Domain Entities

First, let's define the domain entities if they aren't already in place:

```csharp
// src/FinanceApi/Billing/Domain/LineItem.cs
namespace FinanceApi.Billing.Domain;

public class LineItem
{
    public Guid Id { get; set; }
    public Guid InvoiceId { get; set; }
    public string Description { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal TotalPrice => Quantity * UnitPrice;
}
```

```csharp
// src/FinanceApi/Billing/Domain/Invoice.cs
namespace FinanceApi.Billing.Domain;

public class Invoice
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public DateTime InvoiceDate { get; set; }
    public DateTime? DueDate { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public string CustomerEmail { get; set; } = string.Empty;
    public string Status { get; set; } = "Draft";
    public List<LineItem> LineItems { get; set; } = new();
    public decimal TotalAmount => LineItems.Sum(li => li.TotalPrice);
}
```

### DTO

```csharp
// src/FinanceApi/Billing/Dtos/InvoiceDetailsDto.cs
namespace FinanceApi.Billing.Dtos;

public class InvoiceDetailsDto
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public DateTime InvoiceDate { get; set; }
    public DateTime? DueDate { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public string CustomerEmail { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public List<LineItemDto> LineItems { get; set; } = new();
}

public class LineItemDto
{
    public Guid Id { get; set; }
    public string Description { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal TotalPrice { get; set; }
}
```

### InvoiceBuilder

```csharp
// test/FinanceApi.Tests/Billing/Builders/InvoiceBuilder.cs
using FinanceApi.Billing.Domain;

namespace FinanceApi.Tests.Billing.Builders;

public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _invoiceNumber = "INV-001";
    private DateTime _invoiceDate = DateTime.UtcNow;
    private DateTime? _dueDate = DateTime.UtcNow.AddDays(30);
    private string _customerName = "Acme Corp";
    private string _customerEmail = "billing@acme.com";
    private string _status = "Draft";
    private List<LineItem> _lineItems = new();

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

    public InvoiceBuilder WithInvoiceDate(DateTime invoiceDate)
    {
        _invoiceDate = invoiceDate;
        return this;
    }

    public InvoiceBuilder WithDueDate(DateTime? dueDate)
    {
        _dueDate = dueDate;
        return this;
    }

    public InvoiceBuilder WithCustomerName(string customerName)
    {
        _customerName = customerName;
        return this;
    }

    public InvoiceBuilder WithCustomerEmail(string customerEmail)
    {
        _customerEmail = customerEmail;
        return this;
    }

    public InvoiceBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public InvoiceBuilder WithLineItem(LineItem lineItem)
    {
        _lineItems.Add(lineItem);
        return this;
    }

    public InvoiceBuilder WithLineItems(List<LineItem> lineItems)
    {
        _lineItems = lineItems;
        return this;
    }

    public InvoiceBuilder WithLineItem(Action<LineItemBuilder> configure)
    {
        var builder = new LineItemBuilder();
        configure(builder);
        _lineItems.Add(builder.Build());
        return this;
    }

    public Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            InvoiceNumber = _invoiceNumber,
            InvoiceDate = _invoiceDate,
            DueDate = _dueDate,
            CustomerName = _customerName,
            CustomerEmail = _customerEmail,
            Status = _status,
            LineItems = _lineItems
        };
    }
}
```

### LineItemBuilder

```csharp
// test/FinanceApi.Tests/Billing/Builders/LineItemBuilder.cs
using FinanceApi.Billing.Domain;

namespace FinanceApi.Tests.Billing.Builders;

public class LineItemBuilder
{
    private Guid _id = Guid.NewGuid();
    private Guid _invoiceId = Guid.NewGuid();
    private string _description = "Consulting Services";
    private int _quantity = 1;
    private decimal _unitPrice = 100.00m;

    public LineItemBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public LineItemBuilder WithInvoiceId(Guid invoiceId)
    {
        _invoiceId = invoiceId;
        return this;
    }

    public LineItemBuilder WithDescription(string description)
    {
        _description = description;
        return this;
    }

    public LineItemBuilder WithQuantity(int quantity)
    {
        _quantity = quantity;
        return this;
    }

    public LineItemBuilder WithUnitPrice(decimal unitPrice)
    {
        _unitPrice = unitPrice;
        return this;
    }

    public LineItem Build()
    {
        return new LineItem
        {
            Id = _id,
            InvoiceId = _invoiceId,
            Description = _description,
            Quantity = _quantity,
            UnitPrice = _unitPrice
        };
    }
}
```

### InvoiceDetailsDtoBuilder

This builder aggregates data from an `Invoice` and its related `LineItem` objects into the DTO:

```csharp
// test/FinanceApi.Tests/Billing/Builders/InvoiceDetailsDtoBuilder.cs
using FinanceApi.Billing.Domain;
using FinanceApi.Billing.Dtos;

namespace FinanceApi.Tests.Billing.Builders;

public class InvoiceDetailsDtoBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _invoiceNumber = "INV-001";
    private DateTime _invoiceDate = DateTime.UtcNow;
    private DateTime? _dueDate = DateTime.UtcNow.AddDays(30);
    private string _customerName = "Acme Corp";
    private string _customerEmail = "billing@acme.com";
    private string _status = "Draft";
    private decimal _totalAmount = 0m;
    private List<LineItemDto> _lineItems = new();

    public InvoiceDetailsDtoBuilder FromInvoice(Invoice invoice)
    {
        _id = invoice.Id;
        _invoiceNumber = invoice.InvoiceNumber;
        _invoiceDate = invoice.InvoiceDate;
        _dueDate = invoice.DueDate;
        _customerName = invoice.CustomerName;
        _customerEmail = invoice.CustomerEmail;
        _status = invoice.Status;
        _totalAmount = invoice.TotalAmount;
        _lineItems = invoice.LineItems.Select(li => new LineItemDto
        {
            Id = li.Id,
            Description = li.Description,
            Quantity = li.Quantity,
            UnitPrice = li.UnitPrice,
            TotalPrice = li.TotalPrice
        }).ToList();
        return this;
    }

    public InvoiceDetailsDtoBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithInvoiceNumber(string invoiceNumber)
    {
        _invoiceNumber = invoiceNumber;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithInvoiceDate(DateTime invoiceDate)
    {
        _invoiceDate = invoiceDate;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithDueDate(DateTime? dueDate)
    {
        _dueDate = dueDate;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithCustomerName(string customerName)
    {
        _customerName = customerName;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithCustomerEmail(string customerEmail)
    {
        _customerEmail = customerEmail;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithLineItem(LineItemDto lineItem)
    {
        _lineItems.Add(lineItem);
        return this;
    }

    public InvoiceDetailsDto Build()
    {
        return new InvoiceDetailsDto
        {
            Id = _id,
            InvoiceNumber = _invoiceNumber,
            InvoiceDate = _invoiceDate,
            DueDate = _dueDate,
            CustomerName = _customerName,
            CustomerEmail = _customerEmail,
            Status = _status,
            TotalAmount = _totalAmount,
            LineItems = _lineItems
        };
    }
}
```

### Usage Example

```csharp
[Fact]
public void Should_create_invoice_details_dto_from_invoice()
{
    // Arrange
    var invoice = new InvoiceBuilder()
        .WithInvoiceNumber("INV-2026-042")
        .WithCustomerName("Contoso Ltd")
        .WithCustomerEmail("accounts@contoso.com")
        .WithStatus("Sent")
        .WithLineItem(li => li
            .WithDescription("Software License")
            .WithQuantity(5)
            .WithUnitPrice(200.00m))
        .WithLineItem(li => li
            .WithDescription("Support Package")
            .WithQuantity(1)
            .WithUnitPrice(500.00m))
        .Build();

    var expectedDto = new InvoiceDetailsDtoBuilder()
        .FromInvoice(invoice)
        .Build();

    // Assert
    Assert.Equal("INV-2026-042", expectedDto.InvoiceNumber);
    Assert.Equal("Contoso Ltd", expectedDto.CustomerName);
    Assert.Equal(1500.00m, expectedDto.TotalAmount);
    Assert.Equal(2, expectedDto.LineItems.Count);
}
```

### Notes on the InvoiceFactory

Since you mentioned the `InvoiceFactory` doesn't exist yet, for now the builders use hardcoded default values. When you create the factory, you could integrate it to provide randomized/realistic defaults:

```csharp
// Future: test/FinanceApi.Tests/Billing/Factories/InvoiceFactory.cs
using Bogus;
using FinanceApi.Billing.Domain;

namespace FinanceApi.Tests.Billing.Factories;

public static class InvoiceFactory
{
    private static readonly Faker _faker = new();

    public static Invoice Create()
    {
        return new Invoice
        {
            Id = Guid.NewGuid(),
            InvoiceNumber = $"INV-{_faker.Random.Int(1000, 9999)}",
            InvoiceDate = _faker.Date.Recent(30),
            DueDate = _faker.Date.Future(1),
            CustomerName = _faker.Company.CompanyName(),
            CustomerEmail = _faker.Internet.Email(),
            Status = _faker.PickRandom("Draft", "Sent", "Paid", "Overdue"),
            LineItems = new List<LineItem>()
        };
    }
}
```

You could then update the `InvoiceBuilder` to use `InvoiceFactory.Create()` as its default source of values instead of hardcoded ones.

# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our billing module. The Invoice has properties Id (Guid), InvoiceNumber (string), Amount (decimal), IssuedDate (DateTime), and Status (InvoiceStatus enum). The project namespace is BillingApi. Also create the corresponding InvoiceCreateDtoBuilder that maps from the Invoice entity to InvoiceCreateDto."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Generated Output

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

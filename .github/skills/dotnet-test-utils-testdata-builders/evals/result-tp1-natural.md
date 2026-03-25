# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our billing module. The Invoice has properties Id (Guid), InvoiceNumber (string), Amount (decimal), IssuedDate (DateTime), and Status (InvoiceStatus enum). The project namespace is BillingApi. Also create the corresponding InvoiceCreateDtoBuilder that maps from the Invoice entity to InvoiceCreateDto."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "Create a TestDataBuilder" for a domain entity and a corresponding DTO builder. This directly matches the **dotnet-test-utils-testdata-builders** skill, which is described as "Comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions using the builder pattern." No other skill is a closer match:

- **dotnet-test-utils-testdata-factories** covers TestDataFactory generation (a dependency of builders, but the prompt asks for builders, not factories).
- **dotnet-test-utils-testdoubles-fakes** covers Fakes/TestDoubles — not relevant here.
- **dotnet-test-utils-validation-methods** covers assertion helpers — not relevant here.
- **dotnet-test-unit-integration** covers integration test structure — not relevant here.
- The remaining skills (handler, controller, skill-evals, agent-customization) are unrelated to test data builders.

The prompt's intent maps 1:1 to the `dotnet-test-utils-testdata-builders` skill.

## Generated Output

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

## Detail: TP1 — `Invoice domain entity builder`

### Test Prompt

"Create a TestDataBuilder for the `Invoice` domain entity in our .NET test utils project. The entity has properties like Id, Amount, Currency, and IssuedDate. We already have an InvoiceFactory with Default and Random presets."

### Generated Output (With Skill)

### File: `TestData/Builders/InvoiceBuilder.cs`

```csharp
using {Namespace}.Core.Invoices;
using {Namespace}.Tests.Utils.TestData.Factories;

namespace {Namespace}.Tests.Utils.TestData.Builders;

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

// Customize properties using With()
var customInvoice = InvoiceBuilder.Default
    .With(i => i.Amount = 250.00m)
    .With(i => i.Currency = "EUR")
    .Build();

// Customize multiple properties
var specificInvoice = InvoiceBuilder.Random
    .With(i => i.Id = Guid.NewGuid())
    .With(i => i.Amount = 1000.00m)
    .With(i => i.Currency = "USD")
    .With(i => i.IssuedDate = new DateTime(2026, 1, 15))
    .Build();

// Build from an existing instance
var existingInvoice = InvoiceFactory.Default;
var modifiedInvoice = InvoiceBuilder.From(existingInvoice)
    .With(i => i.Currency = "GBP")
    .Build();
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 15/15 (100%)
- **Without-skill pass rate:** 1/15 (7%)
- **Guardrails uniquely enforced by the skill:** G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15
- **Guardrails violated despite the skill:** None

The skill made a decisive difference: the with-skill output achieved 100% compliance across all 15 guardrails, while the without-skill output only satisfied 1 (the basic naming convention). Without the skill, the LLM produced a conventional instance-based builder with per-property `With*` methods, inline defaults, and no use of the generic `TestDataBuilder<T>` — a fundamentally different architecture from what the skill prescribes.

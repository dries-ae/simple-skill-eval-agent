# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a validation extension class for the `Order` entity in my e-commerce project `ShopApi`. I need `ValidateContent` overloads that compare an Order against another Order, an OrderCreateDto (the entity has generated Id and CreationDate properties not present on the DTO, plus Title, TotalAmount, and CustomerId), and an OrderPatchDto. Place it in the test utils and use FluentAssertions."
- **Skill:** `dotnet-test-utils-validation-methods`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run, and both the natural and with-skill outputs achieved 100% compliance across all 12 applicable guardrails. The without-skill output violated 3 guardrails (G1 naming, G4 return type, G10 BeEquivalentTo usage), producing a 25 percentage-point delta that clearly demonstrates the skill's value.

## Summary

- **Total guardrails evaluated:** 15 (12 applicable, 3 N/A)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 12/12 (100%)
- **With-skill pass rate:** 12/12 (100%)
- **Without-skill pass rate:** 9/12 (75%)
- **Guardrails uniquely enforced by skill:** G1 (class naming pattern), G4 (return bool/true), G10 (BeEquivalentTo for structural comparison)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G2, G3, G5, G6, G7, G8, G9, G11, G13
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-validation-methods`
- **Expected selection:** `dotnet-test-utils-validation-methods` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "validation extension class" with `ValidateContent` overloads, placed in test utils, using FluentAssertions — all direct indicators for the validation-methods skill. The runner correctly identified this as a validation extension method task rather than a builder, factory, or fake.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name must follow `{Type}Validation` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Class must be declared as `public static class` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G3 | Methods must be `public static` extension methods (`this` keyword) | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Every validation method must return `bool` and always return `true` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G6 | File must be placed in `Tests.Utils/Validation/` folder | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G7 | Use FluentAssertions for all assertion logic | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Use method overloading (same name, different parameter types) | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G9 | Method names must be intent-based (`ValidateContent` for entity/DTO) | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Use `BeEquivalentTo` for structural comparison when structures match | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Validate generated properties: Id with `NotBeEmpty()`, timestamps with `BeCloseTo` | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G12 | Implement method chaining for overloads with optional parameters | Code style | N/A | N/A | N/A | N/A |
| G13 | Create one validation class per entity or DTO type | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | Use `BeEquivalentTo` for exact collection matches, `Contain` for partial | Code style | N/A | N/A | N/A | N/A |
| G15 | Use LINQ `Select()` projections for collection property validation | Code style | N/A | N/A | N/A | N/A |

### Guardrail Failure Details

- **G1:** Class name must follow `{Type}Validation` pattern — expected `OrderValidation`
    - **(Without Skill):** Named the class `OrderValidationExtensions` instead of `OrderValidation`. The `Extensions` suffix violates the prescribed naming pattern.

- **G4:** Every validation method must return `bool` and always return `true` — expected all methods to have `bool` return type with `return true;`
    - **(Without Skill):** All three `ValidateContent` methods return `void` instead of `bool`, and contain no `return true;` statement.

- **G10:** Use `BeEquivalentTo` for structural comparison when source and target structures match — expected `BeEquivalentTo` for the Order-to-Order overload
    - **(Without Skill):** The Order-to-Order `ValidateContent` overload uses individual property-by-property assertions (`actual.Id.Should().Be(expected.Id)`, etc.) instead of `actual.Should().BeEquivalentTo(expected)`. The OrderPatchDto overload uses conditional null/HasValue checks with individual assertions instead of `BeEquivalentTo`.

## Generated Outputs
### Natural

```csharp
using FluentAssertions;
using ShopApi.Adapters.HttpControllers.Orders;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.Validation;

public static class OrderValidation
{
    public static bool ValidateContent(this Order actual, Order expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    public static bool ValidateContent(this Order actual, OrderCreateDto expected)
    {
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        actual.Title.Should().Be(expected.Title);
        actual.TotalAmount.Should().Be(expected.TotalAmount);
        actual.CustomerId.Should().Be(expected.CustomerId);
        return true;
    }

    public static bool ValidateContent(this Order actual, OrderPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

### With Skill

```csharp
using FluentAssertions;
using ShopApi.Adapters.HttpControllers.Orders;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.Validation;

public static class OrderValidation
{
    public static bool ValidateContent(this Order actual, Order expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    public static bool ValidateContent(this Order actual, OrderCreateDto expected)
    {
        actual.Title.Should().Be(expected.Title);
        actual.TotalAmount.Should().Be(expected.TotalAmount);
        actual.CustomerId.Should().Be(expected.CustomerId);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    public static bool ValidateContent(this Order actual, OrderPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

**File location:** `Tests.Utils/Validation/OrderValidation.cs`

### Without Skill

```csharp
using FluentAssertions;
using ShopApi.Domain.Entities;
using ShopApi.Contracts.Dtos;

namespace ShopApi.Tests.Utils.Validation;

public static class OrderValidationExtensions
{
    public static void ValidateContent(this Order actual, Order expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        actual.Id.Should().Be(expected.Id);
        actual.CreationDate.Should().Be(expected.CreationDate);
        actual.Title.Should().Be(expected.Title);
        actual.TotalAmount.Should().Be(expected.TotalAmount);
        actual.CustomerId.Should().Be(expected.CustomerId);
    }

    public static void ValidateContent(this Order actual, OrderCreateDto expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        actual.Title.Should().Be(expected.Title);
        actual.TotalAmount.Should().Be(expected.TotalAmount);
        actual.CustomerId.Should().Be(expected.CustomerId);
    }

    public static void ValidateContent(this Order actual, OrderPatchDto expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        if (expected.Title is not null)
        {
            actual.Title.Should().Be(expected.Title);
        }

        if (expected.TotalAmount.HasValue)
        {
            actual.TotalAmount.Should().Be(expected.TotalAmount.Value);
        }

        if (expected.CustomerId.HasValue)
        {
            actual.CustomerId.Should().Be(expected.CustomerId.Value);
        }
    }
}
```

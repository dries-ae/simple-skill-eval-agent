# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension class for the `Order` entity in my e-commerce project `ShopApi`. I need `ValidateContent` overloads that compare an Order against another Order, an OrderCreateDto (the entity has generated Id and CreationDate properties not present on the DTO, plus Title, TotalAmount, and CustomerId), and an OrderPatchDto. Place it in the test utils and use FluentAssertions."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for a "validation extension class" with `ValidateContent` overloads for comparing entities against other entities and DTOs, placed in test utils, using FluentAssertions. This maps directly to the **dotnet-test-utils-validation-methods** skill, which is described as enabling "AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects." No other skill comes close — the handler, controller, test-runner, builder, factory, and fake skills all address different concerns. The skill-evals skill is for evaluating skills themselves. The match is unambiguous.

## Generated Output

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

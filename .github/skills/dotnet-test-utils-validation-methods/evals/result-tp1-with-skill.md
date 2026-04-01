# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension class for the `Order` entity in my e-commerce project `ShopApi`. I need `ValidateContent` overloads that compare an Order against another Order, an OrderCreateDto (the entity has generated Id and CreationDate properties not present on the DTO, plus Title, TotalAmount, and CustomerId), and an OrderPatchDto. Place it in the test utils and use FluentAssertions."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 25, 2026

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

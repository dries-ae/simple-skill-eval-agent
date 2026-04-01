# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension class for the `Order` entity in my e-commerce project `ShopApi`. I need `ValidateContent` overloads that compare an Order against another Order, an OrderCreateDto (the entity has generated Id and CreationDate properties not present on the DTO, plus Title, TotalAmount, and CustomerId), and an OrderPatchDto. Place it in the test utils and use FluentAssertions."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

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

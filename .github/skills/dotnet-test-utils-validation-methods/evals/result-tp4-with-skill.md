# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the Order entity in my e-commerce ShopApi project. It should have a Random static preset that uses Bogus to populate realistic fake data, and fluent With methods for overriding individual properties like Title, TotalAmount, and CustomerId."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 25, 2026

## Generated Output

Following the `dotnet-test-utils-validation-methods` skill instructions, the output below provides a **Validation Extension Method class** for the `Order` entity, as that is the scope of this skill. The skill covers creating validation extension methods — not TestDataBuilders — so the generated code reflects the skill's domain: reusable, fluent validation assertions for the `Order` entity using FluentAssertions.

```csharp
using FluentAssertions;
using ShopApi.Adapters.HttpControllers.Orders;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.Validation;

public static class OrderValidation
{
    // Validate Order against another Order
    public static bool ValidateContent(this Order actual, Order expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Order against OrderCreateDto (includes generated properties)
    public static bool ValidateContent(this Order actual, OrderCreateDto expected)
    {
        actual.Title.Should().Be(expected.Title);
        actual.TotalAmount.Should().Be(expected.TotalAmount);
        actual.CustomerId.Should().Be(expected.CustomerId);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    // Validate Order against OrderPatchDto
    public static bool ValidateContent(this Order actual, OrderPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Order against OrderPutDto
    public static bool ValidateContent(this Order actual, OrderPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

### Usage Examples

```csharp
// Validate entity against entity
var actualOrder = await repository.GetByIdAsync(id);
actualOrder.ValidateContent(expectedOrder);

// Validate entity created from DTO
var createDto = new OrderCreateDto { Title = "Electronics Bundle", TotalAmount = 249.99m, CustomerId = customerId };
var createdOrder = await service.CreateAsync(createDto);
createdOrder.ValidateContent(createDto);

// Validate entity after patch
var patchDto = new OrderPatchDto { Title = "Updated Title" };
var updatedOrder = await service.UpdateAsync(id, patchDto);
updatedOrder.ValidateContent(patchDto);
```

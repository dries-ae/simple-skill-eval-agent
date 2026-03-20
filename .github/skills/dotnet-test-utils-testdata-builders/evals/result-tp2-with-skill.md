# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a builder for `OrderCreateDto` that maps from our `Order` domain entity. The DTO has CustomerId, ProductIds, and TotalPrice. Also create the generic TestDataBuilder<T> base class if it doesn't exist yet."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 20, 2026

## Generated Output

### Generic TestDataBuilder\<T\> Base Class

**File:** `TestData/Builders/TestDataBuilder.cs`

```csharp
using Newtonsoft.Json;

namespace {Namespace}.Tests.Utils.TestData.Builders;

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

### OrderCreateDtoBuilder

**File:** `TestData/Builders/OrderCreateDtoBuilder.cs`

```csharp
using {Namespace}.Adapters.HttpControllers.Orders;
using {Namespace}.Core.Orders;
using {Namespace}.Tests.Utils.TestData.Factories;

namespace {Namespace}.Tests.Utils.TestData.Builders;

public static class OrderCreateDtoBuilder
{
    public static TestDataBuilder<OrderCreateDto> Default
        => From(OrderFactory.Default);

    public static TestDataBuilder<OrderCreateDto> Random
        => From(OrderFactory.Random);

    public static TestDataBuilder<OrderCreateDto> From(Order order)
    {
        return new TestDataBuilder<OrderCreateDto>(new OrderCreateDto
        {
            CustomerId = order.CustomerId,
            ProductIds = order.ProductIds,
            TotalPrice = order.TotalPrice,
        });
    }
}
```

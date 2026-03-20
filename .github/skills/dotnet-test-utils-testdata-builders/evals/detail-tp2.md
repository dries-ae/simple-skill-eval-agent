## Detail: TP2 — `OrderCreateDto builder + TestDataBuilder<T>`

### Test Prompt

"I need a builder for `OrderCreateDto` that maps from our `Order` domain entity. The DTO has CustomerId, ProductIds, and TotalPrice. Also create the generic TestDataBuilder<T> base class if it doesn't exist yet."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 18/18 (100%)
- **Without-skill pass rate:** 3/18 (17%)
- **Guardrails uniquely enforced by the skill:** G2, G4, G5, G6, G7, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18
- **Guardrails violated despite the skill:** None

The skill achieved a 100% pass rate versus only 17% without it, demonstrating strong guardrail enforcement. The without-skill output used a fundamentally different builder pattern — an abstract base class with per-property setter methods, no factory dependency, and no static class structure — violating 15 of 18 guardrails. The three guardrails that passed without the skill (builder naming, base class naming, `Build()` method) reflect general conventions rather than skill-specific constraints.

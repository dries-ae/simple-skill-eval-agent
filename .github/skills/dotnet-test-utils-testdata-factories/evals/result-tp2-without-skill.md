# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate an OrderFactory for my e-commerce project. The Order entity (in ShopApi.Core.Orders) has: Id (Guid), CustomerId (Guid), TotalAmount (decimal), Status (OrderStatus enum), Items (List<OrderLine>), PlacedAt (DateTime). I also need an Admin preset that represents an internal/staff order and a Guest preset for anonymous checkout orders."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
using Bogus;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.TestData;

public static class OrderFactory
{
    private static readonly Faker _faker = new();

    public static Order Create(
        Guid? id = null,
        Guid? customerId = null,
        decimal? totalAmount = null,
        OrderStatus? status = null,
        List<OrderLine>? items = null,
        DateTime? placedAt = null)
    {
        var orderItems = items ?? new List<OrderLine>
        {
            CreateOrderLine(),
            CreateOrderLine()
        };

        var computedTotal = totalAmount ?? orderItems.Sum(i => i.UnitPrice * i.Quantity);

        return new Order
        {
            Id = id ?? Guid.NewGuid(),
            CustomerId = customerId ?? Guid.NewGuid(),
            TotalAmount = computedTotal,
            Status = status ?? OrderStatus.Pending,
            Items = orderItems,
            PlacedAt = placedAt ?? _faker.Date.Recent(30)
        };
    }

    public static Order CreateAdmin()
    {
        return Create(
            customerId: Guid.Empty,
            status: OrderStatus.Confirmed,
            totalAmount: 0m,
            items: new List<OrderLine>
            {
                CreateOrderLine(unitPrice: 0m)
            },
            placedAt: DateTime.UtcNow
        );
    }

    public static Order CreateGuest()
    {
        return Create(
            customerId: Guid.Empty,
            status: OrderStatus.Pending,
            placedAt: DateTime.UtcNow
        );
    }

    public static List<Order> CreateMany(int count = 3)
    {
        return Enumerable.Range(0, count)
            .Select(_ => Create())
            .ToList();
    }

    private static OrderLine CreateOrderLine(
        Guid? productId = null,
        int? quantity = null,
        decimal? unitPrice = null)
    {
        return new OrderLine
        {
            ProductId = productId ?? Guid.NewGuid(),
            Quantity = quantity ?? _faker.Random.Int(1, 10),
            UnitPrice = unitPrice ?? _faker.Finance.Amount(5, 200)
        };
    }
}
```

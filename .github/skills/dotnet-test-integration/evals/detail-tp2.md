## Detail: TP2 — `OrderItemRepository with FK dependency`

### Test Prompt

"Create integration tests for the OrderItemRepository. OrderItem has a foreign key OrderId referencing the Order entity. I need tests for Create, GetById, Find by OrderId, GetAll, Update, and Delete against the Testcontainer database."

### Generated Output (With Skill)

```csharp
using FluentAssertions;
using YourProject.Adapters.Database.OrderItems;
using YourProject.Tests.Utils;
using YourProject.Tests.Utils.TestData.Builders;
using Xunit;
using Xunit.Abstractions;

namespace YourProject.Tests.Integration.Database;

public class OrderItemRepository(
    AppFixture fixture,
    ITestOutputHelper output)
    : IClassFixture<AppFixture>
{
    private readonly IOrderItemRepository _subject = fixture.InitializeOrderItemRepository();

    [Fact]
    public void CreateOrderItem()
    {
        var givenOrder = fixture.GivenOrder();
        var orderItem = OrderItemBuilder.Random
            .With(x => x.OrderId = givenOrder.Id)
            .Build();
        output.Write("Order", givenOrder);
        output.Write("OrderItem", orderItem);

        var createResult = _subject.Create(orderItem);
        _subject.SaveChanges();
        var getResult = _subject.Get(orderItem.Id);
        output.Write("Create Result", createResult);
        output.Write("GetById Result", getResult);

        createResult.Should().BeEquivalentTo(orderItem);
        getResult.Should().BeEquivalentTo(orderItem);
    }

    [Fact]
    public void GetOrderItemById_ReturnsOrderItem()
    {
        var givenOrder = fixture.GivenOrder();
        var givenOrderItem = fixture.GivenOrderItem(givenOrder.Id);
        output.Write("Given Order", givenOrder);
        output.Write("Given OrderItem", givenOrderItem);

        var getResult = _subject.Get(givenOrderItem.Id);
        output.Write("GetById Result", getResult);

        getResult.Should().BeEquivalentTo(givenOrderItem);
    }

    [Fact]
    public void GetOrderItemById_UnknownId_ReturnsNull()
    {
        var getResult = _subject.Get(Guid.NewGuid());
        output.Write("GetById Result", getResult);

        getResult.Should().BeNull();
    }

    [Fact]
    public void GetOrderItemsFiltered_KnownOrderId_ReturnsOrderItem()
    {
        var givenOrder1 = fixture.GivenOrder();
        var givenOrderItem1 = fixture.GivenOrderItem(givenOrder1.Id);
        var givenOrder2 = fixture.GivenOrder();
        var givenOrderItem2 = fixture.GivenOrderItem(givenOrder2.Id);
        output.Write("Given Order1", givenOrder1);
        output.Write("Given OrderItem1", givenOrderItem1);
        output.Write("Given Order2", givenOrder2);
        output.Write("Given OrderItem2", givenOrderItem2);

        var getResult = _subject.Find(x => x.OrderId == givenOrder2.Id);
        output.Write("GetFiltered", getResult);

        getResult.Should().BeEquivalentTo([givenOrderItem2]);
    }

    [Fact]
    public void GetOrderItems()
    {
        var givenOrder = fixture.GivenOrder();
        var givenOrderItem = fixture.GivenOrderItem(givenOrder.Id);
        output.Write("Given OrderItem", givenOrderItem);

        var getResult = _subject.GetAll();
        output.Write("GetAll Result", getResult);

        getResult.Should().ContainEquivalentOf(givenOrderItem);
    }

    [Fact]
    public void UpdateOrderItem()
    {
        var givenOrder = fixture.GivenOrder();
        var givenOrderItem = fixture.GivenOrderItem(givenOrder.Id);
        output.Write("Given OrderItem", givenOrderItem);

        var updateResult = _subject.Update(givenOrderItem.Id, x =>
        {
            x.Quantity = 10;
            x.UnitPrice = 99.99m;
        });
        _subject.SaveChanges();
        var getResult = _subject.Get(givenOrderItem.Id);
        output.Write("Update Result", updateResult);
        output.Write("GetById Result", getResult);

        updateResult.Should().BeEquivalentTo(getResult);
        getResult.Quantity.Should().Be(10);
        getResult.UnitPrice.Should().Be(99.99m);
    }

    [Fact]
    public void DeleteOrderItem()
    {
        var givenOrder = fixture.GivenOrder();
        var givenOrderItem = fixture.GivenOrderItem(givenOrder.Id);
        output.Write("Given OrderItem", givenOrderItem);

        _subject.Delete(givenOrderItem);
        _subject.SaveChanges();
        var getResult = _subject.Get(givenOrderItem.Id);
        output.Write("Get Result", getResult);

        getResult.Should().BeNull();
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 33/33 (100%)
- **Without-skill pass rate:** 4/33 (12%)
- **Guardrails uniquely enforced by the skill:** G1 (class naming), G2 (method naming), G3 (namespace), G4 (SUT field named `_subject`), G5 (IClassFixture), G6 (primary constructor), G7 (DI-based resolution via fixture), G9 (TestDataBuilder usage), G10 (Given helpers for seeding), G11 (.With for FK values), G12 (output.Write diagnostics), G13 (SaveChanges after mutations), G14 (Get after SaveChanges), G16 (BeEquivalentTo for entity comparison), G18 (ContainEquivalentOf for GetAll), G19 (required usings), G20 (Database/ folder), G21 (no container lifecycle management), G22 (no IAsyncLifetime), G23 (no direct construction), G24 (Create test pattern), G25 (Create with FK pattern), G26 (GetById via Given), G28 (Filter test pattern), G29 (GetAll with ContainEquivalentOf), G30 (Update test pattern), G31 (Delete test pattern), G32 (synchronous tests), G33 (CRUD ordering)
- **Guardrails violated despite the skill:** None

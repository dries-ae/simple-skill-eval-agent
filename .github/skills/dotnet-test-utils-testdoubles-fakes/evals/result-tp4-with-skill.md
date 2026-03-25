# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a builder class for constructing Order test data objects in my .NET test project. It should use the builder pattern with fluent methods like WithCustomerName, WithTotalAmount, and WithStatus so I can easily create Order instances in my tests with sensible defaults."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using YourNamespace.Adapters.Database.Orders;
using YourNamespace.Core.Orders;

namespace YourNamespace.Tests.Utils.TestDoubles.Fakes;

public class FakeOrderRepository
{
    public IOrderRepository Substitute { get; private set; }
    public List<Order> Orders { get; private set; }

    public FakeOrderRepository()
    {
        Substitute = NSubstitute.Substitute.For<IOrderRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Orders = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<Order>())
            .Returns(x =>
            {
                var order = x.Arg<Order>();
                Orders.Add(order);
                return order;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(Orders);

        Substitute
            .Find(Arg.Any<Expression<Func<Order, bool>>>())
            .Returns(x => Orders.Where(x.Arg<Expression<Func<Order, bool>>>().Compile()));

        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<Order>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<Order>>();
                var order = Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>());
                update(order);
                return order;
            });

        Substitute
            .Delete(Arg.Do<Order>(x => Orders.Remove(x)));
    }

    public Order Given(Order order)
    {
        Orders.Add(order);
        return order;
    }

    public Order Get(Guid id)
    {
        return Orders.Single(o => o.Id == id);
    }
}
```

### Integration with Test Fixture

```csharp
public class AppFactory : WebApplicationFactory<IApiMarker>
{
    public FakeOrderRepository FakeOrderRepository { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(IOrderRepository));
            services.AddSingleton<IOrderRepository>(_ =>
                FakeOrderRepository.Substitute);
        });
    }
}
```

### Usage in Tests

```csharp
public class OrderTests
{
    private readonly ApiFixture _fixture;

    public OrderTests(ApiFixture fixture)
    {
        _fixture = fixture;
        _fixture.FakeOrderRepository.Initialise();
    }

    [Fact]
    public async Task Should_Create_Order()
    {
        // Arrange - setup test data via Given helper
        var order = _fixture.FakeOrderRepository.Given(new Order
        {
            Id = Guid.NewGuid(),
            CustomerName = "John Doe",
            TotalAmount = 99.99m,
            Status = "Pending"
        });

        // Act - perform test action
        var response = await _httpClient.GetAsync($"/orders/{order.Id}");

        // Assert - verify via in-memory collection
        var storedOrder = _fixture.FakeOrderRepository.Get(order.Id);
        Assert.Equal("John Doe", storedOrder.CustomerName);
        Assert.Equal(99.99m, storedOrder.TotalAmount);
        Assert.Equal("Pending", storedOrder.Status);
    }

    [Fact]
    public async Task Should_Handle_Order_Not_Found()
    {
        // Arrange - customize behavior for this specific test
        _fixture.FakeOrderRepository.Substitute
            .Get(Arg.Any<Guid>())
            .Returns(_ => Task.FromResult<Order>(null));

        // Act
        var response = await _httpClient.GetAsync($"/orders/{Guid.NewGuid()}");

        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

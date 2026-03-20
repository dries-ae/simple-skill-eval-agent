# Test Prompt Result

## Metadata
- **Test Prompt:** "Create integration tests for the OrderItemRepository. OrderItem has a foreign key OrderId referencing the Order entity. I need tests for Create, GetById, Find by OrderId, GetAll, Update, and Delete against the Testcontainer database."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using FluentAssertions;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Testcontainers.MsSql;
using Xunit;

namespace MyApp.Tests.Integration.Repositories;

public class OrderItemRepositoryTests : IAsyncLifetime
{
    private readonly MsSqlContainer _dbContainer = new MsSqlBuilder()
        .WithImage("mcr.microsoft.com/mssql/server:2022-latest")
        .Build();

    private AppDbContext _dbContext = null!;
    private OrderItemRepository _sut = null!;

    public async Task InitializeAsync()
    {
        await _dbContainer.StartAsync();

        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlServer(_dbContainer.GetConnectionString())
            .Options;

        _dbContext = new AppDbContext(options);
        await _dbContext.Database.EnsureCreatedAsync();

        _sut = new OrderItemRepository(_dbContext);
    }

    public async Task DisposeAsync()
    {
        await _dbContext.DisposeAsync();
        await _dbContainer.DisposeAsync();
    }

    private async Task<Order> SeedOrderAsync()
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerName = "Test Customer",
            OrderDate = DateTime.UtcNow,
            Status = OrderStatus.Pending
        };

        _dbContext.Orders.Add(order);
        await _dbContext.SaveChangesAsync();

        return order;
    }

    private OrderItem CreateOrderItem(Guid orderId)
    {
        return new OrderItem
        {
            Id = Guid.NewGuid(),
            OrderId = orderId,
            ProductName = "Test Product",
            Quantity = 2,
            UnitPrice = 19.99m
        };
    }

    [Fact]
    public async Task Create_ShouldPersistOrderItem()
    {
        // Arrange
        var order = await SeedOrderAsync();
        var orderItem = CreateOrderItem(order.Id);

        // Act
        await _sut.CreateAsync(orderItem);

        // Assert
        var persisted = await _dbContext.OrderItems
            .FirstOrDefaultAsync(x => x.Id == orderItem.Id);

        persisted.Should().NotBeNull();
        persisted!.OrderId.Should().Be(order.Id);
        persisted.ProductName.Should().Be("Test Product");
        persisted.Quantity.Should().Be(2);
        persisted.UnitPrice.Should().Be(19.99m);
    }

    [Fact]
    public async Task GetById_WhenOrderItemExists_ShouldReturnOrderItem()
    {
        // Arrange
        var order = await SeedOrderAsync();
        var orderItem = CreateOrderItem(order.Id);
        _dbContext.OrderItems.Add(orderItem);
        await _dbContext.SaveChangesAsync();

        // Act
        var result = await _sut.GetByIdAsync(orderItem.Id);

        // Assert
        result.Should().NotBeNull();
        result!.Id.Should().Be(orderItem.Id);
        result.OrderId.Should().Be(order.Id);
        result.ProductName.Should().Be("Test Product");
    }

    [Fact]
    public async Task GetById_WhenOrderItemDoesNotExist_ShouldReturnNull()
    {
        // Act
        var result = await _sut.GetByIdAsync(Guid.NewGuid());

        // Assert
        result.Should().BeNull();
    }

    [Fact]
    public async Task FindByOrderId_ShouldReturnAllItemsForOrder()
    {
        // Arrange
        var order = await SeedOrderAsync();

        var item1 = new OrderItem
        {
            Id = Guid.NewGuid(),
            OrderId = order.Id,
            ProductName = "Product A",
            Quantity = 1,
            UnitPrice = 10.00m
        };

        var item2 = new OrderItem
        {
            Id = Guid.NewGuid(),
            OrderId = order.Id,
            ProductName = "Product B",
            Quantity = 3,
            UnitPrice = 25.50m
        };

        // Seed an item for a different order to ensure filtering works
        var otherOrder = await SeedOrderAsync();
        var otherItem = CreateOrderItem(otherOrder.Id);

        _dbContext.OrderItems.AddRange(item1, item2, otherItem);
        await _dbContext.SaveChangesAsync();

        // Act
        var results = await _sut.FindByOrderIdAsync(order.Id);

        // Assert
        results.Should().HaveCount(2);
        results.Should().Contain(x => x.ProductName == "Product A");
        results.Should().Contain(x => x.ProductName == "Product B");
        results.Should().OnlyContain(x => x.OrderId == order.Id);
    }

    [Fact]
    public async Task FindByOrderId_WhenNoItemsExist_ShouldReturnEmptyCollection()
    {
        // Act
        var results = await _sut.FindByOrderIdAsync(Guid.NewGuid());

        // Assert
        results.Should().BeEmpty();
    }

    [Fact]
    public async Task GetAll_ShouldReturnAllOrderItems()
    {
        // Arrange
        var order1 = await SeedOrderAsync();
        var order2 = await SeedOrderAsync();

        var item1 = CreateOrderItem(order1.Id);
        var item2 = CreateOrderItem(order2.Id);
        var item3 = CreateOrderItem(order1.Id);

        _dbContext.OrderItems.AddRange(item1, item2, item3);
        await _dbContext.SaveChangesAsync();

        // Act
        var results = await _sut.GetAllAsync();

        // Assert
        results.Should().HaveCount(3);
    }

    [Fact]
    public async Task GetAll_WhenNoItemsExist_ShouldReturnEmptyCollection()
    {
        // Act
        var results = await _sut.GetAllAsync();

        // Assert
        results.Should().BeEmpty();
    }

    [Fact]
    public async Task Update_ShouldModifyExistingOrderItem()
    {
        // Arrange
        var order = await SeedOrderAsync();
        var orderItem = CreateOrderItem(order.Id);
        _dbContext.OrderItems.Add(orderItem);
        await _dbContext.SaveChangesAsync();
        _dbContext.ChangeTracker.Clear();

        // Act
        orderItem.ProductName = "Updated Product";
        orderItem.Quantity = 5;
        orderItem.UnitPrice = 29.99m;

        await _sut.UpdateAsync(orderItem);

        // Assert
        var updated = await _dbContext.OrderItems
            .AsNoTracking()
            .FirstOrDefaultAsync(x => x.Id == orderItem.Id);

        updated.Should().NotBeNull();
        updated!.ProductName.Should().Be("Updated Product");
        updated.Quantity.Should().Be(5);
        updated.UnitPrice.Should().Be(29.99m);
    }

    [Fact]
    public async Task Delete_ShouldRemoveOrderItem()
    {
        // Arrange
        var order = await SeedOrderAsync();
        var orderItem = CreateOrderItem(order.Id);
        _dbContext.OrderItems.Add(orderItem);
        await _dbContext.SaveChangesAsync();

        // Act
        await _sut.DeleteAsync(orderItem.Id);

        // Assert
        var deleted = await _dbContext.OrderItems
            .FirstOrDefaultAsync(x => x.Id == orderItem.Id);

        deleted.Should().BeNull();
    }

    [Fact]
    public async Task Delete_WhenOrderItemDoesNotExist_ShouldNotThrow()
    {
        // Act
        var act = async () => await _sut.DeleteAsync(Guid.NewGuid());

        // Assert
        await act.Should().NotThrowAsync();
    }

    [Fact]
    public async Task Create_WithInvalidOrderId_ShouldThrowDbUpdateException()
    {
        // Arrange
        var orderItem = CreateOrderItem(Guid.NewGuid()); // non-existent order

        // Act
        var act = async () => await _sut.CreateAsync(orderItem);

        // Assert
        await act.Should().ThrowAsync<DbUpdateException>();
    }
}
```

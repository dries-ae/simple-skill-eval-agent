# Test Prompt Result

## Metadata
- **Test Prompt:** "Write unit integration tests for the POST /api/orders/ endpoint that creates a new order. The handler uses IOrderRepository and IPaymentService. Include tests for successful creation, missing required fields, unauthorized access, and repository errors."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Moq;
using Xunit;

namespace Orders.Api.Tests.Integration;

public class CreateOrderTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly Mock<IOrderRepository> _orderRepositoryMock;
    private readonly Mock<IPaymentService> _paymentServiceMock;

    public CreateOrderTests(WebApplicationFactory<Program> factory)
    {
        _orderRepositoryMock = new Mock<IOrderRepository>();
        _paymentServiceMock = new Mock<IPaymentService>();

        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                services.AddScoped(_ => _orderRepositoryMock.Object);
                services.AddScoped(_ => _paymentServiceMock.Object);
            });
        });
    }

    private HttpClient CreateAuthenticatedClient()
    {
        var client = _factory.CreateClient();
        client.DefaultRequestHeaders.Authorization =
            new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", "test-token");
        return client;
    }

    private HttpClient CreateUnauthenticatedClient()
    {
        return _factory.CreateClient();
    }

    [Fact]
    public async Task CreateOrder_WithValidData_ReturnsCreated()
    {
        // Arrange
        var client = CreateAuthenticatedClient();
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            ProductId = Guid.NewGuid(),
            Quantity = 2,
            ShippingAddress = "123 Main St, Springfield, IL 62701"
        };

        var expectedOrderId = Guid.NewGuid();

        _orderRepositoryMock
            .Setup(r => r.SaveAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(expectedOrderId);

        _paymentServiceMock
            .Setup(p => p.InitiatePaymentAsync(It.IsAny<PaymentRequest>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(new PaymentResult { Success = true, TransactionId = "txn-123" });

        // Act
        var response = await client.PostAsJsonAsync("/api/orders", request);

        // Assert
        Assert.Equal(HttpStatusCode.Created, response.StatusCode);

        var result = await response.Content.ReadFromJsonAsync<CreateOrderResponse>();
        Assert.NotNull(result);
        Assert.Equal(expectedOrderId, result.OrderId);

        _orderRepositoryMock.Verify(
            r => r.SaveAsync(It.Is<Order>(o =>
                o.CustomerId == request.CustomerId &&
                o.ProductId == request.ProductId &&
                o.Quantity == request.Quantity),
                It.IsAny<CancellationToken>()),
            Times.Once);

        _paymentServiceMock.Verify(
            p => p.InitiatePaymentAsync(It.IsAny<PaymentRequest>(), It.IsAny<CancellationToken>()),
            Times.Once);
    }

    [Fact]
    public async Task CreateOrder_WithMissingCustomerId_ReturnsBadRequest()
    {
        // Arrange
        var client = CreateAuthenticatedClient();
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.Empty,
            ProductId = Guid.NewGuid(),
            Quantity = 2,
            ShippingAddress = "123 Main St, Springfield, IL 62701"
        };

        // Act
        var response = await client.PostAsJsonAsync("/api/orders", request);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);

        var problemDetails = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>();
        Assert.NotNull(problemDetails);
        Assert.Contains("CustomerId", problemDetails.Errors.Keys);
    }

    [Fact]
    public async Task CreateOrder_WithMissingShippingAddress_ReturnsBadRequest()
    {
        // Arrange
        var client = CreateAuthenticatedClient();
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            ProductId = Guid.NewGuid(),
            Quantity = 1,
            ShippingAddress = null!
        };

        // Act
        var response = await client.PostAsJsonAsync("/api/orders", request);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);

        var problemDetails = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>();
        Assert.NotNull(problemDetails);
        Assert.Contains("ShippingAddress", problemDetails.Errors.Keys);
    }

    [Fact]
    public async Task CreateOrder_WithZeroQuantity_ReturnsBadRequest()
    {
        // Arrange
        var client = CreateAuthenticatedClient();
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            ProductId = Guid.NewGuid(),
            Quantity = 0,
            ShippingAddress = "123 Main St, Springfield, IL 62701"
        };

        // Act
        var response = await client.PostAsJsonAsync("/api/orders", request);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    [Fact]
    public async Task CreateOrder_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        var client = CreateUnauthenticatedClient();
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            ProductId = Guid.NewGuid(),
            Quantity = 1,
            ShippingAddress = "456 Oak Ave, Chicago, IL 60601"
        };

        // Act
        var response = await client.PostAsJsonAsync("/api/orders", request);

        // Assert
        Assert.Equal(HttpStatusCode.Unauthorized, response.StatusCode);
    }

    [Fact]
    public async Task CreateOrder_WhenRepositoryThrows_ReturnsInternalServerError()
    {
        // Arrange
        var client = CreateAuthenticatedClient();
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            ProductId = Guid.NewGuid(),
            Quantity = 3,
            ShippingAddress = "789 Pine Rd, Austin, TX 73301"
        };

        _paymentServiceMock
            .Setup(p => p.InitiatePaymentAsync(It.IsAny<PaymentRequest>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(new PaymentResult { Success = true, TransactionId = "txn-456" });

        _orderRepositoryMock
            .Setup(r => r.SaveAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()))
            .ThrowsAsync(new Exception("Database connection failed"));

        // Act
        var response = await client.PostAsJsonAsync("/api/orders", request);

        // Assert
        Assert.Equal(HttpStatusCode.InternalServerError, response.StatusCode);
    }

    [Fact]
    public async Task CreateOrder_WhenPaymentServiceFails_ReturnsBadGateway()
    {
        // Arrange
        var client = CreateAuthenticatedClient();
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            ProductId = Guid.NewGuid(),
            Quantity = 1,
            ShippingAddress = "321 Elm Blvd, Denver, CO 80201"
        };

        _paymentServiceMock
            .Setup(p => p.InitiatePaymentAsync(It.IsAny<PaymentRequest>(), It.IsAny<CancellationToken>()))
            .ThrowsAsync(new HttpRequestException("Payment service unavailable"));

        // Act
        var response = await client.PostAsJsonAsync("/api/orders", request);

        // Assert
        Assert.Equal(HttpStatusCode.BadGateway, response.StatusCode);
    }
}

// Supporting types (would normally be in the main project)

public class CreateOrderRequest
{
    public Guid CustomerId { get; set; }
    public Guid ProductId { get; set; }
    public int Quantity { get; set; }
    public string ShippingAddress { get; set; } = string.Empty;
}

public class CreateOrderResponse
{
    public Guid OrderId { get; set; }
}

public class ValidationProblemDetails
{
    public string Title { get; set; } = string.Empty;
    public int Status { get; set; }
    public Dictionary<string, string[]> Errors { get; set; } = new();
}

public interface IOrderRepository
{
    Task<Guid> SaveAsync(Order order, CancellationToken cancellationToken);
}

public interface IPaymentService
{
    Task<PaymentResult> InitiatePaymentAsync(PaymentRequest request, CancellationToken cancellationToken);
}

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public Guid ProductId { get; set; }
    public int Quantity { get; set; }
    public string ShippingAddress { get; set; } = string.Empty;
}

public class PaymentRequest
{
    public Guid OrderId { get; set; }
    public decimal Amount { get; set; }
}

public class PaymentResult
{
    public bool Success { get; set; }
    public string TransactionId { get; set; } = string.Empty;
}
```

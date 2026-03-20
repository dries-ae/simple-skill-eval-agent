# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a FakePaymentGateway to the existing AppFactory (WebApplicationFactory) test fixture. The IPaymentGateway interface has ProcessPaymentAsync(PaymentRequest request) returning Task<PaymentResult> and RefundAsync(Guid transactionId) returning Task<bool>. Show me the Fake class and how to register it in the fixture."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### IPaymentGateway Interface

```csharp
public interface IPaymentGateway
{
    Task<PaymentResult> ProcessPaymentAsync(PaymentRequest request);
    Task<bool> RefundAsync(Guid transactionId);
}
```

### FakePaymentGateway

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

public class FakePaymentGateway : IPaymentGateway
{
    private readonly List<PaymentRequest> _processedPayments = new();
    private readonly List<Guid> _refundedTransactions = new();

    public PaymentResult PaymentResultToReturn { get; set; } = new PaymentResult
    {
        Success = true,
        TransactionId = Guid.NewGuid()
    };

    public bool RefundResultToReturn { get; set; } = true;

    public IReadOnlyList<PaymentRequest> ProcessedPayments => _processedPayments;
    public IReadOnlyList<Guid> RefundedTransactions => _refundedTransactions;

    public Task<PaymentResult> ProcessPaymentAsync(PaymentRequest request)
    {
        _processedPayments.Add(request);
        return Task.FromResult(PaymentResultToReturn);
    }

    public Task<bool> RefundAsync(Guid transactionId)
    {
        _refundedTransactions.Add(transactionId);
        return Task.FromResult(RefundResultToReturn);
    }

    public void Reset()
    {
        _processedPayments.Clear();
        _refundedTransactions.Clear();
        PaymentResultToReturn = new PaymentResult { Success = true, TransactionId = Guid.NewGuid() };
        RefundResultToReturn = true;
    }
}
```

### AppFactory with FakePaymentGateway Registration

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;

public class AppFactory : WebApplicationFactory<Program>
{
    public FakePaymentGateway FakePaymentGateway { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove the real IPaymentGateway registration
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(IPaymentGateway));

            if (descriptor != null)
            {
                services.Remove(descriptor);
            }

            // Register the fake
            services.AddSingleton<IPaymentGateway>(FakePaymentGateway);
        });
    }
}
```

### Example Test Usage

```csharp
using System;
using System.Net.Http.Json;
using System.Threading.Tasks;
using Xunit;

public class PaymentTests : IClassFixture<AppFactory>
{
    private readonly HttpClient _client;
    private readonly AppFactory _factory;

    public PaymentTests(AppFactory factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
        _factory.FakePaymentGateway.Reset();
    }

    [Fact]
    public async Task ProcessPayment_ReturnsSuccess()
    {
        // Arrange
        _factory.FakePaymentGateway.PaymentResultToReturn = new PaymentResult
        {
            Success = true,
            TransactionId = Guid.NewGuid()
        };

        var request = new PaymentRequest
        {
            Amount = 100.00m,
            Currency = "EUR",
            CardNumber = "4111111111111111"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/payments", request);

        // Assert
        response.EnsureSuccessStatusCode();
        Assert.Single(_factory.FakePaymentGateway.ProcessedPayments);
        Assert.Equal(100.00m, _factory.FakePaymentGateway.ProcessedPayments[0].Amount);
    }

    [Fact]
    public async Task Refund_ReturnsTrue()
    {
        // Arrange
        var transactionId = Guid.NewGuid();
        _factory.FakePaymentGateway.RefundResultToReturn = true;

        // Act
        var response = await _client.PostAsync($"/api/payments/{transactionId}/refund", null);

        // Assert
        response.EnsureSuccessStatusCode();
        Assert.Single(_factory.FakePaymentGateway.RefundedTransactions);
        Assert.Equal(transactionId, _factory.FakePaymentGateway.RefundedTransactions[0]);
    }
}
```

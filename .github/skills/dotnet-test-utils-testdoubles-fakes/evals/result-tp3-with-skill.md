# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a FakePaymentGateway to the existing AppFactory (WebApplicationFactory) test fixture. The IPaymentGateway interface has ProcessPaymentAsync(PaymentRequest request) returning Task<PaymentResult> and RefundAsync(Guid transactionId) returning Task<bool>. Show me the Fake class and how to register it in the fixture."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 20, 2026

## Generated Output

### FakePaymentGateway Class

`IPaymentGateway` is a service that performs operations (processing payments, issuing refunds) without managing an entity collection locally. Following the **Service Pattern Template**, the Fake does NOT maintain an in-memory collection.

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;

namespace YourNamespace.Tests.Utils.TestDoubles.Fakes;

public class FakePaymentGateway
{
    public IPaymentGateway Substitute { get; }

    public FakePaymentGateway()
    {
        Substitute = NSubstitute.Substitute.For<IPaymentGateway>();
        Initialise();
    }

    public void Initialise()
    {
        Substitute.ClearSubstitute();

        // Async method returning Task<PaymentResult> (complex type) - use Task.FromResult()
        Substitute
            .ProcessPaymentAsync(Arg.Any<PaymentRequest>())
            .Returns(_ => Task.FromResult(new PaymentResult()));

        // Async method returning Task<bool> - NSubstitute auto-wraps in Task
        Substitute
            .RefundAsync(Arg.Any<Guid>())
            .Returns(_ => true);
    }
}
```

### Registration in the AppFactory

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;

public class AppFactory : WebApplicationFactory<IApiMarker>
{
    public FakePaymentGateway FakePaymentGateway { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(IPaymentGateway));
            services.AddTransient<IPaymentGateway>(_ =>
                FakePaymentGateway.Substitute);
        });
    }
}
```

### Usage in a Test Class

```csharp
public class PaymentTests
{
    private readonly AppFactory _fixture;

    public PaymentTests(AppFactory fixture)
    {
        _fixture = fixture;
        // Reset fake between tests
        _fixture.FakePaymentGateway.Initialise();
    }

    [Fact]
    public async Task ProcessPayment_ReturnsExpectedResult()
    {
        // Arrange - customize behavior for this specific test
        var expectedResult = new PaymentResult { TransactionId = Guid.NewGuid(), Success = true };
        _fixture.FakePaymentGateway.Substitute
            .ProcessPaymentAsync(Arg.Any<PaymentRequest>())
            .Returns(_ => Task.FromResult(expectedResult));

        // Act - perform test action
        var response = await _httpClient.PostAsync("/payments", ...);

        // Assert - verify interactions
        await _fixture.FakePaymentGateway.Substitute
            .Received(1)
            .ProcessPaymentAsync(Arg.Is<PaymentRequest>(r => r.Amount > 0));
    }

    [Fact]
    public async Task Refund_WhenGatewayFails_ReturnsError()
    {
        // Arrange - override default to simulate failure
        _fixture.FakePaymentGateway.Substitute
            .RefundAsync(Arg.Any<Guid>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync("/refunds/...", ...);

        // Assert
        await _fixture.FakePaymentGateway.Substitute
            .Received(1)
            .RefundAsync(Arg.Any<Guid>());
    }
}
```

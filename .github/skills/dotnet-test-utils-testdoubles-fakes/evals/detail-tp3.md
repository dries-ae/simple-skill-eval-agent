## Detail: TP3 — `FakePaymentGateway + AppFactory integration`

### Test Prompt

"Add a FakePaymentGateway to the existing AppFactory (WebApplicationFactory) test fixture. The IPaymentGateway interface has ProcessPaymentAsync(PaymentRequest request) returning Task<PaymentResult> and RefundAsync(Guid transactionId) returning Task<bool>. Show me the Fake class and how to register it in the fixture."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 24/24 (100%)
- **Without-skill pass rate:** 3/24 (12.5%)
- **Guardrails uniquely enforced by the skill:** G2, G3, G4, G5, G6, G7, G8, G9, G11, G12, G13, G15, G16, G17, G18, G19, G20, G21, G22, G23, G24
- **Guardrails violated despite the skill:** None

The skill produced a fundamentally different and fully compliant output compared to the without-skill version. Without the skill, the output used a manual interface implementation with tracked collections—a classic hand-rolled fake pattern—violating the core NSubstitute wrapper architecture mandated by the skill. The with-skill output followed every guardrail perfectly, including the service pattern (no in-memory state), NSubstitute-based `Substitute` property, `Initialise()`/`ClearSubstitute()` lifecycle, `ConfigureTestServices` registration, and `Received()` verification in tests.

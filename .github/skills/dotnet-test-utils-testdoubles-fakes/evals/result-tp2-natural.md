# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a fake for our INotificationService interface so I can use it in unit integration tests? The service has two methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateRecipientAsync(string email) which returns Task<bool>. We're using ports and adapters in our HealthCare.Api project and I need this to plug into our existing AppFactory that extends WebApplicationFactory."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt asks to "set up a fake" for an interface (`INotificationService`) for use in "unit integration tests" with a `WebApplicationFactory`-based fixture, in a "ports and adapters" architecture. This directly matches skill #6 (`dotnet-test-utils-testdoubles-fakes`), which is described as: "generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports (interfaces)." Every key term in the prompt — fake, outgoing port interface, unit integration tests, WebApplicationFactory, ports and adapters — aligns with this skill. No other skill is a close match:

- `dotnet-test-unit-integration` covers the test structure itself, not fake creation.
- `dotnet-test-utils-testdata-builders` and `dotnet-test-utils-testdata-factories` deal with test data, not test doubles.
- `dotnet-test-utils-validation-methods` covers assertion helpers.
- The remaining skills cover handler/controller development or skill evaluation, which are unrelated.

## Generated Output

### FakeNotificationService

`INotificationService` is a service interface (not a repository) — it performs operations without managing data. Per the skill's service pattern, no in-memory collection is needed; only default behavior setup via NSubstitute.

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;
using HealthCare.Api.Adapters.Services;

namespace HealthCare.Api.Tests.Utils.TestDoubles.Fakes;

public class FakeNotificationService
{
    public INotificationService Substitute { get; }

    public FakeNotificationService()
    {
        Substitute = NSubstitute.Substitute.For<INotificationService>();
        Initialise();
    }

    public void Initialise()
    {
        Substitute.ClearSubstitute();

        Substitute
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => true);

        Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => true);
    }
}
```

### Integration with AppFactory

Register the fake in your existing `AppFactory` that extends `WebApplicationFactory`:

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using HealthCare.Api.Tests.Utils.TestDoubles.Fakes;

public class AppFactory : WebApplicationFactory<IApiMarker>
{
    public FakeNotificationService FakeNotificationService { get; } = new();

    // ... existing fake properties ...

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            // ... existing fake registrations ...

            services.RemoveAll(typeof(INotificationService));
            services.AddTransient<INotificationService>(_ =>
                FakeNotificationService.Substitute);
        });
    }
}
```

### Usage in Tests

```csharp
public class NotificationTests
{
    private readonly AppFactory _fixture;
    private readonly HttpClient _httpClient;

    public NotificationTests(AppFactory fixture)
    {
        _fixture = fixture;
        _fixture.FakeNotificationService.Initialise();
        _httpClient = _fixture.CreateClient();
    }

    [Fact]
    public async Task Should_send_email_notification()
    {
        // Act
        var response = await _httpClient.PostAsync("/api/notifications/send", ...);

        // Assert - verify SendEmailAsync was called once with expected recipient
        await _fixture.FakeNotificationService.Substitute
            .Received(1)
            .SendEmailAsync(Arg.Is("user@example.com"), Arg.Any<string>(), Arg.Any<string>());
    }

    [Fact]
    public async Task Should_reject_invalid_recipient()
    {
        // Arrange - override default behavior for this test
        _fixture.FakeNotificationService.Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync("/api/notifications/send", ...);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
        await _fixture.FakeNotificationService.Substitute
            .DidNotReceive()
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>());
    }
}
```

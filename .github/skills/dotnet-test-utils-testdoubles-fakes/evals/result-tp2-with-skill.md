# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a fake for our INotificationService interface so I can use it in unit integration tests? The service has two methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateRecipientAsync(string email) which returns Task<bool>. We're using ports and adapters in our HealthCare.Api project and I need this to plug into our existing AppFactory that extends WebApplicationFactory."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 24, 2026

## Generated Output

### FakeNotificationService

This is a service-pattern Fake (no in-memory collection) since `INotificationService` performs operations without managing data.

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

        // Async method returning Task<bool> - NSubstitute auto-wraps in Task
        Substitute
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => true);

        // Async method returning Task<bool>
        Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => true);
    }
}
```

### Integration with AppFactory

Register the Fake in your existing `AppFactory` that extends `WebApplicationFactory`:

```csharp
public class AppFactory : WebApplicationFactory<IApiMarker>
{
    public FakeNotificationService FakeNotificationService { get; } = new();

    // ... other existing Fake properties ...

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(INotificationService));
            services.AddTransient<INotificationService>(_ =>
                FakeNotificationService.Substitute);

            // ... other existing service registrations ...
        });
    }
}
```

### Usage in Tests

```csharp
public class NotificationTests
{
    private readonly AppFactory _fixture;

    public NotificationTests(AppFactory fixture)
    {
        _fixture = fixture;
        // Reset fake between tests
        _fixture.FakeNotificationService.Initialise();
    }

    [Fact]
    public async Task Should_Send_Email_Successfully()
    {
        // Arrange - default behavior returns true, no additional setup needed

        // Act
        var response = await _httpClient.PostAsync(...);

        // Assert - verify SendEmailAsync was called with expected arguments
        await _fixture.FakeNotificationService.Substitute
            .Received(1)
            .SendEmailAsync(
                Arg.Is<string>(r => r == "patient@example.com"),
                Arg.Any<string>(),
                Arg.Any<string>());
    }

    [Fact]
    public async Task Should_Handle_Invalid_Recipient()
    {
        // Arrange - override default behavior for this test
        _fixture.FakeNotificationService.Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync(...);

        // Assert
        await _fixture.FakeNotificationService.Substitute
            .DidNotReceive()
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>());
    }

    [Fact]
    public async Task Should_Handle_Email_Send_Failure()
    {
        // Arrange - simulate send failure
        _fixture.FakeNotificationService.Substitute
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync(...);

        // Assert
        // ... verify appropriate error handling ...
    }
}
```

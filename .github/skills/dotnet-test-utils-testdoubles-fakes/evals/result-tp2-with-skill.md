# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a Fake for our INotificationService in a healthcare .NET project? The service has async methods SendEmailAsync(string recipient, string message) returning Task<bool> and ValidateRecipientAsync(string recipient) returning Task<bool>. We're using the ports and adapters architecture and NSubstitute for our test doubles."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 25, 2026

## Generated Output

### FakeNotificationService

Since `INotificationService` is a **service** (performs operations without managing data), the Fake follows the Service Pattern Template — no in-memory collection, just NSubstitute behavior setup.

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;
using Healthcare.Adapters.Services;

namespace Healthcare.Tests.Utils.TestDoubles.Fakes;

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
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => true);

        Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => true);
    }
}
```

### Integration with AppFactory

Register the Fake in the test fixture using `WebApplicationFactory`:

```csharp
public class AppFactory : WebApplicationFactory<IApiMarker>
{
    public FakeNotificationService FakeNotificationService { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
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
    private readonly ApiFixture _fixture;

    public NotificationTests(ApiFixture fixture)
    {
        _fixture = fixture;
        // Reset fake between tests
        _fixture.FakeNotificationService.Initialise();
    }

    [Fact]
    public async Task Should_Send_Email_To_Valid_Recipient()
    {
        // Arrange - defaults already return true for both methods

        // Act
        var response = await _httpClient.PostAsync(...);

        // Assert - verify interactions
        await _fixture.FakeNotificationService.Substitute
            .Received(1).SendEmailAsync("doctor@hospital.com", Arg.Any<string>());
    }

    [Fact]
    public async Task Should_Fail_When_Recipient_Is_Invalid()
    {
        // Arrange - override default behavior for this test
        _fixture.FakeNotificationService.Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync(...);

        // Assert - verify SendEmailAsync was never called
        await _fixture.FakeNotificationService.Substitute
            .DidNotReceive().SendEmailAsync(Arg.Any<string>(), Arg.Any<string>());
    }

    [Fact]
    public async Task Should_Handle_Email_Send_Failure()
    {
        // Arrange - simulate send failure
        _fixture.FakeNotificationService.Substitute
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync(...);

        // Assert
        // ... verify appropriate error handling
    }
}
```

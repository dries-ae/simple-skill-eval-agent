# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a Fake for our INotificationService in a healthcare .NET project? The service has async methods SendEmailAsync(string recipient, string message) returning Task<bool> and ValidateRecipientAsync(string recipient) returning Task<bool>. We're using the ports and adapters architecture and NSubstitute for our test doubles."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks about creating a **Fake** for an outgoing port (`INotificationService`) in a **.NET** project using the **ports and adapters architecture** with **NSubstitute**. This matches the `dotnet-test-utils-testdoubles-fakes` skill exactly, which is described as: "This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports and provide a reusable, controllable test harness. They are implemented using NSubstitute to mock method behaviors and allow tests to alter or validate interactions."

Other skills were considered but ruled out:
- `dotnet-test-unit-integration` — covers unit integration test structure, not Fake creation specifically.
- `dotnet-test-utils-testdata-builders` / `dotnet-test-utils-testdata-factories` — about test data construction, not test doubles.
- `dotnet-test-utils-validation-methods` — about assertion helpers, unrelated.
- `dotnet-dev-handler` / `dotnet-dev-http-controller` — about production code, not test utilities.

The `dotnet-test-utils-testdoubles-fakes` skill is the clear and unambiguous match.

## Generated Output

`INotificationService` is a **service** (it performs operations without managing a data collection), so following the Service Pattern Template — no in-memory collection, just default behavior setup via NSubstitute.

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

        // Async method returning Task<bool> - default to successful send
        Substitute
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => true);

        // Async method returning Task<bool> - default to valid recipient
        Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => true);
    }
}
```

### Integration with Test Fixture

Register the Fake in your `AppFactory` (or equivalent `WebApplicationFactory`-based fixture):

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
        _fixture.FakeNotificationService.Initialise();
    }

    [Fact]
    public async Task Should_Send_Email_Successfully()
    {
        // Arrange - default behavior returns true, no override needed

        // Act
        var response = await _httpClient.PostAsync("/api/notifications/send", ...);

        // Assert - verify the service was called with expected arguments
        await _fixture.FakeNotificationService.Substitute
            .Received(1)
            .SendEmailAsync("expected@recipient.com", Arg.Any<string>());
    }

    [Fact]
    public async Task Should_Handle_Invalid_Recipient()
    {
        // Arrange - override default behavior for this test
        _fixture.FakeNotificationService.Substitute
            .ValidateRecipientAsync(Arg.Any<string>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync("/api/notifications/send", ...);

        // Assert
        await _fixture.FakeNotificationService.Substitute
            .DidNotReceive()
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>());
    }

    [Fact]
    public async Task Should_Handle_Send_Failure()
    {
        // Arrange - simulate a send failure
        _fixture.FakeNotificationService.Substitute
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => false);

        // Act
        var response = await _httpClient.PostAsync("/api/notifications/send", ...);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.InternalServerError);
    }
}
```

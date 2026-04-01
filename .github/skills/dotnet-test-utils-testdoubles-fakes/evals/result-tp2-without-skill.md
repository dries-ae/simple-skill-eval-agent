# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a Fake for our INotificationService in a healthcare .NET project? The service has async methods SendEmailAsync(string recipient, string message) returning Task<bool> and ValidateRecipientAsync(string recipient) returning Task<bool>. We're using the ports and adapters architecture and NSubstitute for our test doubles."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

### Interface Definition (Port)

```csharp
namespace Healthcare.Application.Ports;

public interface INotificationService
{
    Task<bool> SendEmailAsync(string recipient, string message);
    Task<bool> ValidateRecipientAsync(string recipient);
}
```

### Fake Implementation Using NSubstitute

Create a fake wrapper class that encapsulates the NSubstitute mock and provides convenient setup methods for your tests:

```csharp
using NSubstitute;
using Healthcare.Application.Ports;

namespace Healthcare.Tests.Fakes;

public class FakeNotificationService
{
    public INotificationService Instance { get; }

    public FakeNotificationService()
    {
        Instance = Substitute.For<INotificationService>();

        // Set up sensible defaults
        Instance.SendEmailAsync(Arg.Any<string>(), Arg.Any<string>())
            .Returns(Task.FromResult(true));

        Instance.ValidateRecipientAsync(Arg.Any<string>())
            .Returns(Task.FromResult(true));
    }

    public void SetupSendEmailSuccess(string recipient, string message)
    {
        Instance.SendEmailAsync(recipient, message)
            .Returns(Task.FromResult(true));
    }

    public void SetupSendEmailFailure(string recipient, string message)
    {
        Instance.SendEmailAsync(recipient, message)
            .Returns(Task.FromResult(false));
    }

    public void SetupSendEmailFailureForAll()
    {
        Instance.SendEmailAsync(Arg.Any<string>(), Arg.Any<string>())
            .Returns(Task.FromResult(false));
    }

    public void SetupValidateRecipientSuccess(string recipient)
    {
        Instance.ValidateRecipientAsync(recipient)
            .Returns(Task.FromResult(true));
    }

    public void SetupValidateRecipientFailure(string recipient)
    {
        Instance.ValidateRecipientAsync(recipient)
            .Returns(Task.FromResult(false));
    }

    public void SetupSendEmailThrows<TException>(string recipient, string message)
        where TException : Exception, new()
    {
        Instance.SendEmailAsync(recipient, message)
            .Returns<bool>(_ => throw new TException());
    }

    public async Task VerifySendEmailWasCalled(string recipient, string message)
    {
        await Instance.Received(1).SendEmailAsync(recipient, message);
    }

    public async Task VerifySendEmailWasNotCalled()
    {
        await Instance.DidNotReceive().SendEmailAsync(Arg.Any<string>(), Arg.Any<string>());
    }

    public async Task VerifyValidateRecipientWasCalled(string recipient)
    {
        await Instance.Received(1).ValidateRecipientAsync(recipient);
    }
}
```

### Registering the Fake in a Test Fixture

If you are using `WebApplicationFactory` for integration-style tests, register the fake in your test fixture:

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Healthcare.Application.Ports;
using Healthcare.Tests.Fakes;

namespace Healthcare.Tests;

public class TestFixture : WebApplicationFactory<Program>
{
    public FakeNotificationService FakeNotificationService { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove the real registration
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(INotificationService));

            if (descriptor != null)
                services.Remove(descriptor);

            // Register the fake
            services.AddSingleton<INotificationService>(FakeNotificationService.Instance);
        });
    }
}
```

### Usage in a Test

```csharp
using Xunit;
using Healthcare.Tests.Fakes;

namespace Healthcare.Tests;

public class NotificationTests : IClassFixture<TestFixture>
{
    private readonly TestFixture _fixture;
    private readonly HttpClient _client;

    public NotificationTests(TestFixture fixture)
    {
        _fixture = fixture;
        _client = fixture.CreateClient();
    }

    [Fact]
    public async Task SendNotification_WithValidRecipient_ReturnsSuccess()
    {
        // Arrange
        var recipient = "doctor@hospital.com";
        var message = "Patient lab results are ready.";

        _fixture.FakeNotificationService.SetupValidateRecipientSuccess(recipient);
        _fixture.FakeNotificationService.SetupSendEmailSuccess(recipient, message);

        // Act
        var response = await _client.PostAsJsonAsync("/api/notifications", new
        {
            Recipient = recipient,
            Message = message
        });

        // Assert
        response.EnsureSuccessStatusCode();
        await _fixture.FakeNotificationService.VerifySendEmailWasCalled(recipient, message);
    }

    [Fact]
    public async Task SendNotification_WithInvalidRecipient_ReturnsBadRequest()
    {
        // Arrange
        var recipient = "invalid-email";
        var message = "Test message";

        _fixture.FakeNotificationService.SetupValidateRecipientFailure(recipient);

        // Act
        var response = await _client.PostAsJsonAsync("/api/notifications", new
        {
            Recipient = recipient,
            Message = message
        });

        // Assert
        Assert.Equal(System.Net.HttpStatusCode.BadRequest, response.StatusCode);
        await _fixture.FakeNotificationService.VerifySendEmailWasNotCalled();
    }
}
```

### Summary

- **`FakeNotificationService`** wraps an NSubstitute mock of `INotificationService` and provides helper methods for setting up return values and verifying calls.
- Default behavior returns `true` for both methods so tests only need to configure the cases they care about.
- The fake is registered in the DI container via the `TestFixture`, replacing the real adapter implementation.
- This follows the ports and adapters pattern: the `INotificationService` is an outgoing port, the real implementation is an adapter, and the fake substitutes it during testing.

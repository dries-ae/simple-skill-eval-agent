# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a fake for our INotificationService interface so I can use it in unit integration tests? The service has two methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateRecipientAsync(string email) which returns Task<bool>. We're using ports and adapters in our HealthCare.Api project and I need this to plug into our existing AppFactory that extends WebApplicationFactory."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

### 1. Define the Interface (Port)

First, ensure your outgoing port interface is defined in your domain/application layer:

```csharp
// HealthCare.Api/Ports/INotificationService.cs
namespace HealthCare.Api.Ports;

public interface INotificationService
{
    Task<bool> SendEmailAsync(string recipient, string subject, string body);
    Task<bool> ValidateRecipientAsync(string email);
}
```

### 2. Create a Fake Implementation

Create a fake implementation of `INotificationService` in your test project. This gives you full control over the behavior in tests:

```csharp
// HealthCare.Api.Tests/Fakes/FakeNotificationService.cs
namespace HealthCare.Api.Tests.Fakes;

public class FakeNotificationService : INotificationService
{
    private readonly List<EmailRecord> _sentEmails = new();
    private readonly HashSet<string> _validRecipients = new(StringComparer.OrdinalIgnoreCase);
    private bool _sendEmailResult = true;
    private bool _validateRecipientResult = true;

    // Records of sent emails for assertions
    public IReadOnlyList<EmailRecord> SentEmails => _sentEmails.AsReadOnly();

    public Task<bool> SendEmailAsync(string recipient, string subject, string body)
    {
        _sentEmails.Add(new EmailRecord(recipient, subject, body));
        return Task.FromResult(_sendEmailResult);
    }

    public Task<bool> ValidateRecipientAsync(string email)
    {
        if (_validRecipients.Count > 0)
        {
            return Task.FromResult(_validRecipients.Contains(email));
        }

        return Task.FromResult(_validateRecipientResult);
    }

    // Setup methods for configuring behavior
    public void SetSendEmailResult(bool result)
    {
        _sendEmailResult = result;
    }

    public void SetValidateRecipientResult(bool result)
    {
        _validateRecipientResult = result;
    }

    public void AddValidRecipient(string email)
    {
        _validRecipients.Add(email);
    }

    public void Reset()
    {
        _sentEmails.Clear();
        _validRecipients.Clear();
        _sendEmailResult = true;
        _validateRecipientResult = true;
    }
}

public record EmailRecord(string Recipient, string Subject, string Body);
```

### 3. Register the Fake in Your AppFactory

Update your existing `AppFactory` (which extends `WebApplicationFactory<Program>`) to replace the real `INotificationService` registration with the fake:

```csharp
// HealthCare.Api.Tests/AppFactory.cs
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;

namespace HealthCare.Api.Tests;

public class AppFactory : WebApplicationFactory<Program>
{
    public FakeNotificationService FakeNotificationService { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove the real INotificationService registration
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(INotificationService));

            if (descriptor != null)
            {
                services.Remove(descriptor);
            }

            // Register the fake as a singleton
            services.AddSingleton<INotificationService>(FakeNotificationService);
        });
    }
}
```

### 4. Use in Tests

Now you can use the fake in your integration tests:

```csharp
// HealthCare.Api.Tests/NotificationTests.cs
using System.Net;
using System.Net.Http.Json;
using Xunit;

namespace HealthCare.Api.Tests;

public class NotificationTests : IClassFixture<AppFactory>
{
    private readonly AppFactory _factory;
    private readonly HttpClient _client;

    public NotificationTests(AppFactory factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task SendNotification_WithValidRecipient_ReturnsSuccess()
    {
        // Arrange
        _factory.FakeNotificationService.SetValidateRecipientResult(true);
        _factory.FakeNotificationService.SetSendEmailResult(true);

        var request = new
        {
            Recipient = "user@example.com",
            Subject = "Test",
            Body = "Hello"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/notifications/send", request);

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Single(_factory.FakeNotificationService.SentEmails);
        Assert.Equal("user@example.com", _factory.FakeNotificationService.SentEmails[0].Recipient);
    }

    [Fact]
    public async Task SendNotification_WhenSendFails_ReturnsBadRequest()
    {
        // Arrange
        _factory.FakeNotificationService.SetSendEmailResult(false);

        var request = new
        {
            Recipient = "user@example.com",
            Subject = "Test",
            Body = "Hello"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/notifications/send", request);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }
}
```

### Alternative: Using NSubstitute

If you prefer using a mocking library instead of a hand-rolled fake, you can use NSubstitute:

```csharp
// Install NSubstitute NuGet package first
// dotnet add package NSubstitute

using NSubstitute;

public class AppFactory : WebApplicationFactory<Program>
{
    public INotificationService NotificationServiceMock { get; } = Substitute.For<INotificationService>();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(INotificationService));

            if (descriptor != null)
            {
                services.Remove(descriptor);
            }

            services.AddSingleton(NotificationServiceMock);
        });
    }
}
```

Then in tests:

```csharp
[Fact]
public async Task SendNotification_WithValidRecipient_ReturnsSuccess()
{
    // Arrange
    _factory.NotificationServiceMock
        .ValidateRecipientAsync(Arg.Any<string>())
        .Returns(true);

    _factory.NotificationServiceMock
        .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>())
        .Returns(true);

    var request = new { Recipient = "user@example.com", Subject = "Test", Body = "Hello" };

    // Act
    var response = await _client.PostAsJsonAsync("/api/notifications/send", request);

    // Assert
    Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    await _factory.NotificationServiceMock
        .Received(1)
        .SendEmailAsync("user@example.com", "Test", "Hello");
}
```

Both approaches work well with ports and adapters. The hand-rolled fake gives you more explicit control and is easier to debug, while NSubstitute is more concise for simple scenarios. Choose whichever fits your team's conventions.

## Summary Detail: TP2 — `FakeNotificationService (service + WAF)`

### Test Prompt

"How would I set up a fake for our INotificationService interface so I can use it in unit integration tests? The service has two methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateRecipientAsync(string email) which returns Task<bool>. We're using ports and adapters in our HealthCare.Api project and I need this to plug into our existing AppFactory that extends WebApplicationFactory."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 15/15 (100%)
- **With-skill pass rate:** 15/15 (100%)
- **Without-skill pass rate:** 2/15 (13%)
- **Guardrails uniquely enforced by skill:** G2, G3, G5, G6, G7, G8, G9, G13, G17, G19, G21, G22, G23
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G20
- **Natural vs with-skill alignment:** 100%

The skill was correctly selected in the natural run, with all key terms in the prompt (fake, outgoing port, unit integration tests, WebApplicationFactory, ports and adapters) mapping directly to the skill description. Both the natural and with-skill outputs achieved 100% compliance across all 15 applicable guardrails, while the without-skill output passed only 2 of 15 — producing a fundamentally different artifact (a hand-rolled fake implementing the interface directly) that violates the NSubstitute-based architecture pattern prescribed by the skill. The 13 guardrails uniquely enforced by the skill demonstrate strong, measurable impact.

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Expected:** `dotnet-test-utils-testdoubles-fakes` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt contains multiple strong signal terms that directly match the skill description: "fake", "INotificationService interface", "unit integration tests", "ports and adapters", and "WebApplicationFactory". The natural runner correctly identified these as mapping to the test doubles/fakes skill rather than any other skill in the workspace.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Expose `Substitute` property typed as port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Repository fakes: in-memory `List<T>` collection | Structure | N/A | N/A | N/A | N/A |
| G5 | Service fakes: NO in-memory collections | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Constructor: init via `Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | `Initialise()` with `ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Default behaviors in `Initialise()` via `.Returns()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Repository fakes: `Given()` helper | Required elements | N/A | N/A | N/A | N/A |
| G11 | Repository fakes: `Get(Guid)` helper | Required elements | N/A | N/A | N/A | N/A |
| G12 | Mutating methods update collection | Code style | N/A | N/A | N/A | N/A |
| G13 | `Arg.Any<T>()` for argument matching | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | `x.Arg<T>()` for argument extraction | Code style | N/A | N/A | N/A | N/A |
| G15 | LINQ queries on in-memory collection | Code style | N/A | N/A | N/A | N/A |
| G16 | `Task.FromResult(value)` for `Task<T>` | Code style | N/A | N/A | N/A | N/A |
| G17 | `Task<bool>` auto-wrapping with `.Returns(_ => true/false)` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | `Expression<Func<T,bool>>` uses `.Compile()` | Code style | N/A | N/A | N/A | N/A |
| G19 | Prefer `Returns(_ => value)` lambda syntax | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Fakes for outgoing ports in ports and adapters | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G21 | WAF integration: `ConfigureTestServices`, `RemoveAll` + `AddSingleton`/`AddTransient` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Override behavior via `Substitute` property with `.Returns()`, `.Throws()` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | NSubstitute verification: `Received(n)`, `DidNotReceive()`, `Arg.Is<T>()` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2 (Without Skill):** Namespace is `HealthCare.Api.Tests.Fakes` instead of the required `HealthCare.Api.Tests.Utils.TestDoubles.Fakes`.
- **G3 (Without Skill):** No `Substitute` property. The class directly implements `INotificationService` as a hand-rolled fake instead of wrapping an NSubstitute proxy.
- **G5 (Without Skill):** The service fake contains in-memory collections (`_sentEmails` list and `_validRecipients` hashset) despite being a service that does not manage state.
- **G6 (Without Skill):** Constructor does not use `NSubstitute.Substitute.For<T>()` and does not call `Initialise()`. The class is a hand-rolled implementation.
- **G7 (Without Skill):** The main fake implementation does not include `using NSubstitute;` or `using NSubstitute.ClearExtensions;` directives. NSubstitute is only mentioned as an alternative approach at the end.
- **G8 (Without Skill):** Has a `Reset()` method instead of `Initialise()`, and does not call `Substitute.ClearSubstitute()`.
- **G9 (Without Skill):** No `Initialise()` method exists. Default behaviors are set via private fields and setter methods rather than NSubstitute `.Returns()` calls.
- **G13 (Without Skill):** No NSubstitute `Arg.Any<T>()` usage in the main fake implementation.
- **G17 (Without Skill):** Uses `Task.FromResult()` in the hand-rolled fake instead of leveraging NSubstitute auto-wrapping with `.Returns(_ => true/false)`.
- **G19 (Without Skill):** No NSubstitute `.Returns()` calls in the main fake; the alternative section uses `.Returns(true)` without lambda syntax.
- **G21 (Without Skill):** Uses `ConfigureServices` instead of `ConfigureTestServices`, uses manual `services.Remove(descriptor)` instead of `RemoveAll`, and registers the fake instance directly instead of the `Substitute` property.
- **G22 (Without Skill):** Test behavior is overridden via custom setter methods (`SetSendEmailResult`, `SetValidateRecipientResult`) instead of accessing a `Substitute` property with NSubstitute `.Returns()`.
- **G23 (Without Skill):** Tests use `Assert.Single()` and direct property checks for verification instead of NSubstitute `Received(n)`, `DidNotReceive()`, and `Arg.Is<T>()` patterns.

## Generated Outputs

### Natural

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

### With Skill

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

### Without Skill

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

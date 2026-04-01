# Evaluation Conclusion

## Metadata
- **Test Prompt:** "How would I set up a Fake for our INotificationService in a healthcare .NET project? The service has async methods SendEmailAsync(string recipient, string message) returning Task<bool> and ValidateRecipientAsync(string recipient) returning Task<bool>. We're using the ports and adapters architecture and NSubstitute for our test doubles."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both with-skill and natural outputs achieved 100% guardrail compliance (14/14), while the without-skill output only achieved 29% (4/14). The skill provides decisive value by enforcing the correct naming convention for the `Substitute` property, the `Initialise()` method pattern with `ClearSubstitute()`, the lambda `Returns(_ => value)` syntax, the correct namespace structure, and the service-pattern guidance of not adding helper methods.

## Summary

- **Total guardrails evaluated:** 20 (14 applicable, 6 N/A)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 14/14 (100%)
- **With-skill pass rate:** 14/14 (100%)
- **Without-skill pass rate:** 4/14 (29%)
- **Guardrails uniquely enforced by skill:** G2, G5, G6, G8, G9, G15, G16, G17, G18, G19
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G4, G12, G20
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdoubles-fakes`
- **Expected selection:** `dotnet-test-utils-testdoubles-fakes` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks about creating a "Fake" for an outgoing port (`INotificationService`) in a .NET project using "ports and adapters architecture" with "NSubstitute". These keywords directly match the skill's description, making selection unambiguous.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Fake class must be named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Class must expose a `Substitute` property typed as the port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Repository Fakes must maintain an in-memory `List<T>` collection | Structure | N/A | N/A | N/A | N/A |
| G4 | Service Fakes typically do NOT maintain in-memory collections | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | Constructor must initialize substitute using `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `Initialise()` must reset in-memory collection using `[]` syntax | Structure | N/A | N/A | N/A | N/A |
| G8 | `Initialise()` must call `Substitute.ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Mutating methods must update in-memory collection | Code style | N/A | N/A | N/A | N/A |
| G11 | Query methods must return data from in-memory collection | Code style | N/A | N/A | N/A | N/A |
| G12 | Async `Task<bool>` methods leverage NSubstitute auto-wrap | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G13 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | N/A | N/A | N/A | N/A |
| G14 | Repository Fakes must provide `Given()` and `Get()` helper methods | Required elements | N/A | N/A | N/A | N/A |
| G15 | Service Fakes typically only need default behavior in `Initialise()` — no helper methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | Fakes must integrate via WebApplicationFactory using `ConfigureTestServices` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Use `Arg.Any<T>()` in `Initialise()` for flexible defaults | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Fakes replace outgoing ports in ports and adapters architecture | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |

### Guardrail Failure Details

- **G2:** Class must expose a `Substitute` property typed as the port interface
    - **(Without-skill):** The property is named `Instance` instead of `Substitute`. The guardrail requires the property to be named `Substitute`.

- **G5:** Constructor must initialize the substitute using `NSubstitute.Substitute.For<T>()` and call an `Initialise()` method
    - **(Without-skill):** The constructor uses `Substitute.For<INotificationService>()` (not fully qualified with `NSubstitute.`) and does not call an `Initialise()` method. Default behaviors are set up inline in the constructor instead.

- **G6:** Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;`
    - **(Without-skill):** Only includes `using NSubstitute;`. The `using NSubstitute.ClearExtensions;` directive is missing because `ClearSubstitute()` is never called.

- **G8:** `Initialise()` must call `Substitute.ClearSubstitute()` to reset NSubstitute state
    - **(Without-skill):** There is no `Initialise()` method and `ClearSubstitute()` is never called. This means NSubstitute state cannot be reset between tests.

- **G9:** `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()`
    - **(Without-skill):** Default behaviors are set up in the constructor, but there is no `Initialise()` method. The guardrail requires these defaults to be in `Initialise()` so they can be re-applied when resetting between tests.

- **G15:** Service Fakes typically only need default behavior setup in `Initialise()` — no helper methods required
    - **(Without-skill):** The class includes nine helper methods (`SetupSendEmailSuccess`, `SetupSendEmailFailure`, `SetupSendEmailFailureForAll`, `SetupValidateRecipientSuccess`, `SetupValidateRecipientFailure`, `SetupSendEmailThrows`, `VerifySendEmailWasCalled`, `VerifySendEmailWasNotCalled`, `VerifyValidateRecipientWasCalled`). The skill pattern delegates behavior overrides and verification to the test code directly using NSubstitute APIs on the `Substitute` property.

- **G16:** Fakes must integrate into test fixtures via WebApplicationFactory, registered through `ConfigureTestServices`
    - **(Without-skill):** Uses `ConfigureServices` instead of `ConfigureTestServices` and manually finds and removes the service descriptor instead of using `RemoveAll`. The guardrail specifies `ConfigureTestServices` for proper test service replacement.

- **G17:** Prefer `Returns(_ => value)` lambda syntax over `Returns(value)`
    - **(Without-skill):** Uses `.Returns(Task.FromResult(true))` throughout instead of the preferred `.Returns(_ => true)` lambda syntax.

- **G18:** Use `Arg.Any<T>()` in `Initialise()` for flexible defaults
    - **(Without-skill):** While `Arg.Any<string>()` is used in the constructor defaults, there is no `Initialise()` method. The guardrail specifically requires `Arg.Any<T>()` to be used in `Initialise()`.

- **G19:** Namespace must follow the pattern `[YourNamespace].Tests.Utils.TestDoubles.Fakes`
    - **(Without-skill):** Uses `namespace Healthcare.Tests.Fakes;` which omits the `Utils.TestDoubles` segments. Expected `Healthcare.Tests.Utils.TestDoubles.Fakes`.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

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

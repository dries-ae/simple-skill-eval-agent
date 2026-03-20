# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a Fake for my IEmailNotificationService port. It has two async methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateEmailAsync(string email) which returns Task<bool>. Generate the Fake class for use in my unit integration tests."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;

namespace YourNamespace.Tests.Utils.TestDoubles.Fakes;

public class FakeEmailNotificationService
{
    public IEmailNotificationService Substitute { get; }

    public FakeEmailNotificationService()
    {
        Substitute = NSubstitute.Substitute.For<IEmailNotificationService>();
        Initialise();
    }

    public void Initialise()
    {
        Substitute.ClearSubstitute();

        // Async method returning Task<bool> - NSubstitute auto-wraps in Task
        Substitute
            .SendEmailAsync(Arg.Any<string>(), Arg.Any<string>(), Arg.Any<string>())
            .Returns(_ => true);

        // Async method returning Task<bool> - NSubstitute auto-wraps in Task
        Substitute
            .ValidateEmailAsync(Arg.Any<string>())
            .Returns(_ => true);
    }
}
```

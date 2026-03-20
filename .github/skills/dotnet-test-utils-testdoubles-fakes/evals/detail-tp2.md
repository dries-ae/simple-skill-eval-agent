## Detail: TP2 — `Service Fake for IEmailNotificationService`

### Test Prompt

"I need a Fake for my IEmailNotificationService port. It has two async methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateEmailAsync(string email) which returns Task<bool>. Generate the Fake class for use in my unit integration tests."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 18/18 (100%)
- **Without-skill pass rate:** 1/18 (6%)
- **Guardrails uniquely enforced by the skill:** G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18
- **Guardrails violated despite the skill:** None

The skill produced a fully compliant service Fake using NSubstitute with the correct wrapper pattern, `Substitute` property, `Initialise()` method, `ClearSubstitute()` reset, and lambda-based `.Returns()` setups — all matching the skill's prescribed architecture. Without the skill, the output defaulted to a hand-rolled interface implementation with in-memory tracking collections and no NSubstitute usage, violating 17 out of 18 guardrails. The only naturally followed guardrail (class naming) is a common convention and does not demonstrate skill influence.

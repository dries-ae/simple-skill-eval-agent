## Detail: TP3 — `GitHubUserService with WireMock`

### Test Prompt

"Write integration tests for the GitHubUserService that calls the external GitHub API. Test the IsValidUser method for both a valid user (API returns 200) and an invalid user (API returns 404) using WireMock."

### Generated Output (With Skill)

```csharp
using FluentAssertions;
using Microsoft.Extensions.DependencyInjection;
using {YourProject}.Adapters.Services;
using Xunit;
using Xunit.Abstractions;

namespace {YourProject}.Tests.Integration.Services;

public class GitHubUserService : IClassFixture<AppFixture>
{
    private readonly AppFixture _fixture;
    private readonly IGitHubUserService _subject;

    public GitHubUserService(AppFixture fixture)
    {
        _fixture = fixture;
        _subject = _fixture.App.Services
            .GetService<IGitHubUserService>()!;
    }

    [Fact]
    public async Task IsValidUser_ValidUser()
    {
        var username = "ValidUser";
        _fixture.ExternalApiMock.SetupIsValidUser(username);

        var result = await _subject.IsValidUser(username);

        result.Should().BeTrue();
    }

    [Fact]
    public async Task IsValidUser_InvalidUser()
    {
        var result = await _subject.IsValidUser("InvalidUser");

        result.Should().BeFalse();
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 17/17 (100%)
- **Without-skill pass rate:** 4/17 (24%)
- **Guardrails uniquely enforced by the skill:** G1 (Services/ namespace), G2 (class name without Tests suffix), G3 (method naming pattern), G4 (field naming `_fixture`/`_subject`), G5 (IClassFixture), G6 (DI resolution via GetService), G7 (`_fixture` reference for ExternalApiMock), G8 (WireMock Setup for success case), G9 (no WireMock setup for failure case), G13 (required usings including DependencyInjection), G14 (no direct WireMockServer instantiation), G15 (no direct SUT construction), G16 (AppFixture manages infrastructure lifecycle)
- **Guardrails violated despite the skill:** None

# Test Prompt Result

## Metadata
- **Test Prompt:** "Write integration tests for the GitHubUserService that calls the external GitHub API. Test the IsValidUser method for both a valid user (API returns 200) and an invalid user (API returns 404) using WireMock."
- **Mode:** With Skill
- **Skill:** `dotnet-test-integration`
- **Generated at:** March 20, 2026

## Generated Output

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

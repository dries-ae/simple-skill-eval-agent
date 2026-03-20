# Test Prompt Result

## Metadata
- **Test Prompt:** "Write integration tests for the GitHubUserService that calls the external GitHub API. Test the IsValidUser method for both a valid user (API returns 200) and an invalid user (API returns 404) using WireMock."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;
using FluentAssertions;
using Microsoft.Extensions.DependencyInjection;
using WireMock.RequestBuilders;
using WireMock.ResponseBuilders;
using WireMock.Server;
using Xunit;

namespace MyApp.IntegrationTests;

public class GitHubUserServiceTests : IAsyncLifetime
{
    private WireMockServer _wireMockServer = null!;
    private GitHubUserService _sut = null!;

    public Task InitializeAsync()
    {
        _wireMockServer = WireMockServer.Start();

        var httpClient = new HttpClient
        {
            BaseAddress = new Uri(_wireMockServer.Url!)
        };

        _sut = new GitHubUserService(httpClient);

        return Task.CompletedTask;
    }

    public Task DisposeAsync()
    {
        _wireMockServer.Stop();
        _wireMockServer.Dispose();
        return Task.CompletedTask;
    }

    [Fact]
    public async Task IsValidUser_WhenUserExists_ReturnsTrue()
    {
        // Arrange
        var username = "octocat";

        _wireMockServer
            .Given(
                Request.Create()
                    .WithPath($"/users/{username}")
                    .UsingGet())
            .RespondWith(
                Response.Create()
                    .WithStatusCode(HttpStatusCode.OK)
                    .WithHeader("Content-Type", "application/json")
                    .WithBody("""
                    {
                        "login": "octocat",
                        "id": 1,
                        "name": "The Octocat"
                    }
                    """));

        // Act
        var result = await _sut.IsValidUser(username);

        // Assert
        result.Should().BeTrue();
    }

    [Fact]
    public async Task IsValidUser_WhenUserDoesNotExist_ReturnsFalse()
    {
        // Arrange
        var username = "nonexistent-user-xyz-123";

        _wireMockServer
            .Given(
                Request.Create()
                    .WithPath($"/users/{username}")
                    .UsingGet())
            .RespondWith(
                Response.Create()
                    .WithStatusCode(HttpStatusCode.NotFound)
                    .WithHeader("Content-Type", "application/json")
                    .WithBody("""
                    {
                        "message": "Not Found",
                        "documentation_url": "https://docs.github.com/rest"
                    }
                    """));

        // Act
        var result = await _sut.IsValidUser(username);

        // Assert
        result.Should().BeFalse();
    }
}
```

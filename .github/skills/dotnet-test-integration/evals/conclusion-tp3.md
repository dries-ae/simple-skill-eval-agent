# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Write integration tests for the GitHubUserService that calls the external GitHub API. Test the IsValidUser method for both a valid user (API returns 200) and an invalid user (API returns 404) using WireMock."
- **Skill:** `dotnet-test-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Namespace must follow `{YourProject}.Tests.Integration.Services` for external service tests | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Class name must be `{ServiceName}` (not `{ServiceName}Tests`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Test method naming pattern: `{Method}_{Scenario}` (e.g. `IsValidUser_ValidUser`, `IsValidUser_InvalidUser`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | Field naming: `_fixture` for AppFixture, `_subject` for SUT | Naming | ✅ Pass | ❌ Fail | Positive |
| G5 | Test class must implement `IClassFixture<AppFixture>` to share infrastructure | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Service SUT must be resolved from DI container via `_fixture.App.Services.GetService<T>()!` | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Store `_fixture` reference to access `ExternalApiMock` setup methods | Structure | ✅ Pass | ❌ Fail | Positive |
| G8 | For valid user test: configure WireMock via `_fixture.ExternalApiMock.Setup{Action}()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | For invalid user test: do NOT configure WireMock — unmatched requests return non-success by default | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | Use `FluentAssertions` for all assertions (`.Should().BeTrue()`, `.Should().BeFalse()`) | Required elements | ✅ Pass | ✅ Pass | None |
| G11 | Use `[Fact]` attribute on test methods | Required elements | ✅ Pass | ✅ Pass | None |
| G12 | Use `async Task` for async service methods | Code style | ✅ Pass | ✅ Pass | None |
| G13 | Required using statements: FluentAssertions, Microsoft.Extensions.DependencyInjection, Adapters.Services, Xunit, Xunit.Abstractions | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Do NOT directly instantiate `WireMockServer` in the test class — use `ExternalApiMock` from the fixture | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G15 | Do NOT directly construct the SUT with `new` — resolve from DI container | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G16 | AppFixture manages all infrastructure lifecycle — tests do NOT start/stop containers or WireMock | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G17 | Tests verify adapter layer against real/realistic infrastructure, not business logic or controllers | Structure | ✅ Pass | ✅ Pass | None |

## Summary

- **Total guardrails evaluated:** 17
- **With-skill pass rate:** 17/17 (100%)
- **Without-skill pass rate:** 4/17 (24%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G13, G14, G15, G16
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G10, G11, G12, G17

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate versus 24% without it, demonstrating strong enforcement across 13 unique guardrails. The without-skill output used a fundamentally different architecture (direct WireMockServer instantiation, manual lifecycle management via `IAsyncLifetime`, direct SUT construction) that violates the project's ports-and-adapters integration test conventions. The only guardrails both outputs satisfied were generic testing best practices (FluentAssertions, `[Fact]`, `async Task`, adapter-level scope) that any competent LLM would follow regardless of the skill.

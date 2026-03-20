# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Generate the unit integration test class for GET /api/products/{id}. The endpoint requires authentication and uses FakeProductRepository. Make sure to test not found, forbidden for different users, and internal server error scenarios."
- **Skill:** `dotnet-test-unit-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Namespace follows `{ProjectName}.Tests.Unit.Integration/{EntityPlural}` | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Class named `{Entity}_{HttpAction}` (e.g., `Product_GetById`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | `[Collection(ApiCollectionFixture.Identifier)]` attribute on class | Structure | ✅ Pass | ❌ Fail | Positive |
| G4 | Test method naming: `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor takes `ApiFixture fixture` and `ITestOutputHelper output` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Private readonly fields `_fixture`, `_output`, `_requestHelper` | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Call `.Initialise()` on all Fakes in constructor | Structure | ✅ Pass | ❌ Fail | Positive |
| G8 | Use `Fake.Given()` to pre-populate data in constructor | Structure | ✅ Pass | ❌ Fail | Positive |
| G9 | Initialize `RequestHelper` with `_output`, `_fixture.HttpClient`, and base endpoint | Structure | ✅ Pass | ❌ Fail | Positive |
| G10 | Call `AuthorizeHttpClient()` in constructor for authenticated endpoints | Structure | ✅ Pass | ❌ Fail | Positive |
| G11 | Use `RequestHelper` methods for HTTP requests (never raw `HttpClient`) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G12 | Specify expected `HttpStatusCode` in `RequestHelper` calls | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | Use generic type parameter `<T>` for typed responses | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Use validation extension methods (`ValidateNotFound()`, `ValidateForbidden()`, etc.) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | Never use FluentAssertions directly (except `.BeEquivalentTo()`) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G16 | Use `Fake.Substitute` (NSubstitute) for verification (`.Received()`, `.DidNotReceive()`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G17 | Use `TestDataBuilders` with `.Random` for test data generation | Required elements | ✅ Pass | ❌ Fail | Positive |
| G18 | Use `RemoveAuthorization()` and `AuthorizeHttpClient()` for auth scenario tests | Required elements | ✅ Pass | ❌ Fail | Positive |
| G19 | Never write inline data creation (always use builders) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G20 | Follow Arrange-Act-Assert pattern | Code style | ✅ Pass | ✅ Pass | None |
| G21 | Include required using statements (NSubstitute, Xunit.Abstractions, project test utils, etc.) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G22 | Tests should be `async Task` | Code style | ✅ Pass | ✅ Pass | None |
| G23 | Happy path first, then alternative, then error cases (ordering) | Ordering | ✅ Pass | ✅ Pass | None |
| G24 | Cover happy path, not found, unauthorized, forbidden, and internal server error scenarios | Required elements | ✅ Pass | ✅ Pass | None |

## Summary

- **Total guardrails evaluated:** 24
- **With-skill pass rate:** 24/24 (100%)
- **Without-skill pass rate:** 4/24 (17%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G21
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G20, G22, G23, G24

## Verdict

SKILL EFFECTIVE

The skill achieved a perfect 100% pass rate versus only 17% without it. All 20 architecture-specific guardrails — covering the `ApiFixture`/`RequestHelper` infrastructure, naming conventions, `TestDataBuilder` usage, NSubstitute-based Fake verification, and validation extension methods — were exclusively enforced by the skill. The without-skill output produced a fundamentally different test architecture (raw `WebApplicationFactory`, inline data creation, direct FluentAssertions, custom Fake class) that violates nearly every structural and tooling guardrail defined in the skill.

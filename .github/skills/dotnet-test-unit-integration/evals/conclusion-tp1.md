# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Write unit integration tests for the POST /api/orders/ endpoint that creates a new order. The handler uses IOrderRepository and IPaymentService. Include tests for successful creation, missing required fields, unauthorized access, and repository errors."
- **Skill:** `dotnet-test-unit-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Namespace/folder follows `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Class name follows `{Entity}_{HttpAction}` pattern (e.g. `Order_Create`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Test method names follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | Class uses `[Collection(ApiCollectionFixture.Identifier)]` attribute | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor accepts `ApiFixture fixture` and `ITestOutputHelper output` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Class has `_fixture` (ApiFixture), `_output` (ITestOutputHelper), `_requestHelper` (RequestHelper) fields | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Constructor calls `.Initialise()` on all Fakes to reset state | Structure | ✅ Pass | ❌ Fail | Positive |
| G8 | Constructor initializes `RequestHelper` with `_output`, `_fixture.HttpClient`, and base endpoint | Structure | ✅ Pass | ❌ Fail | Positive |
| G9 | Uses `_requestHelper.AuthorizeHttpClient()` for authenticated endpoints | Structure | ✅ Pass | ❌ Fail | Positive |
| G10 | All HTTP requests go through `RequestHelper` methods (never raw HttpClient) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G11 | Expected `HttpStatusCode` is specified in `RequestHelper` call parameters | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | Test data generated via `TestDataBuilders` with `.Random` (e.g. `OrderCreateDtoBuilder.Random.Build()`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | Pre-existing data populated via `Fake.Given()` | Required elements | N/A | N/A | None |
| G14 | NSubstitute used via `.Substitute` property on Fakes (not Moq) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | Assertions use validation extension methods (`ValidateContent()`, `ValidateBadRequest()`, `ValidateContains()`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G16 | Repository/service interactions verified via NSubstitute `Received()` / `DidNotReceive()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G17 | FluentAssertions not used directly except `.BeEquivalentTo()` | Prohibited patterns | ✅ Pass | ✅ Pass | None |
| G18 | No inline test data creation — always use Test Utils (Builders, Fakes, Validation) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G19 | Tests follow Arrange-Act-Assert pattern with `// Arrange`, `// Act`, `// Assert` comments | Code style | ✅ Pass | ✅ Pass | None |
| G20 | Required using statements present (System.Net, FluentAssertions, NSubstitute, NSubstitute.ExceptionExtensions, NSubstitute.ReturnsExtensions, Xunit.Abstractions, project-specific) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G21 | Test scenarios cover happy path, validation failures, unauthorized, and error handling | Required elements | ✅ Pass | ✅ Pass | None |
| G22 | `ValidateContent()` used inside `Arg.Is<T>()` predicates for interaction verification | Code style | ✅ Pass | ❌ Fail | Positive |
| G23 | `_requestHelper.RemoveAuthorization()` used for unauthenticated test scenarios | Code style | ✅ Pass | ❌ Fail | Positive |
| G24 | Tests ordered: happy path first, then validation/alternative, then error cases | Code style | ✅ Pass | ✅ Pass | None |

## Summary

- **Total guardrails evaluated:** 24 (22 applicable)
- **With-skill pass rate:** 22/22 (100%)
- **Without-skill pass rate:** 5/22 (23%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G14, G15, G16, G18, G20, G22, G23 (19 guardrails)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G17, G19, G21, G24

## Verdict

SKILL EFFECTIVE

The skill enforced 19 out of 22 applicable guardrails that the without-skill output violated, achieving a 100% pass rate versus only 23% without the skill. The without-skill output used a fundamentally different architecture (Moq instead of NSubstitute, raw `WebApplicationFactory` instead of `ApiFixture`, inline data creation instead of TestDataBuilders, xUnit Assert instead of validation extension methods), demonstrating that the skill is essential for producing output conforming to the ports-and-adapters unit integration test patterns.

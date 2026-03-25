# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I'm building a healthcare API with a Patient entity that has properties like FirstName (string), LastName (string), DateOfBirth (DateTime), Email (string), and InsuranceNumber (string). The Patient resource lives at /api/patients/ and supports POST to create a new patient. The endpoint requires Admin role authorization and calls an external validation service to verify the insurance number. Set up the full unit integration test class covering the create operation, including all edge cases and security checks."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-unit-integration`
- **Expected selection:** `dotnet-test-unit-integration` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "set up the full unit integration test class" for a POST endpoint, directly matching the skill's description of "guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters architecture." The terminology, architecture pattern, and request scope (edge cases, security checks) all align precisely with this skill. No other skill (handler, controller, test utility skills) covers test class creation.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Test files in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Test class names follow `{Entity}_{HttpAction}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Test method names follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor accepts `ApiFixture fixture` and `ITestOutputHelper output` as private readonly fields | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Constructor calls `.Initialise()` on all Fakes | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Constructor initializes `RequestHelper` with `_output`, `_fixture.HttpClient`, and base endpoint URL | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Arrange-Act-Assert pattern with explicit comments | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G9 | HTTP requests through `RequestHelper` methods | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Every HTTP request specifies expected `HttpStatusCode` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Test data via `TestDataBuilders` with `.Random` and `.With()` — never inline | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Assertions use validation extension methods — no raw FluentAssertions except `.BeEquivalentTo()` | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Pre-populate data using `Fake.Given()` for shared class-level fields | Required elements | N/A | N/A | N/A | N/A |
| G14 | Verify both response content AND repository/service interactions via `Received()`/`DidNotReceive()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Tests ordered: happy path → alternative paths → error cases | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | Auth test scenarios: Unauthorized (no token), Forbidden (insufficient role) | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Validation test scenarios: missing fields, invalid data, invalid format | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G18 | Error handling test scenarios: repository errors, external service errors → InternalServerError | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Edge case scenarios: unknown ID → NotFound, invalid ID format, empty collections | Required elements | N/A | N/A | N/A | N/A |
| G20 | Required using statements (`System.Net`, `FluentAssertions`, `Microsoft.AspNetCore.Mvc`, `NSubstitute`, `NSubstitute.ExceptionExtensions`, `NSubstitute.ReturnsExtensions`, `Xunit.Abstractions`, project namespaces) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G21 | NSubstitute patterns: `.Substitute` property, `Arg.Is<T>()`/`Arg.Any<T>()`, `.Returns()`/`.Throws()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Test methods are `async Task` with `[Fact]` attribute | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Use `RequestHelper.AuthorizeHttpClient()` and `RemoveAuthorization()` for auth control | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G24 | Generate missing TestDataBuilders, Fakes, or Validation extensions using companion skills | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1 (Without Skill):** Namespace is `HealthcareApi.Tests` with class `CreatePatientTests` — does not follow the `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` file/namespace convention.
- **G2 (Without Skill):** Class is named `CreatePatientTests` instead of the required `Patient_Create` pattern.
- **G3 (Without Skill):** Methods use `CreatePatient_WithValidRequest_ReturnsCreated` instead of `Post_Patient_WithValidRequest_ReturnsCreated` — missing the HTTP verb prefix.
- **G4 (Without Skill):** Uses `IClassFixture<HealthcareApiFixture>` instead of `[Collection(ApiCollectionFixture.Identifier)]`.
- **G5 (Without Skill):** Constructor accepts only `HealthcareApiFixture fixture`; missing `ITestOutputHelper output`. Field is not stored with the expected `ApiFixture` type.
- **G6 (Without Skill):** No `.Initialise()` calls on any Fakes in the constructor; Fakes are not used at all.
- **G7 (Without Skill):** No `RequestHelper` instantiation; HTTP requests are made directly via `HttpClient`.
- **G9 (Without Skill):** Uses `client.PostAsJsonAsync()` and `client.PostAsync()` directly instead of `RequestHelper` methods.
- **G10 (Without Skill):** Expected `HttpStatusCode` is checked in separate assertions after the HTTP call rather than being specified as a parameter of the request method.
- **G11 (Without Skill):** Uses a `CreateValidRequest()` helper with hardcoded inline values instead of `TestDataBuilders` with `.Random` and `.With()`.
- **G12 (Without Skill):** Uses raw FluentAssertions (`.Should().Be()`, `.Should().NotBeNull()`, `.Should().NotBe()`, `.Should().NotBeEmpty()`) instead of validation extension methods.
- **G14 (Without Skill):** Service interaction verification is isolated in a separate test method. Repository interactions are never verified. Response content and interactions are not validated together within individual tests.
- **G15 (Without Skill):** Authorization tests are placed second (after happy path, before validation), violating the required ordering of happy path → alternative paths → error cases.
- **G18 (Without Skill):** Has external service error test (`WhenInsuranceValidationThrows`) but no repository error test returning `InternalServerError`.
- **G20 (Without Skill):** Missing `Microsoft.AspNetCore.Mvc`, `NSubstitute.ExceptionExtensions`, `NSubstitute.ReturnsExtensions`, and `Xunit.Abstractions` from using statements.
- **G21 (Without Skill):** Mocks are accessed directly on `_fixture.InsuranceValidationService` instead of through a `.Substitute` property on a Fake wrapper.
- **G22 (Without Skill):** Several test methods use `[Theory]` with `[InlineData]` instead of `[Fact]`.
- **G23 (Without Skill):** Auth is controlled via `_fixture.CreateClientWithRole()` and `_fixture.CreateUnauthenticatedClient()` instead of `RequestHelper.AuthorizeHttpClient()` and `RemoveAuthorization()`.
- **G24 (Without Skill):** Creates a custom `HealthcareApiFixture` and `TestAuthHandler` inline rather than using/generating standard TestDataBuilders, Fakes, and Validation extensions via companion skills.

## Summary

- **Total guardrails evaluated:** 22 (G13 and G19 are N/A for a POST/Create endpoint)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 22/22 (100%)
- **With-skill pass rate:** 22/22 (100%)
- **Without-skill pass rate:** 3/22 (13.6%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G9, G10, G11, G12, G14, G15, G18, G20, G21, G22, G23, G24
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G8, G16, G17
- **Natural vs with-skill alignment:** 100%

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run based on the explicit request for a unit integration test class. Both the natural and with-skill outputs achieved 100% guardrail compliance, while the without-skill output passed only 3 of 22 applicable guardrails (13.6%), demonstrating that the skill is responsible for enforcing 19 guardrails covering naming conventions, constructor patterns, test infrastructure usage (RequestHelper, Fakes, TestDataBuilders), assertion patterns, test ordering, and NSubstitute conventions. The near-total gap between with-skill and without-skill outputs confirms the skill delivers substantial, measurable value.

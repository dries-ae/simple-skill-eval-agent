# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Add unit integration tests for the Invoice PATCH endpoint."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-unit-integration`
- **Expected selection:** `dotnet-test-unit-integration` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "Add unit integration tests" for a PATCH endpoint, which directly matches the skill's description of providing guidelines for implementing Unit Integration Tests for .NET APIs. The runner correctly identified this over other test utility skills (builders, fakes, validation methods) and production code skills (handler, controller).

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Test files in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Class names follow `{Entity}_{HttpAction}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Method names follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor accepts `ApiFixture` + `ITestOutputHelper`, stored as private readonly | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Constructor calls `.Initialise()` on all Fakes | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Constructor initializes `RequestHelper` with `_output`, `_fixture.HttpClient`, base URL | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Arrange-Act-Assert pattern with explicit comments | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G9 | HTTP requests through `RequestHelper` methods | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Every HTTP request specifies expected `HttpStatusCode` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Test data via `TestDataBuilders` with `.Random` and `.With()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Assertions via validation extension methods, no raw FluentAssertions except `.BeEquivalentTo()` | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Pre-populate data via `Fake.Given()`, class-level fields for shared data | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Verify response content AND interactions via `Received()` / `DidNotReceive()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Test ordering: happy path → alternative → error cases | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | Auth test scenarios: Unauthorized (no token), Forbidden (different user/insufficient role) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Validation test scenarios: missing required fields, invalid data, invalid format | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G18 | Error handling test scenarios: repository/service errors → InternalServerError | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Edge case scenarios: unknown ID → NotFound, invalid ID format, empty collections | Required elements | ✅ Pass | ❌ Fail | ✅ Pass | Negative |
| G20 | Required using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G21 | NSubstitute patterns: `.Substitute`, `Arg.Is<T>()`/`Arg.Any<T>()`, `.Returns()`/`.Throws()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Test methods are `async Task` with `[Fact]` | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G23 | Use `AuthorizeHttpClient()` and `RemoveAuthorization()` for auth control | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G24 | Generate missing TestDataBuilders/Fakes/Validation extensions via companion skills | Required elements | ❌ Fail | ❌ Fail | ❌ Fail | None |

### Guardrail Failure Details

- **G19 (With Skill):** The with-skill output is missing a test for invalid ID format (e.g., passing a non-GUID string). The natural output includes `Patch_Invoice_ForInvalidId_ReturnsNotFound` but the with-skill output omits this edge case entirely.
- **G19 (Without Skill):** N/A — the without-skill output actually includes a `PatchInvoice_WithInvalidId_ReturnsBadRequest` test and a `PatchInvoice_WithNonExistentId_ReturnsNotFound` test, so it passes this guardrail.
- **G24 (Natural):** The output references `InvoicePatchDtoBuilder`, `InvoiceBuilder`, `FakeInvoiceRepository`, and validation extension methods but does not mention checking for their existence or generating them via companion skills. Given the intentionally vague prompt that doesn't state these utilities exist, the output should have addressed this.
- **G24 (With Skill):** Same as natural — references builders, fakes, and validation extensions without generating or noting the need to generate missing ones.
- **G24 (Without Skill):** Does not use TestDataBuilders, Fakes, or validation extensions at all, so the question of generating missing ones is moot, but the guardrail is still violated since these are required patterns.

## Summary

- **Total guardrails evaluated:** 24
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 23/24 (95.8%)
- **With-skill pass rate:** 22/24 (91.7%)
- **Without-skill pass rate:** 4/24 (16.7%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G9, G10, G11, G12, G13, G14, G15, G16, G18, G20, G21, G23
- **Guardrails violated despite skill:** G24 (both natural and with-skill), G19 (with-skill only)
- **Guardrails followed without skill:** G8, G17, G19, G22
- **Natural vs with-skill alignment:** 95.8% (23/24 guardrails agree)

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and demonstrates overwhelming impact: 19 out of 24 guardrails are uniquely enforced by the skill, with the without-skill output passing only 4 guardrails (16.7%) compared to 23 (95.8%) for the natural run. This is particularly impressive given the TP3 prompt's intentional brevity ("Add unit integration tests for the Invoice PATCH endpoint."), which forces the skill to infer and apply all conventions by default. The only weaknesses are the consistently missed G24 (generating missing companion utilities) across all outputs and the with-skill output's omission of the invalid ID format edge case (G19).

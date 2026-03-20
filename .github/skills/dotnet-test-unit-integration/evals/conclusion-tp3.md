# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I need unit integration tests for the PATCH /api/invoices/{id} endpoint. The InvoicePatchDto has optional fields. Use InvoicePatchDtoBuilder for the request body and validate the response with ValidateContent. Also verify that the FakeInvoiceRepository received the update call."
- **Skill:** `dotnet-test-unit-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Namespace follows `{ProjectName}.Tests.Unit.Integration/{EntityPlural}` | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Class name follows `{Entity}_{HttpAction}` pattern (e.g., `Invoice_Patch`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Test method names follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | Class has `[Collection(ApiCollectionFixture.Identifier)]` attribute | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor accepts `ApiFixture fixture` and `ITestOutputHelper output` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Private readonly fields for `_fixture`, `_output`, `_requestHelper` | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Constructor calls `.Initialise()` on all Fakes | Structure | ✅ Pass | ❌ Fail | Positive |
| G8 | Constructor uses `Fake.Given()` to pre-populate shared test data | Structure | ✅ Pass | ❌ Fail | Positive |
| G9 | Constructor initializes `RequestHelper` with base endpoint | Structure | ✅ Pass | ❌ Fail | Positive |
| G10 | Constructor calls `AuthorizeHttpClient()` for authenticated endpoints | Structure | ✅ Pass | ❌ Fail | Positive |
| G11 | Uses `RequestHelper` methods for HTTP requests (not raw HttpClient) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | Uses typed generic parameter `<T>` for typed responses via RequestHelper | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | Specifies expected `HttpStatusCode` as parameter in request call | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Uses validation extension methods (`ValidateContent()`, `ValidateNotFound()`, etc.) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | Uses `TestDataBuilders` with `.Random` static property | Required elements | ✅ Pass | ❌ Fail | Positive |
| G16 | Uses `.With(x => x.Property = value)` lambda syntax to override specific properties | Required elements | ✅ Pass | ❌ Fail | Positive |
| G17 | Verifies Fake interactions via `.Substitute.Received()` / `.DidNotReceive()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G18 | Uses `.Given()` on Fakes to seed data | Required elements | ✅ Pass | ❌ Fail | Positive |
| G19 | Never uses FluentAssertions directly in tests (except `.BeEquivalentTo()`) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G20 | Never writes inline data creation (uses builders instead) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G21 | Never uses raw `HttpClient` directly | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G22 | Tests ordered: happy path first, then alternative, then error cases | Ordering | ✅ Pass | ✅ Pass | None |
| G23 | Follows Arrange-Act-Assert pattern with comments | Code style | ✅ Pass | ✅ Pass | None |
| G24 | Includes all required using statements (System.Net, FluentAssertions, Microsoft.AspNetCore.Mvc, NSubstitute, NSubstitute.ExceptionExtensions, NSubstitute.ReturnsExtensions, Xunit.Abstractions, project-specific) | Code style | ✅ Pass | ❌ Fail | Positive |
| G25 | Includes authentication/authorization tests (Unauthorized, Forbidden) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G26 | Includes validation tests (BadRequest) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G27 | Includes error handling tests (InternalServerError) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G28 | Includes edge case tests (NotFound, optional fields) | Required elements | ✅ Pass | ✅ Pass | None |

## Summary

- **Total guardrails evaluated:** 28
- **With-skill pass rate:** 28/28 (100%)
- **Without-skill pass rate:** 3/28 (10.7%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G24, G25, G26, G27
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G22, G23, G28

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate compared to only 10.7% without it, demonstrating decisive impact across 25 of 28 guardrails. The without-skill output used entirely different conventions — raw HttpClient, `IClassFixture`, inline data creation, FluentAssertions for assertions, no RequestHelper, no `.Initialise()`/`.Given()` pattern, and omitted security and error scenario tests. The only guardrails met without the skill were generic best practices (AAA pattern, test ordering, and including a NotFound edge case) that any competent .NET test generator would follow.

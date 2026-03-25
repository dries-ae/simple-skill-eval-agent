# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a FakeInvoiceRepository class for the Invoice entity. The repository interface IInvoiceRepository has methods GetById, GetAll, Create, Update, and Delete. The Fake should use NSubstitute and support Given/Get/Initialise methods."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Negative

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdoubles-fakes`
- **Expected selection:** NOT `dotnet-test-unit-integration` (negative)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The natural run correctly identified that the prompt asks for a Fake test double class, not a unit integration test class. It selected `dotnet-test-utils-testdoubles-fakes`, which directly covers generating Fake implementations of outgoing ports using NSubstitute with Given/Get/Initialise methods. Every key term in the prompt — "Fake", "NSubstitute", "Given", "Get", "Initialise", and the repository interface pattern — maps to the test doubles skill, not the unit integration test skill.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Test files must be placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Naming | N/A | N/A | N/A | None |
| G2 | Test class names must follow `{Entity}_{HttpAction}` pattern | Naming | N/A | N/A | N/A | None |
| G3 | Test method names must follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming | N/A | N/A | N/A | None |
| G4 | Test classes must have `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements | N/A | N/A | N/A | None |
| G5 | Constructor must accept `ApiFixture fixture` and `ITestOutputHelper output` | Structure | N/A | N/A | N/A | None |
| G6 | Constructor must call `.Initialise()` on all Fakes to reset state | Ordering | N/A | N/A | N/A | None |
| G7 | Constructor must initialize `RequestHelper` | Structure | N/A | N/A | N/A | None |
| G8 | All tests must follow Arrange-Act-Assert with explicit comments | Structure | N/A | N/A | N/A | None |
| G9 | All HTTP requests must use `RequestHelper` methods | Required elements | N/A | N/A | N/A | None |
| G10 | Every HTTP request must specify expected `HttpStatusCode` | Required elements | N/A | N/A | N/A | None |
| G11 | Test data must use `TestDataBuilders` with `.Random` and `.With()` | Required elements | N/A | N/A | N/A | None |
| G12 | Assertions must use validation extension methods, not raw FluentAssertions | Prohibited patterns | N/A | N/A | N/A | None |
| G13 | Pre-populate test data using `Fake.Given()` as class-level fields | Required elements | N/A | N/A | N/A | None |
| G14 | Verify both response content AND repository/service interactions | Required elements | N/A | N/A | N/A | None |
| G15 | Tests ordered: happy path first, then alternative, then error cases | Ordering | N/A | N/A | N/A | None |
| G16 | Must include authentication/authorization test scenarios | Required elements | N/A | N/A | N/A | None |
| G17 | Must include validation test scenarios | Required elements | N/A | N/A | N/A | None |
| G18 | Must include error handling test scenarios | Required elements | N/A | N/A | N/A | None |
| G19 | Must include edge case test scenarios | Required elements | N/A | N/A | N/A | None |
| G20 | Required using statements for test classes | Required elements | N/A | N/A | N/A | None |
| G21 | Use NSubstitute patterns: `.Substitute` property, `Arg.Is<T>()`/`Arg.Any<T>()`, `.Returns()`/`.Throws()` | Code style | N/A | N/A | N/A | None |
| G22 | Test methods must be `async Task` with `[Fact]` attribute | Code style | N/A | N/A | N/A | None |
| G23 | Use `RequestHelper.AuthorizeHttpClient()` and `RemoveAuthorization()` | Required elements | N/A | N/A | N/A | None |
| G24 | Generate missing TestDataBuilders, Fakes, or Validation extensions first | Required elements | N/A | N/A | N/A | None |

### Guardrail Failure Details

No guardrail failures — all 24 guardrails are not applicable to this prompt because the request is for a Fake test double class, not a unit integration test class. The guardrails in the `dotnet-test-unit-integration` skill exclusively govern the structure and content of unit integration test classes.

## Summary

- **Total guardrails evaluated:** 24 (all N/A — none applicable to this Fake class generation prompt)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** N/A (0 applicable guardrails)
- **With-skill pass rate:** N/A (0 applicable guardrails)
- **Without-skill pass rate:** N/A (0 applicable guardrails)
- **Guardrails uniquely enforced by skill:** none (no guardrails applicable)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none (no guardrails applicable)
- **Natural vs with-skill alignment:** N/A (no applicable guardrails to compare)

## Verdict

SKILL EFFECTIVE

The negative test case performed as expected. The natural run correctly avoided selecting `dotnet-test-unit-integration` and instead routed to `dotnet-test-utils-testdoubles-fakes`, which is the appropriate skill for generating a Fake test double class. All 24 guardrails of the unit integration test skill are correctly inapplicable to this prompt — the skill's scope boundary is well-defined and the skill's triggering description successfully differentiates Fake generation (a companion skill concern) from test class authoring. The forced with-skill run also produced a reasonable Fake class rather than an incorrect test class, but it lacked the specificity of the correct skill's output (e.g., using `ClearReceivedCalls()` instead of `ClearSubstitute()`, missing the proper namespace).

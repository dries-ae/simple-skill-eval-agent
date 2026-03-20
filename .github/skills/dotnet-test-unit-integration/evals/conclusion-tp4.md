# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a FakeInvoiceRepository class for the IInvoiceRepository port. It should use NSubstitute, have an Initialise method to reset state, a Given method to seed data, and a Get method to retrieve entities from the in-memory collection."
- **Skill:** `dotnet-test-unit-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | File placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Naming | N/A | N/A | None |
| G2 | Class naming follows `{Entity}_{HttpAction}` pattern | Naming | N/A | N/A | None |
| G3 | `[Collection(ApiCollectionFixture.Identifier)]` attribute on test class | Structure | N/A | N/A | None |
| G4 | Test method naming: `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming | N/A | N/A | None |
| G5 | Constructor accepts `ApiFixture` and `ITestOutputHelper` | Structure | N/A | N/A | None |
| G6 | Constructor stores `_fixture`, `_output`, `_requestHelper` fields | Structure | N/A | N/A | None |
| G7 | Constructor calls `.Initialise()` on all Fakes | Structure | N/A | N/A | None |
| G8 | Constructor initializes `RequestHelper` with base endpoint | Structure | N/A | N/A | None |
| G9 | Arrange-Act-Assert pattern in test methods | Structure | N/A | N/A | None |
| G10 | Use `RequestHelper` methods for HTTP requests | Required elements | N/A | N/A | None |
| G11 | Specify expected `HttpStatusCode` in request calls | Required elements | N/A | N/A | None |
| G12 | Use validation extension methods, never raw assertions | Required elements | N/A | N/A | None |
| G13 | Use `TestDataBuilders` with `.Random` for test data generation | Required elements | N/A | N/A | None |
| G14 | Never use FluentAssertions directly (except `.BeEquivalentTo()`) | Prohibited patterns | N/A | N/A | None |
| G15 | Verify both response content AND repository/service interactions | Required elements | N/A | N/A | None |
| G16 | Fake naming follows `Fake{PortName}` pattern | Naming | ✅ Pass | ✅ Pass | None |
| G17 | Fakes must implement `Initialise()`, `Given()`, `Get()` methods | Required elements | ✅ Pass | ✅ Pass | None |
| G18 | Fakes must expose a `Substitute` property (NSubstitute mock) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G19 | Fakes must have a collection property for data | Required elements | ✅ Pass | ✅ Pass | None |
| G20 | `Given()` method returns the seeded entity | Structure | ✅ Pass | ❌ Fail | Positive |
| G21 | `Initialise()` clears collection and re-creates the Substitute | Structure | ✅ Pass | ❌ Fail | Positive |
| G22 | Include authentication/authorization tests for each endpoint | Required elements | N/A | N/A | None |
| G23 | Include validation tests for data validation | Required elements | N/A | N/A | None |
| G24 | Include error handling tests (repository/service errors) | Required elements | N/A | N/A | None |
| G25 | Test ordering: happy path first, then alternative, then error | Ordering | N/A | N/A | None |
| G26 | Required using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.) | Required elements | N/A | N/A | None |
| G27 | Always use Test Utils — never write inline validation or data creation | Prohibited patterns | N/A | N/A | None |
| G28 | Generate missing utils using referenced skills before writing tests | Required elements | N/A | N/A | None |

## Summary

- **Total guardrails evaluated:** 28
- **With-skill pass rate:** 5/5 applicable (100%)
- **Without-skill pass rate:** 2/5 applicable (40%)
- **Guardrails uniquely enforced by skill:** G18 (Substitute property name), G20 (Given() returns entity), G21 (Initialise() re-creates Substitute)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G16 (Fake{PortName} naming), G17 (Initialise/Given/Get methods), G19 (collection property)

## Verdict

SKILL EFFECTIVE

The skill enforced all applicable Fake-structure guardrails. Three critical guardrails were uniquely enforced: the with-skill output correctly named the mock-exposing property `Substitute` (vs. `Instance` in the without-skill output), the `Given()` method correctly returns the seeded entity (vs. `void` in the without-skill output), and `Initialise()` properly re-creates the NSubstitute mock (vs. only reconfiguring the existing one). However, 23 of 28 guardrails were N/A because the prompt targets Fake creation rather than test class authoring — the skill's primary domain. The differentiation is clear but narrow in scope for this prompt.

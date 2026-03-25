# Evaluation Conclusion

## Metadata
- **Test Prompt:** "How would I write unit integration tests for retrieving a single Appointment by ID and for listing all Appointments in our scheduling module? The GET endpoints are at /api/appointments/{id} and /api/appointments/. Both require the user to be authenticated but the GetAll endpoint is admin-only. We already have AppointmentBuilder, FakeAppointmentRepository, and the validation extensions in place."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-unit-integration`
- **Expected selection:** `dotnet-test-unit-integration` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks about writing "unit integration tests" for GET endpoints, mentions existing test utilities (AppointmentBuilder, FakeAppointmentRepository, validation extensions) that align with the skill's ports-and-adapters test infrastructure, and describes endpoint authentication requirements — all of which fall squarely within the `dotnet-test-unit-integration` skill's domain.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | File path `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Class name `{Entity}_{HttpAction}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Method name `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor accepts `ApiFixture fixture` and `ITestOutputHelper output` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Constructor calls `.Initialise()` on all Fakes | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Constructor initializes `RequestHelper` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Arrange-Act-Assert with explicit comments | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G9 | HTTP requests via `RequestHelper` methods | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Every request specifies expected `HttpStatusCode` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | TestDataBuilders with `.Random` and `.With()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Validation extension methods, no raw FluentAssertions except `.BeEquivalentTo()` | Prohibited patterns | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G13 | `Fake.Given()` with class-level fields | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Verify interactions via `Received()` / `DidNotReceive()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Test ordering: happy → alternative → error | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | Auth test scenarios: Unauthorized, Forbidden | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Validation test scenarios | Required elements | N/A | N/A | N/A | N/A |
| G18 | Error handling test scenarios (InternalServerError) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Edge cases: unknown ID, invalid ID format, empty collections | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Required using statements | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G21 | NSubstitute patterns: `.Substitute`, `Arg.Is/Any`, `.Returns/.Throws` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | `async Task` with `[Fact]` attribute | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G23 | `AuthorizeHttpClient()` and `RemoveAuthorization()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G24 | Generate missing utils using companion skills | Required elements | N/A | N/A | N/A | N/A |

### Guardrail Failure Details

- **G1 (Without Skill):** File is placed under `Scheduling.Tests.Integration.Appointments` namespace — missing `.Unit.` segment and file name uses `GetAppointmentByIdTests`/`GetAllAppointmentsTests` instead of `Appointment_GetById.cs`/`Appointment_GetAll.cs`.
- **G2 (Without Skill):** Class names are `GetAppointmentByIdTests` and `GetAllAppointmentsTests` instead of the required `Appointment_GetById` and `Appointment_GetAll` patterns.
- **G3 (Without Skill):** Method names follow `{Action}_When{Condition}_{Outcome}` pattern (e.g., `GetById_WhenNotAuthenticated_ReturnsUnauthorized`) instead of `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}`.
- **G4 (Without Skill):** Uses `IClassFixture<WebApplicationFactory<Program>>` instead of `[Collection(ApiCollectionFixture.Identifier)]`.
- **G5 (Without Skill):** Constructor accepts `WebApplicationFactory<Program> factory` instead of `ApiFixture fixture` and `ITestOutputHelper output`.
- **G6 (Without Skill):** No `.Initialise()` calls on Fakes; Fake state is not reset between tests.
- **G7 (Without Skill):** No `RequestHelper` initialization; HTTP requests are made directly via `HttpClient`.
- **G9 (Without Skill):** Uses `client.GetAsync(...)` directly instead of `RequestHelper` methods.
- **G10 (Without Skill):** Expected `HttpStatusCode` is checked in assertions (`response.StatusCode.Should().Be(...)`) rather than specified as a parameter to the request method.
- **G11 (Without Skill):** Uses `new AppointmentBuilder().WithId(...).WithTitle(...)` with inline values instead of `AppointmentBuilder.Random.Build()`.
- **G12 (Natural):** `Appointment_GetAll` uses `response.Should().BeEmpty()` for empty collection assertion, which is a raw FluentAssertions call not permitted by the guardrail (only `.BeEquivalentTo()` is allowed).
- **G12 (With Skill):** Same violation as natural — `response.Should().BeEmpty()` used in `Appointment_GetAll` empty collection test.
- **G12 (Without Skill):** Extensive use of raw FluentAssertions throughout: `.StatusCode.Should().Be()`, `.Should().NotBeNull()`, `.Id.Should().Be()`, `.Should().HaveCount()`, `.Should().Contain()`, `.Should().BeEmpty()`. No validation extension methods used.
- **G13 (Without Skill):** Test data is created inline within each test method using `fakeRepo!.Add(...)` instead of pre-populated via `Fake.Given()` in class-level fields.
- **G14 (Without Skill):** No NSubstitute `Received()` or `DidNotReceive()` calls; only response content is verified.
- **G15 (Without Skill):** Auth tests (`Unauthorized`) appear before the happy path in both test classes.
- **G18 (Without Skill):** No error handling test scenarios (e.g., repository throwing exceptions returning InternalServerError) are included.
- **G19 (Without Skill):** Missing invalid ID format test scenario for GetById; only includes unknown ID (NotFound) and empty collection.
- **G20 (Without Skill):** Missing required using statements: `NSubstitute`, `NSubstitute.ExceptionExtensions`, `NSubstitute.ReturnsExtensions`, `Xunit.Abstractions`, `Microsoft.AspNetCore.Mvc`. Uses `Microsoft.AspNetCore.Mvc.Testing` and `Xunit` instead.
- **G21 (Without Skill):** NSubstitute is not used at all; no `.Substitute` property access, no `Arg.Is/Any` matchers, no `.Returns()/.Throws()` setup.
- **G23 (Without Skill):** Uses manual `DefaultRequestHeaders.Authorization` and a custom `CreateAuthenticatedClient()` helper instead of `RequestHelper.AuthorizeHttpClient()` and `RemoveAuthorization()`.

## Summary

- **Total guardrails evaluated:** 22 (G17 and G24 not applicable)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 21/22 (95.5%)
- **With-skill pass rate:** 21/22 (95.5%)
- **Without-skill pass rate:** 3/22 (13.6%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G9, G10, G11, G13, G14, G15, G18, G19, G20, G21, G23
- **Guardrails violated despite skill:** G12
- **Guardrails followed without skill:** G8, G16, G22
- **Natural vs with-skill alignment:** 100% (22/22 guardrails agree)

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and produced output that complied with 21 of 22 applicable guardrails (95.5%), perfectly aligned with the with-skill output. Without the skill, only 3 of 22 guardrails were followed (13.6%), demonstrating the skill's dominant impact on enforcing the project's conventions for test structure, naming, infrastructure usage, and comprehensive scenario coverage. The sole guardrail violated across both skill-informed outputs (G12 — use of `response.Should().BeEmpty()` instead of a validation extension method) represents a minor gap in the skill's instructions around asserting empty collections.

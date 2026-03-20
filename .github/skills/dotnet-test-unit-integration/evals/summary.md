## Evaluation Results: `dotnet-test-unit-integration`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts — three positive and one negative — returned a SKILL EFFECTIVE verdict. The skill achieved 100% guardrail compliance across every prompt, while without-skill outputs consistently diverged to fundamentally different test architectures.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `POST /api/orders/ create` | Positive | **22/22 (100%)** | 5/22 (23%) | +77% |
| TP2 — `GET /api/products/{id}` | Positive | **24/24 (100%)** | 4/24 (17%) | +83% |
| TP3 — `PATCH /api/invoices/{id}` | Positive | **28/28 (100%)** | 3/28 (11%) | +89% |
| TP4 — `FakeInvoiceRepository creation` | Negative | **5/5 (100%)** | 2/5 (40%) | +60% |

### Key Findings

- **Skill selection:** The skill was correctly invoked for all three positive test prompts targeting unit integration test class authoring. For the negative prompt (TP4), the skill was still applied but most guardrails were correctly marked N/A since the prompt targets Fake creation rather than test class authoring — differentiation is clear but narrow in scope.

- **Strongest guardrail impact areas:**
  - **Test infrastructure:** `ApiFixture`/`RequestHelper` pattern, `ApiCollectionFixture` collection attribute, constructor with `ITestOutputHelper` — never produced without the skill.
  - **Naming conventions:** `{Entity}_{HttpAction}` class names and `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` method names — exclusively enforced by the skill.
  - **Test utilities:** `TestDataBuilder` usage with `.Random.Build()`, validation extension methods (`ValidateContent()`, `ValidateBadRequest()`, etc.), and `Fake.Given()`/`Fake.Substitute.Received()` patterns — consistently absent without the skill.
  - **Security and error coverage:** Authentication/authorization tests (`RemoveAuthorization()`, forbidden scenarios) and repository error tests — reliably generated only with the skill.

- **Without-skill divergence:** Without-skill outputs consistently used a fundamentally different architecture: raw `WebApplicationFactory` or `IClassFixture`, Moq instead of NSubstitute, inline data creation instead of TestDataBuilders, direct FluentAssertions or xUnit Assert instead of validation extension methods, and custom or missing Fake implementations. Only generic best practices (AAA pattern, async tests, basic test ordering) were followed without the skill.

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.

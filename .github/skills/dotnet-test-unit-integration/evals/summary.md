## Evaluation Results: `dotnet-test-unit-integration`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts returned a verdict of SKILL EFFECTIVE. The skill consistently enforces the ports-and-adapters unit integration test patterns with high compliance (88–94.7%) when applied, compared to 12–18% without the skill. The negative test prompt was also correctly handled, with the skill not being selected in favor of the more appropriate `dotnet-test-integration`.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `POST /api/appointments/ endpoint tests` | `dotnet-test-unit-integration` | `dotnet-test-unit-integration` | ✅ Correct |
| TP2 — `GET /api/products/{id} endpoint tests` | `dotnet-test-unit-integration` | `dotnet-test-unit-integration` | ✅ Correct |
| TP3 — `DELETE employee scaffold tests` | `dotnet-test-unit-integration` | `dotnet-test-unit-integration` | ✅ Correct |
| TP4 — `PostgreSQL repository adapter Testcontainers tests` | NOT `dotnet-test-unit-integration` | `dotnet-test-integration` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `POST /api/appointments/ endpoint tests` | 15/17 (88%) | **15/17 (88%)** | 3/17 (18%) | +70% |
| TP2 — `GET /api/products/{id} endpoint tests` | 15/17 (88%) | **15/17 (88%)** | 2/17 (12%) | +76% |
| TP3 — `DELETE employee scaffold tests` | 18/19 (94.7%) | **18/19 (94.7%)** | 3/18 (16.7%) | +78% |
| TP4 — `PostgreSQL repository adapter Testcontainers tests` | 0/0 (N/A) | **15/17 (88.2%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill was correctly triggered for all three positive prompts covering POST, GET, and DELETE endpoints, and correctly NOT triggered for the negative prompt requesting Testcontainers-based repository adapter tests. The runner clearly distinguished between in-memory API testing (`dotnet-test-unit-integration`) and real infrastructure testing (`dotnet-test-integration`).

- **Natural vs with-skill alignment:** Natural and with-skill outputs achieved identical guardrail compliance across all three positive test prompts (100% alignment for TP1, TP2, and TP3). This indicates that when the skill is naturally selected, it produces the same quality of output as when explicitly forced.

- **Strongest guardrail impact areas:**
  - Class/method naming conventions (G2, G4) — consistently enforced by skill, never followed without it
  - Constructor pattern with ApiFixture, ITestOutputHelper, Fake initialization (G5, G6) — without skill, outputs use WebApplicationFactory directly
  - RequestHelper usage for HTTP calls (G8) — without skill, outputs use raw HttpClient calls
  - Validation extension methods and FluentAssertions prohibition (G10, G11) — without skill, inline assertions are used throughout
  - TestDataBuilder `.Random.With(...).Build()` pattern (G13) — without skill, test data is constructed manually with hardcoded values
  - Namespace and file structure conventions (G1, G19) — without skill, standard .NET test project naming is used instead

- **Without-skill divergence:** Without the skill, outputs consistently default to generic xUnit patterns: `WebApplicationFactory<Program>` instead of `ApiFixture`, raw `HttpClient` calls instead of `RequestHelper`, Moq or raw NSubstitute instead of Fake wrappers with `.Initialise()`, inline FluentAssertions/Assert instead of validation extensions, manually constructed test objects instead of TestDataBuilders, and standard naming conventions instead of the domain-specific `{Entity}_{HttpAction}` patterns. The only guardrails consistently followed without the skill were the AAA pattern (G9) and, in some cases, scenario coverage (G15) and test ordering (G17).

Detailed per-test-prompt results including full guardrail assessments and generated outputs are available in the `conclusion-tp{n}.md` files.

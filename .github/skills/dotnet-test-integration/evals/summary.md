## Evaluation Results: `dotnet-test-integration`

**Overall verdict: SKILL EFFECTIVE**

The skill achieved a 100% guardrail pass rate across all four test prompts (both positive and negative cases), while without-skill outputs averaged only 14% compliance. The skill comprehensively enforces the project's ports-and-adapters integration test architecture, including AppFixture usage, DI-based resolution, TestDataBuilder patterns, and proper naming/structural conventions.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `ProductRepository CRUD + unique constraint` | Positive | **29/29 (100%)** | 3/29 (10%) | +90% |
| TP2 — `OrderItemRepository with FK dependency` | Positive | **33/33 (100%)** | 4/33 (12%) | +88% |
| TP3 — `GitHubUserService with WireMock` | Positive | **17/17 (100%)** | 4/17 (24%) | +76% |
| TP4 — `HTTP endpoint test (negative case)` | Negative | **22/22 (100%)** | 2/20 (10%) | +90% |

### Key Findings

- **Skill selection:** The skill was correctly applied across all three positive cases (database repository tests, FK-dependent repository tests, external service client tests) and also correctly reinterpreted the negative case (HTTP endpoint test) into an adapter-level integration test, demonstrating strong scope enforcement.

- **Strongest guardrail impact areas:**
  - **AppFixture & DI resolution pattern:** All outputs used `IClassFixture<AppFixture>`, `fixture.Initialize{Entity}Repository()`, and `fixture.Given{Entity}()` — none of which appeared in without-skill outputs.
  - **Naming conventions:** Class names (`{Entity}Repository`, not `{Entity}RepositoryTests`), method naming (`{RepositoryMethod}_{Scenario}_{ExpectedOutcome}`), and namespace placement (`Database/` or `Services/` folders) were consistently enforced.
  - **Test data patterns:** `EntityBuilder.Random.Build()`, `.With(x => x.Property = value)`, and proper FK seeding via `fixture.Given{ParentEntity}()` were unique to with-skill outputs.
  - **Verification patterns:** `SaveChanges()` followed by `Get()` for persistence verification, `ContainEquivalentOf` for GetAll, `Assert.Throws<DbUpdateException>` for unique constraints, and WireMock no-setup for failure cases were all skill-exclusive.
  - **Prohibited pattern enforcement:** No with-skill output used `// Arrange/Act/Assert` comments, direct repository construction, database cleanup between tests, raw `DbContext` assertions, or direct `WireMockServer` instantiation.

- **Without-skill divergence:** All without-skill outputs used fundamentally different architectures — direct infrastructure management via `IAsyncLifetime`, manual container/WireMock lifecycle, direct SUT construction with `new`, async test methods for database tests, `DbContext`-based assertions, and ad-hoc factory methods instead of TestDataBuilders. The only guardrails consistently satisfied without the skill were generic xUnit/FluentAssertions conventions (`[Fact]`, FluentAssertions, `.BeNull()` for unknown IDs).

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.

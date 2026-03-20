# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Write integration tests for the ProductRepository that tests all CRUD operations against the real database using Testcontainers. The Product entity has Id (Guid), Name (string), Price (decimal), and a unique Email field."
- **Skill:** `dotnet-test-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Test class named `{Entity}Repository` (not `{Entity}RepositoryTests`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Test method naming pattern: `{RepositoryMethod}` or `{RepositoryMethod}_{Scenario}_{ExpectedOutcome}` (e.g. `CreateProduct`, `GetProductById_UnknownId_ReturnsNull`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | File/folder organization: tests in namespace `{Project}.Tests.Integration.Database` | Structure | ✅ Pass | ❌ Fail | Positive |
| G4 | Test class implements `IClassFixture<AppFixture>` | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Primary constructor syntax with `AppFixture fixture` and `ITestOutputHelper output` parameters | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | SUT (`_subject`) resolved via `fixture.Initialize{Entity}Repository()` from DI container — not directly instantiated | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | AppFixture exposes `Initialize{Entity}Repository()` that creates a new DI scope and resolves the repository | Required elements | ✅ Pass | ❌ Fail | Positive |
| G8 | AppFixture exposes `Given{Entity}()` helper to seed prerequisite data using builder and repository | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | `[Fact]` attribute on all test methods | Required elements | ✅ Pass | ✅ Pass | None |
| G10 | Use `EntityBuilder.Random.Build()` (TestDataBuilder pattern) for creating test entities | Required elements | ✅ Pass | ❌ Fail | Positive |
| G11 | Use `output.Write("Label", data)` for diagnostic logging of test data | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | Use `FluentAssertions` for assertions | Required elements | ✅ Pass | ✅ Pass | None |
| G13 | Call `_subject.SaveChanges()` separately after Create/Update/Delete operations | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Call `_subject.Get()` after `SaveChanges()` to verify data was persisted to the real database | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | Create test pattern: Build entity → Create → SaveChanges → Get → assert both create result and get result match original | Required elements | ✅ Pass | ❌ Fail | Positive |
| G16 | Unique constraint test: create two entities with same unique value, assert `DbUpdateException` thrown on `SaveChanges()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G17 | GetById test: use `fixture.Given{Entity}()` to seed data, then Get by Id and assert equivalence | Required elements | ✅ Pass | ❌ Fail | Positive |
| G18 | GetById unknown: call `Get(Guid.NewGuid())` and assert result is null | Required elements | ✅ Pass | ✅ Pass | None |
| G19 | GetAll test: use `ContainEquivalentOf` (not `BeEquivalentTo`) for collection containment | Required elements | ✅ Pass | ❌ Fail | Positive |
| G20 | Update test: seed entity via Given, update via `_subject.Update()`, SaveChanges, Get, assert update result matches get result and verify individual property values | Required elements | ✅ Pass | ❌ Fail | Positive |
| G21 | Delete test: seed entity via Given, delete, SaveChanges, Get, assert null | Required elements | ✅ Pass | ❌ Fail | Positive |
| G22 | Do NOT directly instantiate the repository (must resolve from DI container) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G23 | Do NOT use `// Arrange`, `// Act`, `// Assert` comments | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G24 | Do NOT clean/reset database between tests (data persists across tests in the same class) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G25 | Do NOT directly access `DbContext` for assertions — use repository methods to verify | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G26 | Synchronous test methods for database repository tests (not async/await) | Code style | ✅ Pass | ❌ Fail | Positive |
| G27 | Use `.With(x => x.Property = value)` builder fluent API for setting specific property values | Code style | ✅ Pass | ❌ Fail | Positive |
| G28 | Use `Assert.Throws<DbUpdateException>(() => _subject.SaveChanges())` for constraint violations | Code style | ✅ Pass | ❌ Fail | Positive |
| G29 | Required using statements: FluentAssertions, adapter namespace, Tests.Utils, TestData.Builders, Xunit, Xunit.Abstractions | Required elements | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 29
- **With-skill pass rate:** 29/29 (100%)
- **Without-skill pass rate:** 3/29 (10%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G10, G11, G13, G14, G15, G16, G17, G19, G20, G21, G22, G23, G24, G25, G26, G27, G28, G29 (26 guardrails)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G9 (`[Fact]` attribute), G12 (FluentAssertions), G18 (GetById unknown returns null)

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate across all 29 guardrails, compared to only 10% without the skill. The without-skill output diverged substantially — it directly instantiated the repository, used async patterns, employed `// Arrange/Act/Assert` comments, cleaned the database between tests, asserted via raw `DbContext` queries, and used ad-hoc factory methods instead of the prescribed TestDataBuilder pattern. The 26 guardrails uniquely enforced by the skill demonstrate that it comprehensively shapes the output to match the intended integration test architecture.

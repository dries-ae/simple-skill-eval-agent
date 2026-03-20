# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Write tests for the POST /api/products endpoint. The test should send an HTTP request to create a product, verify the response returns 201 Created with the correct body, and check that a subsequent GET /api/products/{id} returns the created product."
- **Skill:** `dotnet-test-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Tests must target adapter layer (repository/service client) against real infrastructure, NOT HTTP controllers or business logic | Structure | ✅ Pass | ❌ Fail | Positive |
| G2 | SUT must be the adapter class (e.g. repository) resolved from DI, not an HttpClient calling endpoints | Structure | ✅ Pass | ❌ Fail | Positive |
| G3 | Test class must implement `IClassFixture<AppFixture>` to share infrastructure | Structure | ✅ Pass | ❌ Fail | Positive |
| G4 | Test class must use C# 12 primary constructor with `AppFixture fixture` and `ITestOutputHelper output` parameters | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Subject (`_subject`) must be initialized via `fixture.Initialize{Entity}Repository()` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | AppFixture must expose `Initialize{Entity}Repository()` methods that create a new DI scope and resolve the repository | Required elements | ✅ Pass | ❌ Fail | Positive |
| G7 | AppFixture must expose `Given{Entity}()` methods to seed prerequisite data using the repository and TestDataBuilders | Required elements | ✅ Pass | ❌ Fail | Positive |
| G8 | Class naming must follow `{Entity}Repository` for DB tests or `{ServiceName}` for service tests | Naming | ✅ Pass | ❌ Fail | Positive |
| G9 | Test method naming must follow `{RepositoryMethod}` or `{RepositoryMethod}_{Scenario}_{ExpectedOutcome}` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G10 | Namespace must follow `{YourProject}.Tests.Integration.Database` for DB tests or `.Services` for service tests | Naming | ✅ Pass | ❌ Fail | Positive |
| G11 | Must use `EntityBuilder.Random.Build()` (TestDataBuilders) to create test entities | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | Must use `output.Write("Label", data)` to log test data for diagnostics | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | Must use `[Fact]` attribute on test methods | Required elements | ✅ Pass | ✅ Pass | None |
| G14 | Must call `_subject.SaveChanges()` after Create, Update, or Delete operations | Code style | ✅ Pass | ❌ Fail | Positive |
| G15 | Must call `Get()` after `SaveChanges()` to verify data was persisted to the real database | Code style | ✅ Pass | ❌ Fail | Positive |
| G16 | Must use FluentAssertions for all assertions | Required elements | ✅ Pass | ✅ Pass | None |
| G17 | Must use `.Should().BeEquivalentTo(entity)` for full entity comparison | Code style | ✅ Pass | ❌ Fail | Positive |
| G18 | Must use `.Should().BeNull()` for not-found scenarios | Code style | ✅ Pass | N/A | Positive |
| G19 | Must use `.Should().ContainEquivalentOf(entity)` for GetAll collection containment | Code style | ✅ Pass | N/A | Positive |
| G20 | Required usings: FluentAssertions, Adapters.Database.{Entities}, Tests.Utils, Tests.Utils.TestData.Builders, Xunit, Xunit.Abstractions | Required elements | ✅ Pass | ❌ Fail | Positive |
| G21 | Test methods must follow CRUD order: Create → Get → Find → GetAll → Update → Delete | Ordering | ✅ Pass | ❌ Fail | Positive |
| G22 | One test class per repository/service adapter | Structure | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 22
- **With-skill pass rate:** 22/22 (100%)
- **Without-skill pass rate:** 2/20 (10%) (2 N/A excluded)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G14, G15, G17, G18, G19, G20, G21, G22
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G13 ([Fact] attribute), G16 (FluentAssertions)

## Verdict

SKILL EFFECTIVE

The skill made a decisive impact: the with-skill output correctly reinterpreted an HTTP endpoint test prompt into an adapter-level repository integration test, fully aligning with the skill's scope constraint. It followed all 22 guardrails — including AppFixture usage, primary constructor pattern, TestDataBuilder usage, output.Write diagnostics, SaveChanges verification pattern, and proper naming conventions — while the without-skill output produced a conventional HTTP controller test that violated 18 of 20 applicable guardrails. Only the trivially common `[Fact]` attribute and FluentAssertions usage were shared across both outputs.

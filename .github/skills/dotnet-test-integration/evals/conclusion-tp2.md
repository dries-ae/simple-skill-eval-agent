# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create integration tests for the OrderItemRepository. OrderItem has a foreign key OrderId referencing the Order entity. I need tests for Create, GetById, Find by OrderId, GetAll, Update, and Delete against the Testcontainer database."
- **Skill:** `dotnet-test-integration`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class name follows `{Entity}Repository` pattern (no `Tests` suffix) | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Test method naming follows `{RepositoryMethod}` or `{RepositoryMethod}_{Scenario}_{ExpectedOutcome}` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Namespace follows `{YourProject}.Tests.Integration.Database` for DB repository tests | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | SUT field named `_subject` (not `_sut` or other) | Naming | ✅ Pass | ❌ Fail | Positive |
| G5 | Test class implements `IClassFixture<AppFixture>` to share infrastructure | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Uses C# 12 primary constructor with `AppFixture fixture` and `ITestOutputHelper output` | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Repository resolved via `fixture.Initialize{Entity}Repository()` (not constructed directly) | Structure | ✅ Pass | ❌ Fail | Positive |
| G8 | All test methods use `[Fact]` attribute | Structure | ✅ Pass | ✅ Pass | None |
| G9 | Uses `EntityBuilder.Random.Build()` (TestDataBuilders) for creating entities | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | Uses `fixture.Given{Entity}()` for seeding prerequisite/parent data | Required elements | ✅ Pass | ❌ Fail | Positive |
| G11 | Uses `.With(x => x.Property = value)` to set foreign key values | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | Uses `output.Write("Label", data)` for diagnostic logging of test data | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | Calls `_subject.SaveChanges()` after Create, Update, Delete operations | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Calls `Get()` after `SaveChanges()` to verify data was persisted | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | Uses `FluentAssertions` for all assertions | Required elements | ✅ Pass | ✅ Pass | None |
| G16 | Uses `.Should().BeEquivalentTo()` for full entity comparison | Required elements | ✅ Pass | ❌ Fail | Positive |
| G17 | Uses `.Should().BeNull()` for not-found scenarios | Required elements | ✅ Pass | ✅ Pass | None |
| G18 | Uses `.Should().ContainEquivalentOf()` for GetAll (collection containment) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G19 | Includes required using statements (FluentAssertions, adapter namespace, Tests.Utils, TestData.Builders, Xunit, Xunit.Abstractions) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G20 | Database repository tests placed in `Database/` folder (reflected in namespace) | Structure | ✅ Pass | ❌ Fail | Positive |
| G21 | Tests do not manage container/infrastructure lifecycle (AppFixture manages all) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G22 | Test class does not implement `IAsyncLifetime` (only AppFixture does) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G23 | Repository is not constructed directly (resolved from DI via fixture) | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G24 | Create test follows pattern: Build → Create → SaveChanges → Get → Assert both results | Code style | ✅ Pass | ❌ Fail | Positive |
| G25 | Create with FK follows pattern: Given{Parent} → Build with .With(FK) → Create → SaveChanges → Get → Assert | Code style | ✅ Pass | ❌ Fail | Positive |
| G26 | GetById test uses `fixture.Given{Entity}()` to seed, then Get → Assert BeEquivalentTo | Code style | ✅ Pass | ❌ Fail | Positive |
| G27 | GetById unknown test: Get with `Guid.NewGuid()` → Assert BeNull | Code style | ✅ Pass | ✅ Pass | None |
| G28 | Filter test: seeds multiple entities, filters by property, asserts filtered results | Code style | ✅ Pass | ❌ Fail | Positive |
| G29 | GetAll test uses `ContainEquivalentOf` (not exact count or `BeEquivalentTo`) | Code style | ✅ Pass | ❌ Fail | Positive |
| G30 | Update test: Seed → Update via lambda → SaveChanges → Get → Assert equivalence and individual properties | Code style | ✅ Pass | ❌ Fail | Positive |
| G31 | Delete test: Seed → Delete → SaveChanges → Get → Assert BeNull | Code style | ✅ Pass | ❌ Fail | Positive |
| G32 | Database repository tests are synchronous (void return, no async/await) | Code style | ✅ Pass | ❌ Fail | Positive |
| G33 | Test methods ordered following CRUD order: Create → Get → Find → GetAll → Update → Delete | Ordering | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 33
- **With-skill pass rate:** 33/33 (100%)
- **Without-skill pass rate:** 4/33 (12%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G9, G10, G11, G12, G13, G14, G16, G18, G19, G20, G21, G22, G23, G24, G25, G26, G28, G29, G30, G31, G32, G33
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G8, G15, G17, G27

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate across all 33 guardrails, compared to only 12% without the skill. The without-skill output used an entirely different architecture — managing its own Testcontainer lifecycle via `IAsyncLifetime`, constructing the repository directly, using async methods, manual entity creation, and verifying via raw `DbContext` queries instead of the prescribed AppFixture/DI-based patterns. The 4 guardrails that passed without the skill (using `[Fact]`, FluentAssertions, `.BeNull()`, and testing unknown ID) are generic xUnit/FluentAssertions conventions rather than skill-specific patterns, confirming the skill is the sole driver of compliance with its domain-specific guardrails.

# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Add a builder for Employee. We don't have an EmployeeFactory yet."
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** `dotnet-test-utils-testdata-builders` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "Add a builder for Employee," which directly maps to the builder skill's domain. The natural run correctly identified this as the entry point, noting that the mention of a missing factory is a dependency concern handled within the builder skill's instructions rather than a reason to select the factory skill instead.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow the convention `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Domain entity builders must be named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | N/A | N/A | N/A | N/A |
| G5 | All builder classes must be static classes with static properties and methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Every builder must include a `From()` method for creating builders from existing instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Every builder must provide at minimum `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builder `From()` methods must accept a domain entity (not the DTO) and map properties manually | Structure | N/A | N/A | N/A | N/A |
| G11 | Complex DTO builders may accept multiple parameters using `params` for related entities | Structure | N/A | N/A | N/A | N/A |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class for fluent configuration | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy in the constructor | Code style | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method that returns `this` for fluent chaining | Code style | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G15 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Code style | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G16 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-testutils-testdata-factories` skill | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Builders must follow consistent APIs — same structure and naming patterns across all builders | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builders must use proper using statements referencing Core domain and Factories namespaces | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G13 (Natural):** The output references `TestDataBuilder<T>` but does not scaffold the class itself. The `TestDataBuilder<T>` constructor with Newtonsoft.Json deep copy is not shown, despite the prompt's minimal context suggesting the base class may not exist yet.
- **G13 (With Skill):** Same as natural — the `TestDataBuilder<T>` class is used but never scaffolded. No JSON serialization deep copy implementation is provided.
- **G13 (Without Skill):** No `TestDataBuilder<T>` class exists at all. The output uses a conventional instance-based builder pattern with no generic base class.
- **G14 (Natural):** The `TestDataBuilder<T>` class is not scaffolded, so the `With(Action<T>)` method is not shown.
- **G14 (With Skill):** Same — `TestDataBuilder<T>` is referenced but not generated; no `With(Action<T>)` method provided.
- **G14 (Without Skill):** The output uses individual `With*()` methods per property on the instance builder itself, not a generic `With(Action<T>)` on `TestDataBuilder<T>`.
- **G15 (Natural):** The `TestDataBuilder<T>` class is not scaffolded, so its `Build()` method is not shown.
- **G15 (With Skill):** Same — `Build()` is not provided on the `TestDataBuilder<T>` base class because it is not generated.
- **G15 (Without Skill):** A `Build()` method exists but on the instance `EmployeeBuilder` class, not on a generic `TestDataBuilder<T>` base class.

## Summary

- **Total guardrails evaluated:** 15 (3 N/A: G4, G10, G11)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 12/15 (80%)
- **With-skill pass rate:** 12/15 (80%)
- **Without-skill pass rate:** 1/15 (7%)
- **Guardrails uniquely enforced by skill:** G1, G2, G5, G6, G7, G8, G9, G12, G16, G17, G18
- **Guardrails violated despite skill:** G13, G14, G15
- **Guardrails followed without skill:** G3
- **Natural vs with-skill alignment:** 100%

## Verdict

SKILL EFFECTIVE

The skill was correctly triggered in the natural run and enforced 11 out of 15 applicable guardrails that would have been violated without it — the without-skill output produced a conventional instance-based builder with none of the required architecture (static class, factory delegation, presets, `From()` method, `TestDataBuilder<T>` usage). The only consistent failures (G13–G15) relate to scaffolding the `TestDataBuilder<T>` base class itself, which neither the natural nor with-skill outputs generated despite the prompt's minimal context suggesting it may not exist. This indicates the skill instructions may need strengthening around detecting and generating the base infrastructure class.

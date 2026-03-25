# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system (namespace HealthScheduler) and I already have an AppointmentFactory with Default and Random presets. How would I set up a builder for the Appointment entity along with an AppointmentDetailsDtoBuilder that aggregates data from an Appointment and multiple Patient objects?"
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** `dotnet-test-utils-testdata-builders`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks about setting up a "builder" for a domain entity and a DTO builder that aggregates data from multiple sources. The mention of an existing `AppointmentFactory` with `Default` and `Random` presets further aligns with the factory-delegation pattern central to the skill. The runner correctly identified this as a TestDataBuilder task rather than a factory, test, or handler task.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Domain entity builders must be named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | All builder classes must be static classes with static properties and methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Every builder must include a `From()` method for creating builders from existing instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Every builder must provide at minimum `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builder `From()` methods must accept a domain entity (not the DTO) and map properties manually | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Complex DTO builders may accept multiple parameters using `params` for related entities | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class for fluent configuration | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy in the constructor | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method that returns `this` for fluent chaining | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-testutils-testdata-factories` skill | Ordering | N/A | N/A | N/A | N/A |
| G17 | Builders must follow consistent APIs — same structure and naming patterns across all builders | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builders must use proper using statements referencing Core domain and Factories namespaces | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1 (Without Skill):** Builder classes are placed in a `HealthScheduler.Tests.Builders` namespace, implying a `Builders` folder directly under the test project rather than the required `TestData/Builders` folder within the Test Utils project.
- **G2 (Without Skill):** Namespace is `HealthScheduler.Tests.Builders` instead of the required `HealthScheduler.Tests.Utils.TestData.Builders`.
- **G5 (Without Skill):** Both `AppointmentBuilder` and `AppointmentDetailsDtoBuilder` are non-static instance classes with instance methods and fields, instead of static classes with static properties and methods.
- **G6 (Without Skill):** `Default()` is a static method returning `AppointmentBuilder` (the builder's own type), not `TestDataBuilder<Appointment>`.
- **G7 (Without Skill):** Builders use hardcoded default values in private fields instead of delegating to `AppointmentFactory` for base instance creation.
- **G8 (Without Skill):** Neither builder includes a `From()` method. The domain builder has no way to create a builder from an existing entity; the DTO builder uses `WithAppointment()` and `WithPatient()` methods instead.
- **G9 (Without Skill):** `AppointmentBuilder` has only a `Default()` method (not a property), and no `Random` preset. `AppointmentDetailsDtoBuilder` has only `Default()` with no `Random`.
- **G10 (Without Skill):** The DTO builder does not have a `From()` method that accepts a domain entity. Instead, it uses `WithAppointment()` and `WithPatient()` instance methods to compose data.
- **G11 (Without Skill):** The DTO builder does not use `params` for related entities. Instead, patients are added individually via `WithPatient(Patient)` or as a collection via `WithPatients(IEnumerable<Patient>)`.
- **G12 (Without Skill):** No `TestDataBuilder<T>` base class is defined or used. Each builder is a standalone instance class with property-specific `With*` methods.
- **G13 (Without Skill):** No `TestDataBuilder<T>` class exists; no JSON serialization deep copy is implemented.
- **G14 (Without Skill):** No generic `With(Action<T>)` method exists. Instead, individual `With*` methods set specific properties.
- **G15 (Without Skill):** While a `Build()` method exists on each builder, it is not on a `TestDataBuilder<T>` base class — it's on each concrete builder directly.
- **G17 (Without Skill):** The two builders follow inconsistent patterns: the domain builder uses individual property-setter `With*` methods, while the DTO builder uses entity-setter `With*` methods and an `Action<AppointmentBuilder>` callback overload. Neither follows the expected static-class-with-presets pattern.
- **G18 (Without Skill):** Using statements reference only `HealthScheduler` (the root namespace). There are no references to `Core` domain namespaces (e.g., `HealthScheduler.Core.Appointments`) or Factories namespaces (e.g., `HealthScheduler.Tests.Utils.TestData.Factories`).

## Summary

- **Total guardrails evaluated:** 17 (G16 excluded as N/A)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 17/17 (100%)
- **With-skill pass rate:** 17/17 (100%)
- **Without-skill pass rate:** 2/17 (11.8%)
- **Guardrails uniquely enforced by skill:** G1, G2, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G17, G18
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G4
- **Natural vs with-skill alignment:** 100%

## Verdict

SKILL EFFECTIVE

The skill was correctly triggered in the natural run based on explicit "builder" terminology and the factory-delegation context in the prompt. Both the natural and with-skill outputs achieved 100% guardrail compliance, while the without-skill output passed only 2 of 17 guardrails (basic naming conventions). The skill enforces 15 guardrails that the model does not follow on its own — covering the static class pattern, `TestDataBuilder<T>` base class with JSON deep copy, factory delegation, `From()` methods, `params` usage, namespace conventions, and consistent API structure.

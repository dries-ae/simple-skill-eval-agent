# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Generate a factory class for the `Appointment` entity in the test utils project. The entity has Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Notes (string), IsCancelled (bool), and Tags (List<string>). I need a Default, an Admin variant for doctor appointments, and a Random property."
- **Skill:** `dotnet-test-utils-testdata-factories`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class naming: `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | None |
| G2 | Namespace: `TodoApi.Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | `using Bogus;` import required | Required elements | ✅ Pass | ✅ Pass | None |
| G4 | Using statement for domain entity namespace (e.g., `using TodoApi.Core.[Entity];`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G5 | Class must be `public static` | Structure | ✅ Pass | ✅ Pass | None |
| G6 | Generator field: `private static readonly Faker<T>` with named field `Generator` | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Generator: `.RuleFor()` for EVERY property of the entity | Required elements | ✅ Pass | ❌ Fail | Positive |
| G8 | Generator DateTime: DateTimeKind.Utc reconstruction pattern (extract components, reconstruct with UTC kind) | Code style | ✅ Pass | ❌ Fail | Positive |
| G9 | Generator Guids: use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ❌ Fail | Positive |
| G10 | Generator strings: contextually appropriate Bogus methods (e.g., `faker.Lorem.Paragraph()` for long text) | Code style | ✅ Pass | ✅ Pass | None |
| G11 | Default property: static, deterministic, hardcoded values for all properties | Structure | ✅ Pass | ✅ Pass | None |
| G12 | Default Guids: `new Guid("...")` with recognizable hex patterns (e.g., `"55555555-eeee-eeee-eeee-555555555555"`) | Code style | ✅ Pass | ❌ Fail | Positive |
| G13 | Default strings: descriptive placeholders following `"Default [PropertyName]"` pattern | Code style | ✅ Pass | ❌ Fail | Positive |
| G14 | Default DateTime: `new DateTime()` for zero/default values or specific dates as needed | Code style | ✅ Pass | ✅ Pass | None |
| G15 | Default collections: empty `[]` unless specific data is needed | Code style | ✅ Pass | ❌ Fail | Positive |
| G16 | Additional named properties for common test scenarios (e.g., Admin) | Structure | ✅ Pass | ✅ Pass | None |
| G17 | Random property: returns shared `Generator.Generate()` (not inline Faker) | Structure | ✅ Pass | ❌ Fail | Positive |
| G18 | Ordering: Generator field at top, then Default, then named properties, then Random last | Ordering | ✅ Pass | ✅ Pass | None |
| G19 | Related entity foreign keys in Default: reference other factory defaults (e.g., `ProfileFactory.Default.Id`) | Code style | N/A | N/A | N/A |

## Summary

- **Total guardrails evaluated:** 18 (1 N/A excluded)
- **With-skill pass rate:** 18/18 (100%)
- **Without-skill pass rate:** 8/18 (44%)
- **Guardrails uniquely enforced by skill:** G2 (namespace), G4 (domain entity using), G6 (Faker\<T\> Generator field), G7 (RuleFor for every property), G8 (DateTime UTC pattern), G9 (Guid generation method), G12 (Default Guid format), G13 (Default string placeholders), G15 (Default empty collections), G17 (Random uses shared Generator)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1 (class naming), G3 (using Bogus), G5 (public static), G10 (contextual Bogus methods), G11 (deterministic Default), G14 (Default DateTime), G16 (named properties), G18 (element ordering)

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate versus 44% without it, uniquely enforcing 10 out of 18 guardrails. The without-skill output deviated significantly in structural patterns (inline Faker instead of shared Generator field, wrong Faker type, missing RuleFor configuration), naming conventions (wrong namespace, `Guid.Parse` instead of `new Guid`, non-standard string placeholders), and code style conventions (no UTC DateTime handling, non-empty default collections). The skill clearly drives compliance with the project's specific factory patterns and conventions.

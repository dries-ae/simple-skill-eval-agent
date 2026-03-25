# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a TestDataFactory for our `Patient` entity in the healthcare module. The Patient has these properties: `Guid Id`, `string FirstName`, `string LastName`, `string Email`, `DateTime DateOfBirth`, `string PhoneNumber`, `Guid DoctorId` (references the Doctor entity), and `bool IsActive`. We already have a `DoctorFactory` in place. I also need an `Inactive` preset for testing disabled patient scenarios."
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-factories`
- **Expected selection:** `dotnet-test-utils-testdata-factories`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "Create a TestDataFactory" for a domain entity, mentions an existing factory (`DoctorFactory`), and requests a named preset (`Inactive`). These concepts map directly to the `dotnet-test-utils-testdata-factories` skill, and the runner correctly distinguished this from the builder-pattern skill (`dotnet-test-utils-testdata-builders`).

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class named `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class declared `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | `private static readonly Faker<T> Generator` field | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | `public static [EntityName] Default` property with hardcoded values | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | `public static [EntityName] Random` returning `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Additional named static properties for test scenarios | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | `using Bogus;` and domain entity namespace | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `.RuleFor()` for every property of the entity | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Default GUIDs use hardcoded recognizable patterns | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Default references related entities via other factory defaults | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | DateTime in Generator sets `DateTimeKind.Utc` via extraction | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Descriptive placeholders; "test"/"foo" prohibited | Prohibited patterns | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G14 | Order: Generator → Default → named → Random | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Placed in `TestData/Factories` directory | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | One factory class per domain entity | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | GUIDs use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Default collections use empty arrays `[]` | Code style | N/A | N/A | N/A | N/A |
| G19 | Bogus methods contextually appropriate per property type | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2 (Without Skill):** Namespace is `Healthcare.Tests.TestData` instead of the required `[ProjectName].Tests.Utils.TestData.Factories` pattern.
- **G4 (Without Skill):** Field is named `_faker` instead of `Generator`, violating the prescribed naming convention.
- **G5 (Without Skill):** No `Default` property exists. The output uses a `Create()` method pattern instead of a deterministic static property with hardcoded values.
- **G6 (Without Skill):** No `Random` property exists. Random generation is handled through the `Create()` method, not a dedicated static property.
- **G7 (Without Skill):** The Inactive scenario is implemented as a `CreateInactive()` method with an `Action<Patient>` parameter instead of a static property `Inactive` returning a preset instance.
- **G8 (Without Skill):** `using Bogus;` is present but the domain entity namespace import (e.g., `using [ProjectName].Core.Healthcare;`) is missing.
- **G10 (Without Skill):** No `Default` property exists, so no hardcoded recognizable GUID patterns are present.
- **G11 (Without Skill):** No `Default` property exists, so `DoctorId` is never set via `DoctorFactory.Default.Id`. The `CreateWithDoctor` method takes a raw `Guid` parameter instead.
- **G12 (Without Skill):** DateTime generation uses `f.Date.Past(80, DateTime.Now.AddYears(-18))` without extracting components and reconstructing with `DateTimeKind.Utc`.
- **G13 (Natural):** The `Default` property uses `Email = "test@patient.com"` — the word "test" is explicitly listed as a prohibited non-descriptive value. Should use a descriptive placeholder like `"default.patient@example.com"`.
- **G13 (With Skill):** Same as natural — `Email = "test@patient.com"` uses the prohibited word "test".
- **G13 (Without Skill):** No `Default` property exists, so no descriptive placeholders are provided at all.
- **G14 (Without Skill):** The output has no Default/Random properties and instead uses `_faker → Create → CreateMany → CreateInactive → CreateWithDoctor`, completely diverging from the prescribed ordering.
- **G15 (Without Skill):** Namespace `Healthcare.Tests.TestData` does not indicate placement in a `TestData/Factories` directory.
- **G17 (Without Skill):** GUIDs are generated using `f.Random.Guid()` instead of the prescribed `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.
- **G19 (Without Skill):** Uses `f.Name.FirstName()`, `f.Name.LastName()`, and `f.Internet.Email()` instead of the prescribed `faker.Person.FirstName`, `faker.Person.LastName`, and `faker.Person.Email` APIs.

## Summary

- **Total guardrails evaluated:** 18 (G18 excluded as N/A — no collection properties on Patient)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 17/18 (94%)
- **With-skill pass rate:** 17/18 (94%)
- **Without-skill pass rate:** 4/18 (22%)
- **Guardrails uniquely enforced by skill:** G2, G4, G5, G6, G7, G8, G10, G11, G12, G14, G15, G17, G19
- **Guardrails violated despite skill:** G13
- **Guardrails followed without skill:** G1, G3, G9, G16
- **Natural vs with-skill alignment:** 100%

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run based on the explicit "TestDataFactory" terminology and domain context. Both the natural and with-skill outputs comply with 17 of 18 applicable guardrails (94%), while the without-skill output only passes 4 of 18 (22%), demonstrating that 13 guardrails are uniquely enforced by the skill. The single shared failure (G13 — use of "test@patient.com") indicates the skill instruction could be strengthened with an explicit example for email-type default values.

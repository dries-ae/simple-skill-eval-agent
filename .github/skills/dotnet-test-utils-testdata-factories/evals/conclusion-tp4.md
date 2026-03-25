# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedDate (DateTime), and CustomerId (Guid). It should support fluent `With` methods and a `Build()` method."
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Test case type:** Negative

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** NOT `dotnet-test-utils-testdata-factories` (negative)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "TestDataBuilder" with fluent `With` methods and a `Build()` method, which maps directly to the `dotnet-test-utils-testdata-builders` skill, not the factory skill. The runner correctly identified that the builder pattern (fluent interface, `With()` customization, `Build()` terminal method) is a different concern from the factory pattern (static `Default`/`Random` properties, Bogus-based `Generator`). The skill descriptions clearly differentiate the two: builders create configurable instances via fluent API, while factories provide preset instances via static properties.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must be declared as `public static` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Must contain a `private static readonly Faker<T> Generator` field | Structure | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G5 | Must have a `public static [EntityName] Default` property with hardcoded values | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Must have a `public static [EntityName] Random` property returning `Generator.Generate()` | Structure | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G7 | May include additional named static properties for common test scenarios | Structure | N/A | N/A | N/A | N/A |
| G8 | Must include `using Bogus;` and the domain entity namespace | Required elements | ✅ Pass | ❌ Fail | ❌ Fail | None |
| G9 | Generator must configure `.RuleFor()` for EVERY property | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Default GUIDs must use hardcoded, recognizable patterns | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Default properties referencing related entities must use other factory defaults | Code style | N/A | N/A | N/A | N/A |
| G12 | DateTime values in Generator must set `DateTimeKind.Utc` via reconstruction | Code style | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G13 | Default string values must use descriptive placeholders | Prohibited patterns | N/A | N/A | N/A | N/A |
| G14 | Generator first, then Default, then named properties, then Random last | Ordering | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G15 | All factories must be placed in `TestData/Factories` directory | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | One factory class per domain entity | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Generator RuleFor GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G18 | Default collections should use empty arrays `[]` | Code style | N/A | N/A | N/A | N/A |
| G19 | Bogus methods must be contextually appropriate for the property type | Code style | ✅ Pass | ❌ Fail | ❌ Fail | None |

### Guardrail Failure Details

- **G4 (Natural):** The natural output's `InvoiceFactory` has no separate `private static readonly Faker<Invoice> Generator` field. Instead, the Faker is constructed inline within the `Random` property getter using `new Faker<Invoice>()...Generate()`.
- **G4 (Without Skill):** No factory class produced; no Faker usage at all. The output is a pure builder pattern with private backing fields and fluent `With` methods.
- **G6 (Natural):** The `Random` property constructs a `new Faker<Invoice>()` inline and calls `.Generate()` on it directly, rather than referencing a stored `Generator` field via `Generator.Generate()`.
- **G6 (Without Skill):** No `Random` property exists. The output is a builder with no factory structure.
- **G8 (With Skill):** The output includes `using Bogus;` but omits the domain entity namespace import (e.g., `using ProjectName.Core.Invoices;`). The `Invoice` type is referenced without a corresponding `using` statement.
- **G8 (Without Skill):** No `using Bogus;` import. The output does not use Bogus at all.
- **G12 (Natural):** The inline Faker in the natural output's factory uses `f.Date.Past()` for `IssuedDate` without extracting date components and reconstructing with `DateTimeKind.Utc`.
- **G12 (Without Skill):** No Faker Generator exists. The builder uses `DateTime.UtcNow` as a default, which is UTC but not the required Generator reconstruction pattern.
- **G14 (Natural):** The natural output's factory places `Default` first, then `Random`. There is no separate `Generator` field, so the required ordering (Generator → Default → named → Random) cannot be followed.
- **G14 (Without Skill):** No factory structure to order. The output is a builder class with a different organizational pattern.
- **G17 (Natural):** The natural output's inline Faker uses `f.Random.Guid()` for GUID properties instead of the required `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.
- **G17 (Without Skill):** No Faker Generator exists; no RuleFor calls to evaluate.
- **G19 (With Skill):** The `Amount` property (a monetary value on an `Invoice`) uses `faker.Random.Decimal(1, 10000)` instead of the contextually appropriate `faker.Finance.Amount()`.
- **G19 (Without Skill):** No Bogus methods used at all.
- **G1 (Without Skill):** Class is named `InvoiceBuilder`, not `InvoiceFactory`.
- **G2 (Without Skill):** No namespace declared; does not follow the `[ProjectName].Tests.Utils.TestData.Factories` convention.
- **G3 (Without Skill):** Class is declared as `public class` (instantiable), not `public static`.
- **G5 (Without Skill):** No `Default` property. Default values are embedded as private field initializers in the builder constructor.
- **G9 (Without Skill):** No Faker Generator with `.RuleFor()` calls. The builder uses manual property assignment.
- **G10 (Without Skill):** Default GUIDs use `Guid.NewGuid()` (non-deterministic) rather than hardcoded recognizable patterns.
- **G15 (Without Skill):** No factory structure; no indication of placement in a `TestData/Factories` directory.
- **G16 (Without Skill):** No factory class exists at all.

## Summary

- **Total guardrails evaluated:** 15 (4 N/A: G7, G11, G13, G18)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 10/15 (66.7%)
- **With-skill pass rate:** 13/15 (86.7%)
- **Without-skill pass rate:** 0/15 (0.0%)
- **Guardrails uniquely enforced by skill:** G4, G6, G12, G14, G17
- **Guardrails violated despite skill:** G8, G19
- **Guardrails followed without skill:** none
- **Natural vs with-skill alignment:** 60.0% (9/15 guardrails agree)

## Verdict

SKILL EFFECTIVE

The skill selection was correct — the natural run correctly identified the prompt as a TestDataBuilder request and selected `dotnet-test-utils-testdata-builders` instead of `dotnet-test-utils-testdata-factories`, properly distinguishing between the builder and factory patterns. When the factory skill was forced (with-skill), it achieved 86.7% guardrail compliance, demonstrating that the skill instructions effectively guide factory code generation even when applied to a mismatched prompt. The natural output included an ancillary `InvoiceFactory` as a builder dependency but with lower factory guardrail compliance (66.7%), while the without-skill output correctly produced a pure builder with no factory code (0% factory guardrail compliance, which is expected behavior for this negative test case). The skill's differentiation from the builder skill is clear and effective.

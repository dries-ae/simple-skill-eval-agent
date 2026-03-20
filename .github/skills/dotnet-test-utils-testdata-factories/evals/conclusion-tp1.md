# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the `Order` entity which has properties Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Description (string). The CustomerId references the Customer entity."
- **Skill:** `dotnet-test-utils-testdata-factories`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class naming must follow `[EntityName]Factory` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must be `TodoApi.Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must be `public static` | Structure | ✅ Pass | ✅ Pass | None |
| G4 | Must include `using Bogus;` | Required elements | ✅ Pass | ✅ Pass | None |
| G5 | Must include `using` for domain entity namespace (not define entity inline) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G6 | Generator field must be named `Generator` | Naming | ✅ Pass | ❌ Fail | Positive |
| G7 | Generator field must be `private static readonly Faker<T>` | Structure | ✅ Pass | ✅ Pass | None |
| G8 | Must have `Default` static property with deterministic hardcoded values | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | Must have `Random` static property returning `Generator.Generate()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | Generator must have `.RuleFor()` for every property | Required elements | ✅ Pass | ✅ Pass | None |
| G11 | Default Guids must use hardcoded formatted pattern (e.g., `new Guid("11111111-aaaa-aaaa-aaaa-111111111111")`) | Code style | ✅ Pass | N/A | Positive |
| G12 | Default related entity references must use other factory defaults (e.g., `CustomerFactory.Default.Id`) | Code style | ✅ Pass | ❌ Fail | Positive |
| G13 | Default strings must use descriptive placeholders (e.g., `"Default Description"`) | Code style | ✅ Pass | N/A | Positive |
| G14 | Generator DateTime must reconstruct with `DateTimeKind.Utc` | Code style | ✅ Pass | ❌ Fail | Positive |
| G15 | Generator Guids must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ❌ Fail | Positive |
| G16 | Member ordering: Generator first, then Default, then named properties, then Random last | Ordering | ✅ Pass | ❌ Fail | Positive |
| G17 | Expression-bodied properties (`=>`) for Default and Random | Code style | ✅ Pass | N/A | Positive |
| G18 | One factory per domain entity; do not define the entity class inline | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G19 | Use recommended Bogus methods from mapping guide (e.g., `Rant.Review()` for descriptions, `Random.Decimal()` for decimals) | Code style | ✅ Pass | ❌ Fail | Positive |
| G20 | Default DateTime values must use `new DateTime()` or specific dates | Code style | ✅ Pass | N/A | Positive |

## Summary

- **Total guardrails evaluated:** 20
- **With-skill pass rate:** 20/20 (100%)
- **Without-skill pass rate:** 4/16 (25%) — 4 guardrails were N/A due to missing Default/Random properties
- **Guardrails uniquely enforced by skill:** G1, G2, G5, G6, G8, G9, G12, G14, G15, G16, G18, G19
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G4, G7, G10

## Verdict

SKILL EFFECTIVE

The skill produced a fully compliant output that passed all 20 guardrails, while the without-skill output only met 4 out of 16 applicable guardrails (25%). The without-skill output diverged fundamentally from the prescribed factory pattern — it used methods (`Create()`, `CreateMany()`) instead of `Default`/`Random` properties, used a non-standard class name and namespace, defined the entity inline, and omitted UTC handling for DateTimes. The 12 guardrails uniquely enforced by the skill demonstrate that it provides strong, measurable guidance that would not emerge from general coding knowledge alone.

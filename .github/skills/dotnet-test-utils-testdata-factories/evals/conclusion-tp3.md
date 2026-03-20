# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I need a Bogus-based factory for generating test data for my `Product` domain class. It has Id (Guid), Name (string), Price (decimal), Category (string), CreatedAt (DateTime), and IsActive (bool). Place it in the standard TestData/Factories folder with the correct namespace."
- **Skill:** `dotnet-test-utils-testdata-factories`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class named `<EntityName>Factory` (e.g., `ProductFactory`) | Naming | ✅ Pass | ✅ Pass | None |
| G2 | Namespace must be `TodoApi.Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Generator field named `Generator` | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | Static properties named `Default` and `Random` (not methods) | Naming | ✅ Pass | ❌ Fail | Positive |
| G5 | Class must be `public static` | Structure | ✅ Pass | ✅ Pass | None |
| G6 | Generator field must be `private static readonly Faker<T>` | Structure | ✅ Pass | ✅ Pass | None |
| G7 | `Default` property returns a new instance with hardcoded deterministic values | Structure | ✅ Pass | ❌ Fail | Positive |
| G8 | `Random` property returns `Generator.Generate()` | Structure | ✅ Pass | ❌ Fail | Positive |
| G9 | One factory per domain entity | Structure | ✅ Pass | ✅ Pass | None |
| G10 | Placed in `TestData/Factories` directory | Structure | ✅ Pass | ✅ Pass | None |
| G11 | Generator field at the top of the class | Ordering | ✅ Pass | ✅ Pass | None |
| G12 | Property order: Default first, then named properties, Random last | Ordering | ✅ Pass | ❌ Fail | Positive |
| G13 | Must include `using Bogus;` | Required elements | ✅ Pass | ✅ Pass | None |
| G14 | Must include using statement for domain entity namespace | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | Generator must have `.RuleFor()` for EVERY property | Required elements | ✅ Pass | ✅ Pass | None |
| G16 | Must have a `Default` property | Required elements | ✅ Pass | ❌ Fail | Positive |
| G17 | Must have a `Random` property | Required elements | ✅ Pass | ❌ Fail | Positive |
| G18 | DateTime in Generator must use `DateTimeKind.Utc` (extract and reconstruct) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G19 | Default DateTime values use `new DateTime()` or specific dates | Required elements | ✅ Pass | ❌ Fail | Positive |
| G20 | Default GUIDs use hardcoded recognizable patterns (e.g., `new Guid("11111111-aaaa-aaaa-aaaa-111111111111")`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G21 | Generator GUIDs use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G22 | Default strings use descriptive placeholders (e.g., "Default Product Name") | Required elements | ✅ Pass | ❌ Fail | Positive |
| G23 | Use expression-bodied properties (`=> new()`) for Default/Random | Code style | ✅ Pass | ❌ Fail | Positive |
| G24 | Use `x =>` as lambda parameter for property selector in RuleFor | Code style | ✅ Pass | ❌ Fail | Positive |
| G25 | Use `faker =>` as lambda parameter for value generator in RuleFor | Code style | ✅ Pass | ❌ Fail | Positive |
| G26 | No methods like `Create()` / `CreateMany()` — use properties only | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G27 | No `Action<Faker<T>>` customization parameters | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G28 | No `List<T>` return types from factory methods | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 28
- **With-skill pass rate:** 28/28 (100%)
- **Without-skill pass rate:** 8/28 (28.6%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G7, G8, G12, G14, G16, G17, G18, G19, G20, G21, G22, G23, G24, G25, G26, G27, G28
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G5, G6, G9, G10, G11, G13, G15

## Verdict

SKILL EFFECTIVE

The skill achieved a perfect 100% pass rate versus only 28.6% without it, with 20 guardrails uniquely enforced. The without-skill output produced a fundamentally different factory pattern — method-based (`Create()`, `CreateMany()`) with `Action<Faker<T>>` customization — lacking the deterministic `Default` property and randomized `Random` property that are central to the skill's prescribed design. The skill successfully guided the output to match the exact factory structure, naming conventions, DateTime/GUID handling, and code style defined in its instructions.

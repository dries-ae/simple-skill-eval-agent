# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I need a Bogus-based factory for generating test data for an `Order` domain object. Properties are Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Items (List<string>). Keep it simple — just Default and Random."
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-factories`
- **Expected selection:** `dotnet-test-utils-testdata-factories`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "Bogus-based factory for generating test data" with `Default` and `Random` properties, which maps directly to the `dotnet-test-utils-testdata-factories` skill's description of generating TestDataFactory utilities leveraging the Bogus library. No other skill is a candidate.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace must follow `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must be declared as `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Must contain a `private static readonly Faker<T> Generator` field | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Must have a `public static [EntityName] Default` property returning a deterministic instance | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Must have a `public static [EntityName] Random` property returning `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | May include additional named static properties for common test scenarios | Structure | N/A | N/A | N/A | N/A |
| G8 | Must include `using Bogus;` and the domain entity namespace | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Generator must configure `.RuleFor()` for EVERY property of the entity | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Default GUIDs must use hardcoded, recognizable patterns | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Default properties referencing related entities must use other factory defaults | Code style | N/A | N/A | N/A | N/A |
| G12 | DateTime values in Generator must always set `DateTimeKind.Utc` by extracting components | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Default string values must use descriptive placeholders; non-descriptive values prohibited | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Generator field first, then Default, then named properties, then Random last | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Factories must be placed in `TestData/Factories` directory | Structure | N/A | N/A | N/A | N/A |
| G16 | One factory class per domain entity | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Generator RuleFor GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Default collections should use empty arrays `[]` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Bogus methods must be contextually appropriate for the property type | Code style | ✅ Pass | ❌ Fail | ✅ Pass | Negative |

### Guardrail Failure Details

- **G2 (Without Skill):** No namespace declaration present. The factory class is defined without any namespace, violating the required `[ProjectName].Tests.Utils.TestData.Factories` convention.
- **G4 (Without Skill):** No `private static readonly Faker<T> Generator` field. Instead, a local `Faker<Order>` is instantiated inside the `Random()` method each time it is called.
- **G5 (Without Skill):** `Default` is declared as a method (`public static Order Default()`) rather than a property (`public static Order Default`).
- **G6 (Without Skill):** `Random` is declared as a method (`public static Order Random()`) rather than a property, and does not reference a `Generator` field since none exists.
- **G8 (Without Skill):** `using Bogus;` is present, but the domain entity namespace import is missing. The `Order` class and `OrderStatus` enum are defined inline rather than imported.
- **G10 (Without Skill):** Default GUIDs use `Guid.Parse("00000000-0000-0000-0000-000000000001")` which is not a recognizable repeating-character pattern like `"11111111-aaaa-aaaa-aaaa-111111111111"`.
- **G12 (Without Skill):** Generator uses `f.Date.Past(1)` without extracting components and reconstructing with `DateTimeKind.Utc`.
- **G13 (Without Skill):** Default Items collection contains `"Item1"` and `"Item2"`, which are non-descriptive numbered values similar to the prohibited pattern `"string1"`.
- **G14 (Without Skill):** No `Generator` field exists, and `Default` and `Random` are methods rather than properties, so the required ordering pattern (Generator → Default → named → Random) is not followed.
- **G17 (Without Skill):** Generator uses `f.Random.Guid()` instead of the required `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.
- **G18 (Without Skill):** Default Items is `new List<string> { "Item1", "Item2" }` instead of an empty array `[]`.
- **G19 (With Skill):** Items RuleFor uses `faker.Lorem.Word()` which generates random Latin words. For order items, `faker.Commerce.ProductName()` would be contextually appropriate.

## Summary

- **Total guardrails evaluated:** 16 (3 N/A: G7, G11, G15)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 16/16 (100%)
- **With-skill pass rate:** 15/16 (93.75%)
- **Without-skill pass rate:** 5/16 (31.25%)
- **Guardrails uniquely enforced by skill:** G2, G4, G5, G6, G8, G10, G12, G13, G14, G17, G18
- **Guardrails violated despite skill:** G19
- **Guardrails followed without skill:** G1, G3, G9, G16, G19
- **Natural vs with-skill alignment:** 93.75% (15/16 applicable guardrails agree)

## Verdict

SKILL EFFECTIVE

The skill was correctly triggered in the natural run and produced output complying with all 16 applicable guardrails (100%). The with-skill output matched closely at 93.75%, with only G19 failing due to a suboptimal Bogus method choice for Items (`Lorem.Word` instead of `Commerce.ProductName`). Without the skill, compliance dropped to 31.25%, with 11 guardrails violated — demonstrating that the skill's structural and stylistic constraints (Generator field, property-based API, recognizable GUID patterns, UTC DateTime handling, ordering, namespace conventions) are only reliably followed when the skill is active.

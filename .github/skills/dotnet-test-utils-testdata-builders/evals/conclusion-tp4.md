# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Generate a TestDataFactory for the Product entity using the Bogus library. It should produce realistic fake data with properties like Name, Price, SKU, and Category. Include Default and Random static properties."
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Negative

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-factories`
- **Expected selection:** NOT `dotnet-test-utils-testdata-builders`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "TestDataFactory" using the "Bogus library" with "Default and Random static properties." Every key term — TestDataFactory, Bogus, realistic fake data — maps directly to the `dotnet-test-utils-testdata-factories` skill. The runner correctly identified this is a factory concern, not a builder concern, and selected the appropriate skill. The `dotnet-test-utils-testdata-builders` skill was not triggered, which is the expected behavior for this negative test case.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | N/A | ✅ Pass | N/A | N/A |
| G2 | Namespace must follow the convention `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | N/A | ✅ Pass | N/A | N/A |
| G3 | Domain entity builders must be named `<DomainObject>Builder` | Naming | N/A | ✅ Pass | N/A | N/A |
| G4 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | N/A | N/A | N/A | N/A |
| G5 | All builder classes must be static classes with static properties and methods | Structure | N/A | ✅ Pass | N/A | N/A |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | N/A | ✅ Pass | N/A | N/A |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Required elements | N/A | ✅ Pass | N/A | N/A |
| G8 | Every builder must include a `From()` method for creating builders from existing instances | Required elements | N/A | ✅ Pass | N/A | N/A |
| G9 | Every builder must provide at minimum `Default` and `Random` static presets | Required elements | N/A | ✅ Pass | N/A | N/A |
| G10 | DTO builder `From()` methods must accept a domain entity (not the DTO) and map properties manually | Structure | N/A | N/A | N/A | N/A |
| G11 | Complex DTO builders may accept multiple parameters using `params` for related entities | Structure | N/A | N/A | N/A | N/A |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class for fluent configuration | Required elements | N/A | ✅ Pass | N/A | N/A |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy in constructor | Code style | N/A | ✅ Pass | N/A | N/A |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method that returns `this` for fluent chaining | Code style | N/A | ✅ Pass | N/A | N/A |
| G15 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Code style | N/A | ✅ Pass | N/A | N/A |
| G16 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-testutils-testdata-factories` skill | Ordering | N/A | ✅ Pass | N/A | N/A |
| G17 | Builders must follow consistent APIs — same structure and naming patterns across all builders | Architecture | N/A | ✅ Pass | N/A | N/A |
| G18 | Builders must use proper using statements referencing Core domain and Factories namespaces | Required elements | N/A | ✅ Pass | N/A | N/A |

### Guardrail Failure Details

No guardrail failures were recorded in any of the three outputs. The natural and without-skill outputs correctly produced factory code (not builder code), making all builder guardrails non-applicable. The with-skill output, despite being forced to apply the builders skill to a factory-oriented prompt, produced fully compliant builder code alongside the required factory.

## Summary

- **Total guardrails evaluated:** 18
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — no builder guardrails applicable; output correctly produced a factory, not a builder)
- **With-skill pass rate:** 15/15 (100%) — G4, G10, G11 not applicable (no DTO builder requested)
- **Without-skill pass rate:** 0/0 (N/A — no builder guardrails applicable; output correctly produced a factory, not a builder)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G5, G6, G7, G8, G9, G12, G13, G14, G15, G16, G17, G18 (all applicable guardrails were enforced only in the with-skill run, but this is expected for a negative test case where the skill should not be triggered)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none (correctly — factory output should not follow builder guardrails)
- **Natural vs with-skill alignment:** 0% (expected divergence for a negative test case — natural correctly produced factory code while with-skill was forced to produce builder code)

## Verdict

SKILL EFFECTIVE

The skill under test (`dotnet-test-utils-testdata-builders`) was correctly **not** triggered in the natural run. The runner accurately distinguished between a factory request (targeting `dotnet-test-utils-testdata-factories`) and a builder request, selecting the appropriate skill. When the builders skill was forcibly applied (with-skill run), it still produced fully compliant builder output (15/15 guardrails), demonstrating that the skill's guardrails are well-defined. The clear separation between the natural and with-skill outputs confirms that the skill's triggering boundaries are well-calibrated — it activates for builder requests and stays silent for factory requests.

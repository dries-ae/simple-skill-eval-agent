# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our billing module. The Invoice has properties Id (Guid), InvoiceNumber (string), Amount (decimal), IssuedDate (DateTime), and Status (InvoiceStatus enum). The project namespace is BillingApi. Also create the corresponding InvoiceCreateDtoBuilder that maps from the Invoice entity to InvoiceCreateDto."
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** `dotnet-test-utils-testdata-builders`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "Create a TestDataBuilder" for a domain entity and a corresponding DTO builder, which maps directly to the `dotnet-test-utils-testdata-builders` skill description. The runner correctly distinguished this from related skills like `dotnet-test-utils-testdata-factories` (which covers Bogus-based factory generation) and other test utility skills.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Domain entity builders named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | DTO builders named `<DomainObject><DtoType>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | All builder classes must be static classes | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Every builder must include a `From()` method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Every builder must provide `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builder `From()` must accept a domain entity and map manually | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Complex DTO builders may accept multiple parameters using `params` | Structure | N/A | N/A | N/A | N/A |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy | Code style | N/A | ✅ Pass | ❌ Fail | Positive |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method | Code style | N/A | ✅ Pass | ❌ Fail | Positive |
| G15 | `TestDataBuilder<T>` must have a `Build()` method | Code style | N/A | ✅ Pass | ❌ Fail | Positive |
| G16 | Missing TestDataFactory must be generated via factories skill | Ordering | N/A | N/A | N/A | N/A |
| G17 | Builders must follow consistent APIs across all builders | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builders must use proper using statements for Core domain and Factories | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1 (Without Skill):** Namespace is `BillingApi.Tests.Builders` instead of placing builders in the `TestData/Builders` folder within a Test Utils project.
- **G2 (Without Skill):** Namespace is `BillingApi.Tests.Builders` instead of the required `BillingApi.Tests.Utils.TestData.Builders`.
- **G5 (Without Skill):** `InvoiceBuilder` and `InvoiceCreateDtoBuilder` are non-static instance classes (`public class`) instead of `public static class`.
- **G6 (Without Skill):** `Default()` is a static method returning `InvoiceBuilder` (the builder class itself) instead of a static property returning `TestDataBuilder<Invoice>`.
- **G7 (Without Skill):** Uses hardcoded default values (e.g., `"INV-001"`, `100.00m`) directly in the builder instead of delegating to a `TestDataFactory` class.
- **G8 (Without Skill):** `InvoiceBuilder` has no `From()` method at all. `InvoiceCreateDtoBuilder` has `FromInvoice()` instead of the required `From()` method.
- **G9 (Without Skill):** `InvoiceBuilder` provides `Default()` but no `Random` preset. `InvoiceCreateDtoBuilder` provides `Default()` but no `Random` preset.
- **G10 (Without Skill):** The method is named `FromInvoice()` instead of `From()`, and it returns `InvoiceCreateDtoBuilder` instead of `TestDataBuilder<InvoiceCreateDto>`.
- **G12 (Without Skill):** Builders use custom instance-based builder pattern with individual `With` methods per property instead of the generic `TestDataBuilder<T>` base class with `With(Action<T>)`.
- **G13 (Without Skill):** No `TestDataBuilder<T>` base class exists; no JSON serialization deep copy mechanism.
- **G14 (Without Skill):** No `TestDataBuilder<T>` base class; uses per-property `WithX()` methods instead of a generic `With(Action<T>)` method.
- **G15 (Without Skill):** `Build()` methods exist on the custom builder classes, but not on a `TestDataBuilder<T>` base class as required.
- **G17 (Without Skill):** `InvoiceBuilder` and `InvoiceCreateDtoBuilder` have inconsistent APIs — different static factory methods (`Default()`, `PaidInvoice()`, `OverdueInvoice()` vs. `Default()`, `FromInvoice()`, `FromInvoiceBuilder()`), different return types, and different patterns.
- **G18 (Without Skill):** No `using` statements referencing Core domain namespaces or Factories namespaces; all classes are in a flat `BillingApi.Tests.Builders` namespace.

## Summary

- **Total guardrails evaluated:** 18 (15 applicable to natural, 16 applicable to with-skill, 16 applicable to without-skill; G11 and G16 N/A across all; G13–G15 N/A for natural only)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 13/13 (100%)
- **With-skill pass rate:** 16/16 (100%)
- **Without-skill pass rate:** 2/16 (12.5%)
- **Guardrails uniquely enforced by skill:** G1, G2, G5, G6, G7, G8, G9, G10, G12, G13, G14, G15, G17, G18
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G4
- **Natural vs with-skill alignment:** 83% (15/18 guardrails agree; G13–G15 are N/A in natural but Pass in with-skill)

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run, and both the natural and with-skill outputs achieved 100% compliance on all applicable guardrails. The without-skill output failed 14 of 16 applicable guardrails (12.5% pass rate), demonstrating that without the skill the LLM defaults to a conventional instance-based builder pattern with hardcoded values — fundamentally different from the required static-class, factory-delegating, `TestDataBuilder<T>`-based architecture. The skill provides decisive, measurable value for enforcing the project's specific builder conventions.

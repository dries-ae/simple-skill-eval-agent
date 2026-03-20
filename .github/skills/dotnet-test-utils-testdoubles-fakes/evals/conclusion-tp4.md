# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the Order entity in my .NET test project. The Order has properties Id (Guid), CustomerName (string), TotalAmount (decimal), Status (OrderStatus enum), and CreatedAt (DateTime). I need a builder with preset methods like ValidOrder and CancelledOrder."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class named `Fake[PortName]` (e.g., `FakeOrderRepository`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Exposes a `Substitute` property of the port interface type | Structure | ✅ Pass | ❌ Fail | Positive |
| G4 | Repository fakes maintain an in-memory `List<T>` collection | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor initializes substitute via `NSubstitute.Substitute.For<T>()` and calls `Initialise()` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G7 | `Initialise()` resets in-memory collection to empty using `[]` syntax | Required elements | ✅ Pass | ❌ Fail | Positive |
| G8 | `Initialise()` calls `Substitute.ClearSubstitute()` to reset NSubstitute state | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | Sets up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | Mutating methods (Create, Update, Delete) update in-memory collection and use `Arg.Any<T>()` / `x.Arg<T>()` | Structure | ✅ Pass | ❌ Fail | Positive |
| G11 | Query methods (Get, GetAll, Find) return data from in-memory collection using LINQ | Structure | ✅ Pass | ❌ Fail | Positive |
| G12 | `Expression<Func<T, bool>>` parameters use `.Compile()` to execute against in-memory collection | Structure | ✅ Pass | ❌ Fail | Positive |
| G13 | Provides `Given([Entity] entity)` helper that adds entity to collection and returns it | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Provides `Get(Guid id)` helper that retrieves entity by ID from collection | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | Integration with test fixture using `WebApplicationFactory`, replacing real services via `ConfigureTestServices` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G16 | Uses `Arg.Any<T>()` in `Initialise()` for flexible default behavior | Code style | ✅ Pass | ❌ Fail | Positive |
| G17 | Prefers `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ✅ Pass | ❌ Fail | Positive |
| G18 | Service fakes do NOT have in-memory collections unless the service manages state | Structure | N/A | N/A | N/A |
| G19 | Tests reset fakes by calling `Initialise()` in test constructor | Required elements | ✅ Pass | ❌ Fail | Positive |
| G20 | For async methods returning `Task<T>`, use `Task.FromResult(value)` pattern | Code style | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 19 (1 N/A excluded)
- **With-skill pass rate:** 19/19 (100%)
- **Without-skill pass rate:** 0/19 (0%)
- **Guardrails uniquely enforced by skill:** G1–G17, G19–G20 (all 19 applicable guardrails)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none

## Verdict

SKILL EFFECTIVE

The skill completely redirected the output from a TestDataBuilder pattern (which the prompt requested) to the Fake test double pattern defined by the skill. The with-skill output achieved 100% compliance with all applicable guardrails — correct naming (`FakeOrderRepository`), NSubstitute-based `Substitute` property, in-memory collection with `Initialise()`/`ClearSubstitute()`, `Given`/`Get` helpers, `WebApplicationFactory` integration, and proper code style conventions. The without-skill output followed none of the skill's guardrails, instead producing a standard builder-pattern class (`OrderBuilder`), confirming the skill is the sole driver of compliance. Note that while the skill effectively enforced its own patterns, the prompt was a mismatch for this skill's domain (Fakes vs. TestDataBuilders), meaning the skill overrode the user's actual intent.

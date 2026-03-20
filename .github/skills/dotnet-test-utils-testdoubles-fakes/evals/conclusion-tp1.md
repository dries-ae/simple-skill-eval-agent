# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a Fake for the IOrderRepository interface. It has these methods: Create(Order order), Get(Guid id), GetAll(), Find(Expression<Func<Order, bool>> predicate), Update(Guid id, Action<Order> updateAction), and Delete(Order order). All methods are async and return Task<T>."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class named `Fake[PortName]` (e.g., `FakeOrderRepository`) | Naming | ✅ Pass | ✅ Pass | None |
| G2 | Namespace follows `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Exposes a `Substitute` property of the port interface type | Structure | ✅ Pass | ❌ Fail | Positive |
| G4 | Maintains a public in-memory `List<T>` collection for repositories | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor initializes substitute via `NSubstitute.Substitute.For<T>()` and calls `Initialise()` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Class does NOT implement the interface directly; wraps an NSubstitute substitute | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G7 | Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G8 | `Initialise()` resets in-memory collection to empty using `[]` syntax | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` calls `Substitute.ClearSubstitute()` to reset NSubstitute state | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | Default method behaviors set up using NSubstitute `.Returns()` / `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G11 | Mutation methods (Create, Update, Delete) update in-memory collection using `Arg.Any<T>()` and `x.Arg<T>()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | Query methods (Get, GetAll, Find) return data from in-memory collection via LINQ | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | `Expression<Func<T, bool>>` parameters handled with `.Compile()` against in-memory collection | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | `Given([Entity] entity)` helper method to pre-populate in-memory collection | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | `Get(Guid id)` helper method to retrieve entity from in-memory collection | Required elements | ✅ Pass | ❌ Fail | Positive |
| G16 | In-memory collection exposed as public property with `private set` | Structure | ✅ Pass | ❌ Fail | Positive |
| G17 | Use `Arg.Any<T>()` in `Initialise()` for flexible default behavior | Code style | ✅ Pass | ❌ Fail | Positive |
| G18 | Prefer lambda syntax `Returns(_ => value)` / `Returns(x => ...)` over `Returns(value)` | Code style | ✅ Pass | ❌ Fail | Positive |
| G19 | Use `[]` syntax for empty collection initialization | Code style | ✅ Pass | ❌ Fail | Positive |
| G20 | Use `SingleOrDefault()` for Get-by-ID queries | Code style | ✅ Pass | ❌ Fail | Positive |
| G21 | Use `.Where()` for Find with expression | Code style | ✅ Pass | ✅ Pass | None |

## Summary

- **Total guardrails evaluated:** 21
- **With-skill pass rate:** 21/21 (100%)
- **Without-skill pass rate:** 2/21 (10%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G21

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate versus only 10% without it, demonstrating overwhelming impact. The without-skill output produced a fundamentally different architecture — a direct interface implementation rather than an NSubstitute-backed wrapper — violating the core design pattern the skill prescribes. Every structural, naming, required-element, and code-style guardrail unique to the skill's NSubstitute-wrapper pattern was correctly followed only when the skill was active.

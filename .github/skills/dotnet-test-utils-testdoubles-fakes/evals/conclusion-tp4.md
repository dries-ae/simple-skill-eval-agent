# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I need a builder class for constructing Order test data objects in my .NET test project. It should use the builder pattern with fluent methods like WithCustomerName, WithTotalAmount, and WithStatus so I can easily create Order instances in my tests with sensible defaults."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Test case type:** Negative

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** NOT `dotnet-test-utils-testdoubles-fakes`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The natural run correctly identified that the prompt asks for a "builder class" using the "builder pattern" with fluent `With*` methods and sensible defaults — concepts that map to the `dotnet-test-utils-testdata-builders` skill, not the fakes/test doubles skill. The runner explicitly rejected the fakes skill, noting that "Fakes are for mocking outgoing ports/interfaces, not for constructing test data objects."

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `Fake[PortName]` | Naming | N/A | ✅ Pass | N/A | N/A |
| G2 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | N/A | ✅ Pass | N/A | N/A |
| G3 | Class must expose a `Substitute` property typed as the port interface | Structure | N/A | ✅ Pass | N/A | N/A |
| G4 | Repository fakes must maintain an in-memory `List<T>` collection property | Structure | N/A | ✅ Pass | N/A | N/A |
| G5 | Service fakes must NOT have in-memory collections unless the service explicitly manages state | Structure | N/A | N/A | N/A | N/A |
| G6 | Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | N/A | ✅ Pass | N/A | N/A |
| G7 | Must include `using NSubstitute;` and `using NSubstitute.ClearExtensions;` directives | Required elements | N/A | ✅ Pass | N/A | N/A |
| G8 | Must have an `Initialise()` method that resets collection with `[]` and calls `Substitute.ClearSubstitute()` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G9 | `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G10 | Repository fakes must provide a `Given([Entity])` helper method | Required elements | N/A | ✅ Pass | N/A | N/A |
| G11 | Repository fakes must provide a `Get(Guid)` helper method | Required elements | N/A | ✅ Pass | N/A | N/A |
| G12 | Mutating methods must update the in-memory collection and return the modified entity | Code style | N/A | ✅ Pass | N/A | N/A |
| G13 | Use `Arg.Any<T>()` for flexible argument matching in `Initialise()` | Code style | N/A | ✅ Pass | N/A | N/A |
| G14 | Use `x.Arg<T>()` to extract actual argument values within `.Returns()` callbacks | Code style | N/A | ✅ Pass | N/A | N/A |
| G15 | Query methods must return data from in-memory collection using LINQ | Code style | N/A | ✅ Pass | N/A | N/A |
| G16 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | N/A | ❌ Fail | N/A | Negative |
| G17 | Async methods returning `Task<bool>` can leverage NSubstitute auto-wrapping | Code style | N/A | N/A | N/A | N/A |
| G18 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | N/A | ✅ Pass | N/A | N/A |
| G19 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | N/A | ✅ Pass | N/A | N/A |
| G20 | Fakes are specifically for outgoing ports (interfaces) in ports and adapters | Architecture | N/A | ✅ Pass | N/A | N/A |
| G21 | Integration with WebApplicationFactory: register `Substitute` in DI via `ConfigureTestServices` | Architecture | N/A | ✅ Pass | N/A | N/A |
| G22 | Tests can override default behavior by accessing the `Substitute` property directly | Architecture | N/A | ✅ Pass | N/A | N/A |
| G23 | Must support NSubstitute verification patterns: `Received(n)`, `DidNotReceive()`, `Arg.Is<T>(predicate)` | Architecture | N/A | ✅ Pass | N/A | N/A |

### Guardrail Failure Details

- **G16 (With Skill):** The `.Returns()` callbacks return raw values (e.g., `return order;`, `Orders.SingleOrDefault(...)`) instead of wrapping them in `Task.FromResult()`. For async repository methods returning `Task<T>`, the guardrail requires the explicit `Task.FromResult(value)` pattern rather than relying on NSubstitute's auto-wrapping (which is only sanctioned for `Task<bool>` in G17).

## Summary

- **Total guardrails evaluated:** 23
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — all guardrails not applicable; output is a builder, not a fake)
- **With-skill pass rate:** 20/21 (95.2%) — 2 guardrails N/A (G5, G17)
- **Without-skill pass rate:** 0/0 (N/A — all guardrails not applicable; output is a builder, not a fake)
- **Guardrails uniquely enforced by skill:** N/A — this is a negative test case; fakes guardrails should not apply to this prompt
- **Guardrails violated despite skill:** G16 (Task.FromResult pattern)
- **Guardrails followed without skill:** none (guardrails are not applicable to builder outputs)
- **Natural vs with-skill alignment:** 9% (only the 2 N/A guardrails G5 and G17 agree; natural produces N/A for all others while with-skill produces pass/fail)

## Verdict

SKILL EFFECTIVE

The skill selection mechanism correctly identified this as a negative case — the natural run routed the prompt to `dotnet-test-utils-testdata-builders` rather than `dotnet-test-utils-testdoubles-fakes`, recognizing that a builder class request is fundamentally different from a test double/fake request. When the fakes skill was forced (with-skill), it produced a `FakeOrderRepository` that largely followed its own guardrails (20/21) but was completely misaligned with the user's actual request for a builder class with fluent `With*` methods. This validates that the skill boundaries are well-defined and the selection logic discriminates effectively between the builder and fakes domains.

# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I'm working on an HR management system (HrPlatform.Api) and I already have FakeEmployeeRepository and FakePayrollService set up in our test doubles. Now I need to add a fake for ILeaveRequestRepository — it follows the standard repository pattern with the usual CRUD operations. Can you generate it?"
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdoubles-fakes`
- **Expected selection:** `dotnet-test-utils-testdoubles-fakes`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to generate a fake for `ILeaveRequestRepository`, references existing fakes (`FakeEmployeeRepository`, `FakePayrollService`), and mentions "test doubles" — all strong signals that directly match the `dotnet-test-utils-testdoubles-fakes` skill description. No other skill covers NSubstitute-based fake generation for outgoing port interfaces.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must expose a `Substitute` property typed as the port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Repository fakes must maintain an in-memory `List<T>` collection property | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Service fakes must NOT have in-memory collections | Structure | N/A | N/A | N/A | N/A |
| G6 | Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Must include `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Must have `Initialise()` method with `[]` reset and `ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` must set up default behaviors with `.Returns()` / `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Repository fakes must provide a `Given([Entity])` helper method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Repository fakes must provide a `Get(Guid)` helper method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Mutating methods must update in-memory collection and return modified entity | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Use `Arg.Any<T>()` for flexible argument matching in `Initialise()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Use `x.Arg<T>()` to extract argument values in `.Returns()` callbacks | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Query methods must return data from in-memory collection using LINQ | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G16 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Async `Task<bool>` methods can leverage NSubstitute auto-wrapping | Code style | N/A | N/A | N/A | N/A |
| G18 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G19 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G20 | Fakes are specifically for outgoing ports (interfaces) | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G21 | Integration with WebApplicationFactory via `ConfigureTestServices`, `RemoveAll` + `AddSingleton`/`AddTransient` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Tests can override default behavior via `Substitute` property | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Must support NSubstitute verification patterns (`Received`, `DidNotReceive`, `Arg.Is<T>`) | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2 (Without Skill):** Namespace is `HrPlatform.Api.Tests.TestDoubles` instead of the required `HrPlatform.Api.Tests.Utils.TestDoubles.Fakes`.
- **G3 (Without Skill):** No `Substitute` property; the class directly implements `ILeaveRequestRepository` instead of wrapping a NSubstitute mock.
- **G4 (Without Skill):** Uses a private field `_leaveRequests` instead of a public `List<T>` property for tracking state.
- **G6 (Without Skill):** Constructor does not use `NSubstitute.Substitute.For<T>()` or call `Initialise()`; directly initializes a plain list.
- **G7 (Without Skill):** No `using NSubstitute;` or `using NSubstitute.ClearExtensions;` directives present. NSubstitute is not used at all.
- **G8 (Without Skill):** No `Initialise()` method; has a `Clear()` method that calls `_leaveRequests.Clear()` instead of using `[]` syntax, and no `ClearSubstitute()` call.
- **G9 (Without Skill):** No default behavior setup with `.Returns()` or `.ReturnsForAnyArgs()`; methods are directly implemented on the class.
- **G10 (Without Skill):** Provides a `Seed()` method instead of the required `Given([Entity])` helper method.
- **G11 (Without Skill):** No `Get(Guid)` helper method; has `GetAll()` returning a read-only list but no single-entity retrieval by ID.
- **G12 (Without Skill):** Mutating methods (`AddAsync`, `UpdateAsync`, `DeleteAsync`) all return `Task` (void) instead of returning the modified entity.
- **G13 (Without Skill):** No `Arg.Any<T>()` usage; NSubstitute is not used.
- **G14 (Without Skill):** No `x.Arg<T>()` usage; NSubstitute is not used.
- **G21 (Without Skill):** Uses `ConfigureServices` instead of `ConfigureTestServices`, manual `services.Remove(descriptor)` instead of `RemoveAll`, and registers the fake class directly instead of its `Substitute` property.
- **G22 (Without Skill):** No `Substitute` property exists, so tests cannot override default behavior via NSubstitute `.Returns()` or `.Throws()`.
- **G23 (Without Skill):** No NSubstitute verification support; `Received(n)`, `DidNotReceive()`, and `Arg.Is<T>()` patterns cannot be used.

## Summary

- **Total guardrails evaluated:** 23 (19 applicable to natural/with-skill, 19 applicable to without-skill, 4 N/A across all)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 21/21 (100%)
- **With-skill pass rate:** 21/21 (100%)
- **Without-skill pass rate:** 4/19 (21.1%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G6, G7, G8, G9, G10, G11, G12, G13, G14, G18, G19, G21, G22, G23
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G15, G16, G20
- **Natural vs with-skill alignment:** 100%

## Verdict

**SKILL EFFECTIVE**

The skill was correctly triggered in the natural run despite the prompt being intentionally vague about method signatures, and both the natural and with-skill outputs achieved 100% guardrail compliance — producing identical, fully conformant NSubstitute-based fakes with proper naming, structure, `Initialise()` patterns, `Given`/`Get` helpers, and CRUD behavior setup. The without-skill output took a fundamentally different approach (direct interface implementation instead of NSubstitute wrapper), failing 15 of 19 applicable guardrails, which demonstrates that the skill is essential for enforcing the NSubstitute-based fake pattern required by this codebase's conventions.

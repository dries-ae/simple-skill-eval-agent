# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Add a FakePaymentGateway to the existing AppFactory (WebApplicationFactory) test fixture. The IPaymentGateway interface has ProcessPaymentAsync(PaymentRequest request) returning Task<PaymentResult> and RefundAsync(Guid transactionId) returning Task<bool>. Show me the Fake class and how to register it in the fixture."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class named `Fake[PortName]` (e.g., `FakePaymentGateway`) | Naming | ✅ Pass | ✅ Pass | None |
| G2 | Namespace follows `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Exposes a `Substitute` property of the port interface type | Structure | ✅ Pass | ❌ Fail | Positive |
| G4 | Services do NOT maintain in-memory collections | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor initializes substitute via `NSubstitute.Substitute.For<T>()` and calls `Initialise()` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Uses NSubstitute as the mocking library (not manual interface implementation) | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Required usings: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G8 | `Initialise()` method exists (not `Reset()` or other name) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` calls `Substitute.ClearSubstitute()` to reset state | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | Async methods returning `Task<T>` (complex type) use `Task.FromResult()` | Required elements | ✅ Pass | ✅ Pass | None |
| G11 | Async methods returning `Task<bool>` use NSubstitute auto-wrap with `.Returns(_ => true/false)` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | `Arg.Any<T>()` used in `Initialise()` for flexible default behavior | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | AppFactory uses `WebApplicationFactory<IApiMarker>` marker pattern | Structure | ✅ Pass | ❌ Fail | Positive |
| G14 | AppFactory exposes Fake as public property initialized with `new()` | Structure | ✅ Pass | ✅ Pass | None |
| G15 | Registration uses `ConfigureTestServices` (not `ConfigureServices`) | Structure | ✅ Pass | ❌ Fail | Positive |
| G16 | Registration uses `services.RemoveAll(typeof(IPort))` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G17 | Services registered with `AddTransient` (not `AddSingleton`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G18 | Registration uses `_ => Fake.Substitute` lambda pattern | Required elements | ✅ Pass | ❌ Fail | Positive |
| G19 | Tests reset fakes by calling `Initialise()` in constructor | Required elements | ✅ Pass | ❌ Fail | Positive |
| G20 | Tests customize behavior via `Substitute` property using `.Returns()` / `.Throws()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G21 | Tests verify interactions using NSubstitute `Received()` / `DidNotReceive()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G22 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ✅ Pass | ❌ Fail | Positive |
| G23 | Fake must NOT directly implement the port interface | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G24 | Services must NOT have in-memory collections unless they manage state | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 24
- **With-skill pass rate:** 24/24 (100%)
- **Without-skill pass rate:** 3/24 (12.5%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G5, G6, G7, G8, G9, G11, G12, G13, G15, G16, G17, G18, G19, G20, G21, G22, G23, G24
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G10, G14

## Verdict

SKILL EFFECTIVE

The skill produced a fundamentally different and fully compliant output compared to the without-skill version. Without the skill, the output used a manual interface implementation with tracked collections—a classic hand-rolled fake pattern—violating the core NSubstitute wrapper architecture mandated by the skill. The with-skill output followed every guardrail perfectly, including the service pattern (no in-memory state), NSubstitute-based `Substitute` property, `Initialise()`/`ClearSubstitute()` lifecycle, `ConfigureTestServices` registration, and `Received()` verification in tests.

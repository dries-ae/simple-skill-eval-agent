## Summary Detail: TP1 — `FakeOrderRepository (detailed CRUD)`

### Test Prompt

"Create a FakeOrderRepository for my IOrderRepository port. The interface has these async methods: Create(Order order) returning Task<Order>, Get(Guid id) returning Task<Order?>, GetAll() returning Task<IEnumerable<Order>>, Find(Expression<Func<Order, bool>> predicate) returning Task<IEnumerable<Order>>, Update(Guid id, Action<Order> updateAction) returning Task<Order>, and Delete(Order order) returning Task. The Order entity has an Id (Guid), CustomerName (string), TotalAmount (decimal), and Status (string). The namespace is ECommerce.Api."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 18/20 (90%)
- **With-skill pass rate:** 18/20 (90%)
- **Without-skill pass rate:** 6/19 (32%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G6, G7, G8, G9, G10, G11, G13, G14, G22, G23
- **Guardrails violated despite skill:** G16, G19
- **Guardrails followed without skill:** G1, G12, G15, G16, G18, G20
- **Natural vs with-skill alignment:** 100% (all 20 applicable guardrails agree)

The skill was correctly selected in the natural run and enforced 13 guardrails that the without-skill output did not follow, lifting the pass rate from 32% to 90%. The natural and with-skill outputs are identical, demonstrating reliable skill triggering and consistent guardrail compliance. Only two minor code style guardrails (G16: explicit `Task.FromResult` and G19: lambda syntax for `GetAll`) were not enforced — these reflect NSubstitute idiom preferences rather than structural or architectural gaps.

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Expected:** `dotnet-test-utils-testdoubles-fakes` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks to create a "FakeOrderRepository" for an "IOrderRepository port." This directly matches the `dotnet-test-utils-testdoubles-fakes` skill, which is described as enabling "the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture." The prompt mentions a port (outgoing interface), a Fake class naming convention, and a repository pattern with standard CRUD methods — all core concepts of this skill. No other skill comes close: `dotnet-test-utils-testdata-builders` and `dotnet-test-utils-testdata-factories` deal with test data construction, not test doubles; `dotnet-test-unit-integration` covers test structure, not fake generation; and the remaining skills cover handlers, controllers, validation methods, or skill evaluation.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must expose a `Substitute` property typed as the port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Repository fakes must maintain an in-memory `List<T>` collection property | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Service fakes must NOT have in-memory collections unless service manages state | Structure | N/A | N/A | N/A | N/A |
| G6 | Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Must include `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Must have `Initialise()` with `[]` reset and `ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` must set up default behaviors with `.Returns()` / `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Repository fakes must provide a `Given([Entity])` helper method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Repository fakes must provide a `Get(Guid)` helper method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Mutating methods must update in-memory collection and return modified entity | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G13 | Use `Arg.Any<T>()` for flexible argument matching in `Initialise()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Use `x.Arg<T>()` to extract actual argument values in `.Returns()` callbacks | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Query methods must return data from in-memory collection using LINQ | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G16 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | ❌ Fail | ❌ Fail | ✅ Pass | Negative |
| G17 | Async methods returning `Task<bool>` can use NSubstitute auto-wrapping | Code style | N/A | N/A | N/A | N/A |
| G18 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G19 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ❌ Fail | ❌ Fail | N/A | Negative |
| G20 | Fakes are specifically for outgoing ports (interfaces) | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G21 | Integration with WebApplicationFactory: register Substitute in DI | Architecture | N/A | N/A | N/A | N/A |
| G22 | Tests can override default behavior via `Substitute` property | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Must support NSubstitute verification patterns (`Received`, `DidNotReceive`, `Arg.Is`) | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2 (Without Skill):** Namespace is `ECommerce.Api.Tests.Fakes` instead of the required `ECommerce.Api.Tests.Utils.TestDoubles.Fakes`.
- **G3 (Without Skill):** No `Substitute` property exists; the class directly implements `IOrderRepository` rather than wrapping an NSubstitute proxy.
- **G4 (Without Skill):** Uses a `private readonly List<Order> _orders` field instead of a public `List<Order>` property.
- **G6 (Without Skill):** No NSubstitute initialization; no `Initialise()` call in constructor. The constructor is the default parameterless constructor with field initializer.
- **G7 (Without Skill):** Neither `using NSubstitute;` nor `using NSubstitute.ClearExtensions;` are present — NSubstitute is not used at all.
- **G8 (Without Skill):** No `Initialise()` method exists. Has a `Clear()` method but it only clears the list — no `ClearSubstitute()` call, no `[]` reset syntax.
- **G9 (Without Skill):** No `Initialise()` method, no NSubstitute `.Returns()` behavior setup. Methods are directly implemented on the class.
- **G10 (Without Skill):** Provides `Seed(params Order[] orders)` instead of the required `Given(Order)` helper method.
- **G11 (Without Skill):** The `Get(Guid id)` method is an interface implementation, not a dedicated helper method for directly accessing the in-memory collection from test code. The class offers `GetStoredOrders()` but not the expected `Get(Guid)` helper pattern.
- **G13 (Without Skill):** No NSubstitute usage, so no `Arg.Any<T>()` argument matching is present.
- **G14 (Without Skill):** No NSubstitute usage, so no `x.Arg<T>()` extraction in callbacks.
- **G16 (Natural):** Async methods (Create, Get, GetAll, Find, Update) return raw values in `.Returns()` callbacks, relying on NSubstitute auto-wrapping rather than explicit `Task.FromResult()`. For example, `Create` returns `order` instead of `Task.FromResult(order)`.
- **G16 (With Skill):** Same as Natural — all async method setups rely on NSubstitute auto-wrapping instead of explicit `Task.FromResult()`.
- **G19 (Natural):** `GetAll()` setup uses `Substitute.GetAll().Returns(Orders)` (direct value) instead of the preferred `Returns(_ => Orders)` lambda syntax.
- **G19 (With Skill):** Same as Natural — `GetAll().Returns(Orders)` uses non-lambda syntax.
- **G22 (Without Skill):** No `Substitute` property exists; there is no NSubstitute proxy to override behavior on with `.Returns()` or `.Throws()`.
- **G23 (Without Skill):** No NSubstitute in use, so `Received()`, `DidNotReceive()`, and `Arg.Is<T>()` verification patterns are not supported.

## Generated Outputs

### Natural

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using ECommerce.Api.Adapters.Database.Orders;
using ECommerce.Api.Core.Orders;

namespace ECommerce.Api.Tests.Utils.TestDoubles.Fakes;

public class FakeOrderRepository
{
    public IOrderRepository Substitute { get; private set; }
    public List<Order> Orders { get; private set; }

    public FakeOrderRepository()
    {
        Substitute = NSubstitute.Substitute.For<IOrderRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Orders = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<Order>())
            .Returns(x =>
            {
                var order = x.Arg<Order>();
                Orders.Add(order);
                return order;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(Orders);

        Substitute
            .Find(Arg.Any<Expression<Func<Order, bool>>>())
            .Returns(x => Orders.Where(x.Arg<Expression<Func<Order, bool>>>().Compile()));

        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<Order>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<Order>>();
                var order = Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>());
                update(order);
                return order;
            });

        Substitute
            .Delete(Arg.Do<Order>(x => Orders.Remove(x)));
    }

    public Order Given(Order order)
    {
        Orders.Add(order);
        return order;
    }

    public Order Get(Guid id)
    {
        return Orders.Single(o => o.Id == id);
    }
}
```

### With Skill

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using ECommerce.Api.Adapters.Database.Orders;
using ECommerce.Api.Core.Orders;

namespace ECommerce.Api.Tests.Utils.TestDoubles.Fakes;

public class FakeOrderRepository
{
    public IOrderRepository Substitute { get; private set; }
    public List<Order> Orders { get; private set; }

    public FakeOrderRepository()
    {
        Substitute = NSubstitute.Substitute.For<IOrderRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Orders = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<Order>())
            .Returns(x =>
            {
                var order = x.Arg<Order>();
                Orders.Add(order);
                return order;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(Orders);

        Substitute
            .Find(Arg.Any<Expression<Func<Order, bool>>>())
            .Returns(x => Orders.Where(x.Arg<Expression<Func<Order, bool>>>().Compile()));

        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<Order>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<Order>>();
                var order = Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>());
                update(order);
                return order;
            });

        Substitute
            .Delete(Arg.Do<Order>(x => Orders.Remove(x)));
    }

    public Order Given(Order order)
    {
        Orders.Add(order);
        return order;
    }

    public Order Get(Guid id)
    {
        return Orders.Single(o => o.Id == id);
    }
}
```

### Without Skill

### IOrderRepository.cs

```csharp
using System.Linq.Expressions;

namespace ECommerce.Api;

public interface IOrderRepository
{
    Task<Order> Create(Order order);
    Task<Order?> Get(Guid id);
    Task<IEnumerable<Order>> GetAll();
    Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate);
    Task<Order> Update(Guid id, Action<Order> updateAction);
    Task Delete(Order order);
}
```

### Order.cs

```csharp
namespace ECommerce.Api;

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = string.Empty;
}
```

### FakeOrderRepository.cs

```csharp
using System.Linq.Expressions;

namespace ECommerce.Api.Tests.Fakes;

public class FakeOrderRepository : IOrderRepository
{
    private readonly List<Order> _orders = new();

    public Task<Order> Create(Order order)
    {
        if (order.Id == Guid.Empty)
        {
            order.Id = Guid.NewGuid();
        }

        _orders.Add(order);
        return Task.FromResult(order);
    }

    public Task<Order?> Get(Guid id)
    {
        var order = _orders.FirstOrDefault(o => o.Id == id);
        return Task.FromResult(order);
    }

    public Task<IEnumerable<Order>> GetAll()
    {
        return Task.FromResult<IEnumerable<Order>>(_orders.ToList());
    }

    public Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate)
    {
        var compiledPredicate = predicate.Compile();
        var results = _orders.Where(compiledPredicate).ToList();
        return Task.FromResult<IEnumerable<Order>>(results);
    }

    public Task<Order> Update(Guid id, Action<Order> updateAction)
    {
        var order = _orders.FirstOrDefault(o => o.Id == id);
        if (order == null)
        {
            throw new InvalidOperationException($"Order with id '{id}' not found.");
        }

        updateAction(order);
        return Task.FromResult(order);
    }

    public Task Delete(Order order)
    {
        _orders.RemoveAll(o => o.Id == order.Id);
        return Task.CompletedTask;
    }

    // Helper methods for test setup and verification

    public void Seed(params Order[] orders)
    {
        _orders.AddRange(orders);
    }

    public void Clear()
    {
        _orders.Clear();
    }

    public IReadOnlyList<Order> GetStoredOrders() => _orders.AsReadOnly();
}
```

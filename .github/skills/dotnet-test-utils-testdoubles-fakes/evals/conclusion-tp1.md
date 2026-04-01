# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a FakeOrderRepository for the IOrderRepository interface in our e-commerce .NET solution. The interface has these methods: Task<Order> Create(Order order), Task<Order?> Get(Guid id), Task<IEnumerable<Order>> GetAll(), Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate), Task<Order> Update(Guid id, Action<Order> updateAction), and void Delete(Order order). The namespace is ECommerceApi."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both skill-informed outputs achieved 94% guardrail compliance (16/17), far exceeding the 40% compliance (6/15) of the without-skill output. The skill provides clear, measurable value by enforcing the NSubstitute-based Fake pattern with proper structure, naming, and helper methods — none of which the without-skill output followed.

## Summary

- **Total guardrails evaluated:** 20
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 16/17 (94%)
- **With-skill pass rate:** 16/17 (94%)
- **Without-skill pass rate:** 6/15 (40%)
- **Guardrails uniquely enforced by skill:** G2, G5, G6, G7, G8, G9, G10, G14, G18, G19
- **Guardrails violated despite skill:** G17
- **Guardrails followed without skill:** G1, G3, G11, G12, G13, G20
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdoubles-fakes`
- **Expected selection:** `dotnet-test-utils-testdoubles-fakes` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly requests a "FakeOrderRepository" wrapping an `IOrderRepository` interface, which directly matches the skill's description of generating Fake test doubles for outgoing ports. No other skill in the workspace covers this pattern — the runner correctly identified the match.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Fake class must be named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Class must expose a `Substitute` property typed as the port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Repository Fakes must maintain an in-memory `List<T>` collection | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Service Fakes typically do NOT maintain in-memory collections | Structure | N/A | N/A | N/A | N/A |
| G5 | Constructor must initialize substitute using `Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `Initialise()` must reset collection to empty using `[]` syntax | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | `Initialise()` must call `Substitute.ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` must set up default behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Mutating methods must update collection using `Arg.Any<T>()` and `x.Arg<T>()` pattern | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Query methods must return from in-memory collection using LINQ methods | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G12 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G13 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | Repository Fakes must provide `Given(entity)` and `Get(Guid id)` helper methods | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Service Fakes typically only need default behavior setup — no helper methods | Structure | N/A | N/A | N/A | N/A |
| G16 | Fakes must integrate into test fixtures via WebApplicationFactory / `ConfigureTestServices` | Architecture | N/A | N/A | N/A | N/A |
| G17 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ❌ Fail | ❌ Fail | N/A | None |
| G18 | Use `Arg.Any<T>()` in `Initialise()` for flexible defaults | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G19 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Fakes replace outgoing ports (interfaces) in hexagonal architecture | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |

### Guardrail Failure Details

- **G2:** Class must expose a `Substitute` property typed as the port interface — expected a public `IOrderRepository Substitute` property wrapping an NSubstitute proxy.
    - **(Without Skill):** The class directly implements `IOrderRepository` instead of wrapping an NSubstitute `Substitute` property. There is no `Substitute` property at all.

- **G5:** Constructor must initialize substitute using `NSubstitute.Substitute.For<T>()` and call an `Initialise()` method — expected constructor to create an NSubstitute proxy and delegate to `Initialise()`.
    - **(Without Skill):** The constructor is implicit (default). No `NSubstitute.Substitute.For<T>()` call, no `Initialise()` method exists or is called.

- **G6:** Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` — expected both NSubstitute-related using directives.
    - **(Without Skill):** Neither `using NSubstitute;` nor `using NSubstitute.ClearExtensions;` is present. The output uses no NSubstitute at all.

- **G7:** `Initialise()` must reset the in-memory collection to an empty collection using `[]` syntax — expected an `Initialise()` method with `Orders = [];`.
    - **(Without Skill):** No `Initialise()` method exists. The list is initialized once as `new()` in the field declaration and never reset.

- **G8:** `Initialise()` must call `Substitute.ClearSubstitute()` to reset NSubstitute state — expected `Substitute.ClearSubstitute()` call.
    - **(Without Skill):** No `Initialise()` method and no NSubstitute usage, so no `ClearSubstitute()` call.

- **G9:** `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` — expected NSubstitute behavior configuration in `Initialise()`.
    - **(Without Skill):** No NSubstitute usage. Methods are implemented directly instead of being configured via `.Returns()`.

- **G10:** Mutating methods must update the in-memory collection using `Arg.Any<T>()` and `x.Arg<T>()` pattern — expected NSubstitute argument matchers for Create, Update, and Delete setup.
    - **(Without Skill):** Mutating methods are directly implemented. No `Arg.Any<T>()` or `x.Arg<T>()` patterns are used.

- **G14:** Repository Fakes must provide `Given(entity)` and `Get(Guid id)` helper methods — expected `Given(Order order)` and `Get(Guid id)` methods.
    - **(Without Skill):** The output provides `Seed(Order order)` and `Contains(Guid id)` instead. The method names and signatures do not match the required `Given` and `Get` conventions.

- **G17:** Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` — expected all `.Returns()` calls to use lambda syntax.
    - **(Natural):** The `GetAll()` setup uses `.Returns(Orders)` without a lambda instead of `.Returns(_ => Orders)`.
    - **(With Skill):** Same as Natural — `GetAll()` setup uses `.Returns(Orders)` without a lambda.

- **G19:** Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` pattern — expected `ECommerceApi.Tests.Utils.TestDoubles.Fakes`.
    - **(Without Skill):** Uses `ECommerceApi.Tests.Fakes` instead of the required `ECommerceApi.Tests.Utils.TestDoubles.Fakes` pattern.

## Generated Outputs
### Natural

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using ECommerceApi.Core.Orders;

namespace ECommerceApi.Tests.Utils.TestDoubles.Fakes;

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
using ECommerceApi.Adapters.Database.Orders;
using ECommerceApi.Core.Orders;

namespace ECommerceApi.Tests.Utils.TestDoubles.Fakes;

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

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using System.Threading.Tasks;
using ECommerceApi;

namespace ECommerceApi.Tests.Fakes
{
    public class FakeOrderRepository : IOrderRepository
    {
        private readonly List<Order> _orders = new();

        public Task<Order> Create(Order order)
        {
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

        public void Delete(Order order)
        {
            _orders.Remove(order);
        }

        // Helper methods for test setup and verification

        public void Seed(Order order)
        {
            _orders.Add(order);
        }

        public void SeedMany(IEnumerable<Order> orders)
        {
            _orders.AddRange(orders);
        }

        public void Clear()
        {
            _orders.Clear();
        }

        public int Count => _orders.Count;

        public bool Contains(Guid id) => _orders.Any(o => o.Id == id);
    }
}
```

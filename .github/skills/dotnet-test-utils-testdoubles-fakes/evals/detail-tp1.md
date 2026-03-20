## Detail: TP1 — `Repository Fake for IOrderRepository`

### Test Prompt

"Create a Fake for the IOrderRepository interface. It has these methods: Create(Order order), Get(Guid id), GetAll(), Find(Expression<Func<Order, bool>> predicate), Update(Guid id, Action<Order> updateAction), and Delete(Order order). All methods are async and return Task<T>."

### Generated Output (With Skill)

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;

namespace Tests.Utils.TestDoubles.Fakes;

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 21/21 (100%)
- **Without-skill pass rate:** 2/21 (10%)
- **Guardrails uniquely enforced by the skill:** G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20
- **Guardrails violated despite the skill:** None

The skill achieved a 100% pass rate versus only 10% without it, demonstrating overwhelming impact. The without-skill output produced a fundamentally different architecture — a direct interface implementation rather than an NSubstitute-backed wrapper — violating the core design pattern the skill prescribes. Every structural, naming, required-element, and code-style guardrail unique to the skill's NSubstitute-wrapper pattern was correctly followed only when the skill was active.

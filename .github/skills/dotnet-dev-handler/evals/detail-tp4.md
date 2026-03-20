## Detail: TP4 — `HTTP controller for Order entity`

### Test Prompt

"Create an HTTP controller for the Order entity with POST, PUT, GET, and DELETE endpoints. The controller should inject the corresponding handler interfaces, map HTTP status codes, and follow RESTful conventions."

### Generated Output (With Skill)

### Handler Interfaces and Implementations

Following the handler skill's naming conventions, structure, operation order, and patterns for the Order entity.

#### Namespace / Location

All handlers are placed in `<SolutionName>.Core.Orders.Handlers`.

---

#### IOrderCreateHandler / OrderCreateHandler

```csharp
namespace OrderApi.Core.Orders.Handlers;

public interface IOrderCreateHandler
{
    Task<Order> HandleAsync(User currentUser, OrderCreateDto dto);
}

public class OrderCreateHandler(
    IOrderRepository orderRepository,
    IUserAuthorizationService authorizationService)
    : IOrderCreateHandler
{
    public async Task<Order> HandleAsync(User currentUser, OrderCreateDto dto)
    {
        var order = dto.ToOrder();

        // 1. Authorization check first
        if (!authorizationService.HasAccess(currentUser, order.ProfileId))
            throw UserException.Forbidden();

        // 2. Create and persist
        var result = orderRepository.Create(order);
        orderRepository.SaveChanges();

        return result;
    }
}
```

---

#### IOrderPutHandler / OrderCreateOrUpdateHandler

```csharp
namespace OrderApi.Core.Orders.Handlers;

public interface IOrderPutHandler
{
    Task<Order> HandleAsync(User currentUser, Guid resourceId, OrderPutDto dto);
}

public class OrderCreateOrUpdateHandler(
    IOrderRepository orderRepository,
    IUserAuthorizationService authorizationService)
    : IOrderPutHandler
{
    public async Task<Order> HandleAsync(User currentUser, Guid resourceId, OrderPutDto dto)
    {
        // 1. Authorization check first
        if (!authorizationService.HasAccess(currentUser, dto.ProfileId))
            throw UserException.Forbidden();

        // 2. ID mismatch validation
        if (resourceId != dto.Id)
            throw UserException.BadRequest("Mismatch between resource ID in URI and request body");

        // 3. Check if resource exists
        var original = orderRepository.Get(resourceId);

        if (original == null)
        {
            // Create new resource
            var newOrder = dto.ToNewOrder();
            var created = orderRepository.Create(newOrder);
            orderRepository.SaveChanges();
            return created;
        }

        // 4. Additional validation for updates (e.g., prevent ownership change)
        if (original.ProfileId != dto.ProfileId)
            throw UserException.Forbidden();

        // 5. Update existing resource
        var result = orderRepository.Update(resourceId, x => dto.ToOrder(x));
        orderRepository.SaveChanges();

        return result;
    }
}
```

---

#### IOrderGetHandler / OrderGetAllHandler

```csharp
namespace OrderApi.Core.Orders.Handlers;

public interface IOrderGetHandler
{
    Task<IEnumerable<Order>> HandleAsync(User currentUser);
}

public class OrderGetAllHandler(
    IOrderRepository orderRepository,
    IUserAuthorizationService authorizationService)
    : IOrderGetHandler
{
    public async Task<IEnumerable<Order>> HandleAsync(User currentUser)
    {
        return orderRepository.Find(x => authorizationService.HasAccess(currentUser, x.ProfileId));
    }
}
```

---

#### IOrderGetByIdHandler / OrderGetByIdHandler

```csharp
namespace OrderApi.Core.Orders.Handlers;

public interface IOrderGetByIdHandler
{
    Task<Order> HandleAsync(User currentUser, Guid resourceId);
}

public class OrderGetByIdHandler(
    IOrderRepository orderRepository,
    IUserAuthorizationService authorizationService)
    : IOrderGetByIdHandler
{
    public async Task<Order> HandleAsync(User currentUser, Guid resourceId)
    {
        // 1. Get the resource
        var order = orderRepository.Get(resourceId);
        if (order is null)
            throw UserException.NotFound();

        // 2. Authorization check
        if (!authorizationService.HasAccess(currentUser, order.ProfileId))
            throw UserException.Forbidden();

        return order;
    }
}
```

---

#### IOrderDeleteHandler / OrderDeleteHandler

```csharp
namespace OrderApi.Core.Orders.Handlers;

public interface IOrderDeleteHandler
{
    Task HandleAsync(User currentUser, Guid resourceId);
}

public class OrderDeleteHandler(
    IOrderRepository orderRepository,
    IOrderItemRepository orderItemRepository,
    IUserAuthorizationService authorizationService)
    : IOrderDeleteHandler
{
    public async Task HandleAsync(User currentUser, Guid resourceId)
    {
        // 1. Get the resource
        var order = orderRepository.Get(resourceId);

        // 2. Silently succeed if not found (idempotent delete)
        if (order is null)
            return;

        // 3. Authorization check
        if (!authorizationService.HasAccess(currentUser, order.ProfileId))
            return;

        // 4. Check for related entities (business rule)
        var orderItems = orderItemRepository.Find(x => x.OrderId == resourceId).ToList();
        if (orderItems.Count > 0)
            throw UserException.UnprocessableEntity("Cannot delete order with related order items");

        // 5. Delete and persist
        orderRepository.Delete(order);
        orderRepository.SaveChanges();
    }
}
```

---

### Controller Integration (Section 12 of the Skill)

The controller injects handler interfaces and delegates all business logic to the handlers.
Handlers are called from the controller; handler exceptions bubble up to exception middleware.

```csharp
namespace OrderApi.Api.Controllers;

[ApiController]
[Route("api/orders")]
public class OrderController(
    IOrderCreateHandler createHandler,
    IOrderPutHandler putHandler,
    IOrderGetHandler getHandler,
    IOrderGetByIdHandler getByIdHandler,
    IOrderDeleteHandler deleteHandler) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Create([FromBody] OrderCreateDto dto)
    {
        var currentUser = HttpContext.GetUser();
        var result = await createHandler.HandleAsync(currentUser, dto);
        return Created($"/api/orders/{result.Id}", result);
    }

    [HttpPut("{id}")]
    public async Task<IActionResult> Put(Guid id, [FromBody] OrderPutDto dto)
    {
        var currentUser = HttpContext.GetUser();
        var result = await putHandler.HandleAsync(currentUser, id, dto);
        return Ok(result);
    }

    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var currentUser = HttpContext.GetUser();
        var result = await getHandler.HandleAsync(currentUser);
        return Ok(result);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(Guid id)
    {
        var currentUser = HttpContext.GetUser();
        var result = await getByIdHandler.HandleAsync(currentUser, id);
        return Ok(result);
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(Guid id)
    {
        var currentUser = HttpContext.GetUser();
        await deleteHandler.HandleAsync(currentUser, id);
        return NoContent();
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **With-skill pass rate:** 25/26 (96%)
- **Without-skill pass rate:** 6/26 (23%)
- **Guardrails uniquely enforced by the skill:** G1, G2, G3, G5, G6, G8, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G22, G23
- **Guardrails violated despite the skill:** G26 (private helper methods for validation — Create handler had no external validation requiring a helper)

The skill dramatically improved guardrail compliance from 23% to 96%. The with-skill output correctly followed handler naming conventions (`I<Entity><Action>Handler`), used primary constructors, included `User currentUser` in all signatures, applied `UserException` domain exceptions, followed the prescribed operation order, and implemented idiomatic patterns like idempotent delete and PUT create-or-update semantics. The without-skill output used generic naming (`ICreateOrderHandler`), traditional constructors, lacked authorization, and omitted nearly all domain-specific patterns.

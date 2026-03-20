## Detail: TP1 — `POST /api/orders/ create`

### Test Prompt

"Write unit integration tests for the POST /api/orders/ endpoint that creates a new order. The handler uses IOrderRepository and IPaymentService. Include tests for successful creation, missing required fields, unauthorized access, and repository errors."

### Generated Output (With Skill)

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using OrderApi.Core.Orders;
using OrderApi.Tests.Utils;
using OrderApi.Tests.Utils.TestData.Builders;
using OrderApi.Tests.Utils.Validation;

namespace OrderApi.Tests.Unit.Integration.Orders;

[Collection(ApiCollectionFixture.Identifier)]
public class Order_Create
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    public Order_Create(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeOrderRepository.Initialise();
        _fixture.FakePaymentService.Initialise();

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/orders/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.User.ToString());
    }

    [Fact]
    public async Task Post_Order_CreatesOrder()
    {
        // Arrange
        var request = OrderCreateDtoBuilder.Random.Build();

        _fixture.FakePaymentService.Substitute
            .ProcessPayment(Arg.Any<string>(), Arg.Any<decimal>())
            .Returns(true);

        // Act
        var response = await _requestHelper.PostAsync<Order>(request, HttpStatusCode.OK);

        // Assert
        var createdOrder = _fixture.FakeOrderRepository.Get(response.Id);

        await _fixture.FakePaymentService.Substitute
            .Received(1).ProcessPayment(request.PaymentMethod, request.TotalAmount);
        _fixture.FakeOrderRepository.Substitute
            .Received(1).Create(Arg.Is<Order>(x => x.ValidateContent(request)));

        response.Should().BeEquivalentTo(createdOrder);
    }

    [Fact]
    public async Task Post_Order_WithoutRequiredProperties_ReturnsBadRequest()
    {
        // Arrange
        var request = new {};

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakeOrderRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Order>());
        await _fixture.FakePaymentService.Substitute
            .DidNotReceive().ProcessPayment(Arg.Any<string>(), Arg.Any<decimal>());

        response.ValidateContains("CustomerName", "The CustomerName field is required.");
        response.ValidateContains("TotalAmount", "The TotalAmount field is required.");
        response.ValidateContains("PaymentMethod", "The PaymentMethod field is required.");
    }

    [Fact]
    public async Task Post_Order_WithInvalidPayment_ReturnsBadRequest()
    {
        // Arrange
        var request = OrderCreateDtoBuilder.Random.Build();

        _fixture.FakePaymentService.Substitute
            .ProcessPayment(Arg.Any<string>(), Arg.Any<decimal>())
            .Returns(false);

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        await _fixture.FakePaymentService.Substitute
            .Received(1).ProcessPayment(request.PaymentMethod, request.TotalAmount);
        _fixture.FakeOrderRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Order>());

        response.ValidateBadRequest($"Payment processing failed for method {request.PaymentMethod}");
    }

    [Fact]
    public async Task Post_Order_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        var request = OrderCreateDtoBuilder.Random.Build();

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeOrderRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Order>());
        await _fixture.FakePaymentService.Substitute
            .DidNotReceive().ProcessPayment(Arg.Any<string>(), Arg.Any<decimal>());
    }

    [Fact]
    public async Task Post_Order_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        var request = OrderCreateDtoBuilder.Random.Build();

        _fixture.FakePaymentService.Substitute
            .ProcessPayment(Arg.Any<string>(), Arg.Any<decimal>())
            .Returns(true);

        _fixture.FakeOrderRepository.Substitute
            .Create(Arg.Any<Order>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Post_Order_PaymentServiceError_ReturnsInternalServerError()
    {
        // Arrange
        var request = OrderCreateDtoBuilder.Random.Build();

        _fixture.FakePaymentService.Substitute
            .ProcessPayment(Arg.Any<string>(), Arg.Any<decimal>())
            .Throws(new Exception("Payment service unavailable"));

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.InternalServerError);

        // Assert
        _fixture.FakeOrderRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Order>());
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 22/22 (100%)
- **Without-skill pass rate:** 5/22 (23%)
- **Guardrails uniquely enforced by the skill:** G1 (namespace/folder), G2 (class naming), G3 (method naming), G4 (collection attribute), G5 (constructor parameters), G6 (field structure), G7 (Fake Initialise), G8 (RequestHelper init), G9 (AuthorizeHttpClient), G10 (RequestHelper for HTTP), G11 (HttpStatusCode in request), G12 (TestDataBuilders), G14 (NSubstitute via Substitute), G15 (validation extension methods), G16 (Received/DidNotReceive), G18 (no inline data), G20 (required usings), G22 (ValidateContent in Arg.Is), G23 (RemoveAuthorization)
- **Guardrails violated despite the skill:** None

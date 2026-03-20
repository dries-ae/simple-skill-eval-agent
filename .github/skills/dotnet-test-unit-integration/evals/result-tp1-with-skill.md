# Test Prompt Result

## Metadata
- **Test Prompt:** "Write unit integration tests for the POST /api/orders/ endpoint that creates a new order. The handler uses IOrderRepository and IPaymentService. Include tests for successful creation, missing required fields, unauthorized access, and repository errors."
- **Mode:** With Skill
- **Skill:** `dotnet-test-unit-integration`
- **Generated at:** March 20, 2026

## Generated Output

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

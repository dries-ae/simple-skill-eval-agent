# Test Prompt Result

## Metadata
- **Test Prompt:** "I already have the FakeProductRepository and ProductBuilder in my ECommerceApi project. How would I write the full test class for GET /api/products/{id}? The endpoint is accessible to both Admin and Customer roles, and it should return a 404 when the product doesn't exist and a 403 when a Customer tries to access another tenant's product."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-unit-integration`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** 2026-03-26

## Skill Selection Reasoning

The prompt asks for a "full test class" for a specific HTTP GET endpoint (`GET /api/products/{id}`), mentions existing test infrastructure (FakeProductRepository, ProductBuilder), and describes expected HTTP status code behaviors (404, 403). This directly aligns with **dotnet-test-unit-integration**, which provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters architecture, leveraging an ApiFixture with WebApplicationFactory, Fake implementations of outgoing ports, and RequestHelper for HTTP operations. Other skills considered:
- `dotnet-dev-http-controller` — about building the controller, not testing it.
- `dotnet-dev-handler` — about building handler logic, not testing it.
- `dotnet-test-utils-testdata-builders` — the prompt says ProductBuilder already exists.
- `dotnet-test-utils-testdoubles-fakes` — the prompt says FakeProductRepository already exists.
- `dotnet-test-utils-validation-methods` — could be tangentially relevant but the primary need is the test class itself.

The best match is `dotnet-test-unit-integration`.

## Generated Output

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using ECommerceApi.Core.Products;
using ECommerceApi.Tests.Utils;
using ECommerceApi.Tests.Utils.TestData.Builders;
using ECommerceApi.Tests.Utils.Validation;

namespace ECommerceApi.Tests.Unit.Integration.Products;

[Collection(ApiCollectionFixture.Identifier)]
public class Product_GetById
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    private readonly Product _givenProduct;

    public Product_GetById(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeProductRepository.Initialise();

        _givenProduct = _fixture.FakeProductRepository
            .Given(ProductBuilder.Random.Build());

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/products/");
        _requestHelper.AuthorizeHttpClient(_givenProduct.TenantId, UserRole.Admin.ToString());
    }

    [Fact]
    public async Task Get_Product_AsAdmin_ReturnsProduct()
    {
        // Act
        var response = await _requestHelper.GetAsync<Product>(_givenProduct.Id, HttpStatusCode.OK);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .Received(1).Get(_givenProduct.Id);

        response.Should().BeEquivalentTo(_givenProduct);
    }

    [Fact]
    public async Task Get_Product_AsCustomer_ReturnsProduct()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(_givenProduct.TenantId, UserRole.Customer.ToString());

        // Act
        var response = await _requestHelper.GetAsync<Product>(_givenProduct.Id, HttpStatusCode.OK);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .Received(1).Get(_givenProduct.Id);

        response.Should().BeEquivalentTo(_givenProduct);
    }

    [Fact]
    public async Task Get_Product_ForUnknownId_ReturnsNotFound()
    {
        // Arrange
        var unknownId = Guid.NewGuid();

        _fixture.FakeProductRepository.Substitute
            .Get(unknownId)
            .ReturnsNull();

        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(unknownId, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .Received(1).Get(unknownId);

        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"GET /api/products/{unknownId}");
    }

    [Fact]
    public async Task Get_Product_AsCustomerForDifferentTenant_ReturnsForbidden()
    {
        // Arrange
        var differentTenantId = Guid.NewGuid();
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(differentTenantId, UserRole.Customer.ToString());

        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenProduct.Id, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .Received(1).Get(_givenProduct.Id);

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"GET /api/products/{_givenProduct.Id}");
    }

    [Fact]
    public async Task Get_Product_ForInvalidId_ReturnsNotFound()
    {
        // Act
        await _requestHelper.GetAsync("InvalidId", HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .DidNotReceive().Get(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Get_Product_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();

        // Act
        await _requestHelper.GetAsync(_givenProduct.Id, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .DidNotReceive().Get(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Get_Product_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        _fixture.FakeProductRepository.Substitute
            .Get(Arg.Any<Guid>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.GetAsync(_givenProduct.Id, HttpStatusCode.InternalServerError);
    }
}
```

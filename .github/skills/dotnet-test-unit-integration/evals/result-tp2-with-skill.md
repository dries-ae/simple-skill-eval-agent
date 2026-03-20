# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate the unit integration test class for GET /api/products/{id}. The endpoint requires authentication and uses FakeProductRepository. Make sure to test not found, forbidden for different users, and internal server error scenarios."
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
using ProductApi.Core.Products;
using ProductApi.Tests.Utils;
using ProductApi.Tests.Utils.TestData.Builders;
using ProductApi.Tests.Utils.Validation;

namespace ProductApi.Tests.Unit.Integration.Products;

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
        _requestHelper.AuthorizeHttpClient(_givenProduct.OwnerId);
    }

    [Fact]
    public async Task GetById_Product_ReturnsProduct()
    {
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
        _fixture.FakeProductRepository.Substitute
            .Get(Arg.Any<Guid>())
            .ReturnsNull();

        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenProduct.Id, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .Received(1).Get(_givenProduct.Id);

        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"GET /api/products/{_givenProduct.Id}");
    }

    [Fact]
    public async Task Get_Product_ForInvalidId_ReturnsNotFound()
    {
        // Act
        await _requestHelper.GetAsync("InvalidId", HttpStatusCode.NotFound);

        // Assert - repository should not be called for invalid GUID format
        _fixture.FakeProductRepository.Substitute
            .DidNotReceive().Get(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Get_Product_ReturnsInternalServerError()
    {
        // Arrange
        _fixture.FakeProductRepository.Substitute
            .Get(Arg.Any<Guid>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.GetAsync(_givenProduct.Id, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task GetById_Product_WithoutAuthentication_ReturnsUnauthorized()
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
    public async Task GetById_Product_ForDifferentUser_ReturnsForbidden()
    {
        // Arrange
        var differentUserId = Guid.NewGuid();
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(differentUserId);

        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenProduct.Id, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeProductRepository.Substitute
            .Received(1).Get(_givenProduct.Id);

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"GET /api/products/{_givenProduct.Id}");
    }
}
```

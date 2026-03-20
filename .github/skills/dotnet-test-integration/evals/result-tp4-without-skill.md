# Test Prompt Result

## Metadata
- **Test Prompt:** "Write tests for the POST /api/products endpoint. The test should send an HTTP request to create a product, verify the response returns 201 Created with the correct body, and check that a subsequent GET /api/products/{id} returns the created product."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;

namespace MyApi.Tests.Integration;

public class CreateProductTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public CreateProductTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task PostProduct_ReturnsCreatedWithCorrectBody()
    {
        // Arrange
        var request = new
        {
            Name = "Test Product",
            Description = "A test product description",
            Price = 29.99m,
            Category = "Electronics"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/products", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);

        var createdProduct = await response.Content.ReadFromJsonAsync<ProductResponse>();
        createdProduct.Should().NotBeNull();
        createdProduct!.Name.Should().Be(request.Name);
        createdProduct.Description.Should().Be(request.Description);
        createdProduct.Price.Should().Be(request.Price);
        createdProduct.Category.Should().Be(request.Category);
        createdProduct.Id.Should().NotBeEmpty();

        response.Headers.Location.Should().NotBeNull();
    }

    [Fact]
    public async Task PostProduct_ThenGetById_ReturnsCreatedProduct()
    {
        // Arrange
        var request = new
        {
            Name = "Retrievable Product",
            Description = "This product should be retrievable after creation",
            Price = 49.95m,
            Category = "Books"
        };

        // Act - Create
        var createResponse = await _client.PostAsJsonAsync("/api/products", request);
        createResponse.StatusCode.Should().Be(HttpStatusCode.Created);

        var createdProduct = await createResponse.Content.ReadFromJsonAsync<ProductResponse>();
        createdProduct.Should().NotBeNull();

        // Act - Get
        var getResponse = await _client.GetAsync($"/api/products/{createdProduct!.Id}");

        // Assert
        getResponse.StatusCode.Should().Be(HttpStatusCode.OK);

        var retrievedProduct = await getResponse.Content.ReadFromJsonAsync<ProductResponse>();
        retrievedProduct.Should().NotBeNull();
        retrievedProduct!.Id.Should().Be(createdProduct.Id);
        retrievedProduct.Name.Should().Be(request.Name);
        retrievedProduct.Description.Should().Be(request.Description);
        retrievedProduct.Price.Should().Be(request.Price);
        retrievedProduct.Category.Should().Be(request.Category);
    }
}

public class ProductResponse
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
}
```

# Test Prompt Result

## Metadata
- **Test Prompt:** "I already have the FakeProductRepository and ProductBuilder in my ECommerceApi project. How would I write the full test class for GET /api/products/{id}? The endpoint is accessible to both Admin and Customer roles, and it should return a 404 when the product doesn't exist and a 403 when a Customer tries to access another tenant's product."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 26, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace ECommerceApi.Tests;

public class GetProductByIdTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly FakeProductRepository _fakeProductRepository;

    public GetProductByIdTests(WebApplicationFactory<Program> factory)
    {
        _fakeProductRepository = new FakeProductRepository();

        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Remove the real repository registration and replace with fake
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(IProductRepository));
                if (descriptor != null)
                    services.Remove(descriptor);

                services.AddSingleton<IProductRepository>(_fakeProductRepository);
            });
        });
    }

    private HttpClient CreateClientWithRole(string role, Guid tenantId)
    {
        var client = _factory.CreateClient();
        // Set authentication headers or use a test auth handler
        // This assumes a test authentication scheme is configured
        client.DefaultRequestHeaders.Add("X-Test-Role", role);
        client.DefaultRequestHeaders.Add("X-Test-TenantId", tenantId.ToString());
        return client;
    }

    [Fact]
    public async Task GetProductById_AsAdmin_ReturnsProduct()
    {
        // Arrange
        var tenantId = Guid.NewGuid();
        var product = new ProductBuilder()
            .WithId(Guid.NewGuid())
            .WithTenantId(tenantId)
            .WithName("Test Product")
            .WithPrice(29.99m)
            .Build();

        _fakeProductRepository.Add(product);

        var client = CreateClientWithRole("Admin", tenantId);

        // Act
        var response = await client.GetAsync($"/api/products/{product.Id}");

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);

        var returnedProduct = await response.Content.ReadFromJsonAsync<ProductDto>();
        Assert.NotNull(returnedProduct);
        Assert.Equal(product.Id, returnedProduct.Id);
        Assert.Equal(product.Name, returnedProduct.Name);
        Assert.Equal(product.Price, returnedProduct.Price);
    }

    [Fact]
    public async Task GetProductById_AsCustomer_WithSameTenant_ReturnsProduct()
    {
        // Arrange
        var tenantId = Guid.NewGuid();
        var product = new ProductBuilder()
            .WithId(Guid.NewGuid())
            .WithTenantId(tenantId)
            .WithName("Customer Product")
            .WithPrice(19.99m)
            .Build();

        _fakeProductRepository.Add(product);

        var client = CreateClientWithRole("Customer", tenantId);

        // Act
        var response = await client.GetAsync($"/api/products/{product.Id}");

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);

        var returnedProduct = await response.Content.ReadFromJsonAsync<ProductDto>();
        Assert.NotNull(returnedProduct);
        Assert.Equal(product.Id, returnedProduct.Id);
    }

    [Fact]
    public async Task GetProductById_ProductDoesNotExist_Returns404()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();
        var tenantId = Guid.NewGuid();
        var client = CreateClientWithRole("Admin", tenantId);

        // Act
        var response = await client.GetAsync($"/api/products/{nonExistentId}");

        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    [Fact]
    public async Task GetProductById_AsCustomer_DifferentTenant_Returns403()
    {
        // Arrange
        var productTenantId = Guid.NewGuid();
        var customerTenantId = Guid.NewGuid();

        var product = new ProductBuilder()
            .WithId(Guid.NewGuid())
            .WithTenantId(productTenantId)
            .WithName("Other Tenant Product")
            .WithPrice(49.99m)
            .Build();

        _fakeProductRepository.Add(product);

        var client = CreateClientWithRole("Customer", customerTenantId);

        // Act
        var response = await client.GetAsync($"/api/products/{product.Id}");

        // Assert
        Assert.Equal(HttpStatusCode.Forbidden, response.StatusCode);
    }

    [Fact]
    public async Task GetProductById_AsAdmin_DifferentTenant_ReturnsProduct()
    {
        // Arrange
        var productTenantId = Guid.NewGuid();
        var adminTenantId = Guid.NewGuid();

        var product = new ProductBuilder()
            .WithId(Guid.NewGuid())
            .WithTenantId(productTenantId)
            .WithName("Cross Tenant Product")
            .WithPrice(39.99m)
            .Build();

        _fakeProductRepository.Add(product);

        var client = CreateClientWithRole("Admin", adminTenantId);

        // Act
        var response = await client.GetAsync($"/api/products/{product.Id}");

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    }

    [Fact]
    public async Task GetProductById_Unauthenticated_Returns401()
    {
        // Arrange
        var productId = Guid.NewGuid();
        var client = _factory.CreateClient();

        // Act
        var response = await client.GetAsync($"/api/products/{productId}");

        // Assert
        Assert.Equal(HttpStatusCode.Unauthorized, response.StatusCode);
    }
}
```

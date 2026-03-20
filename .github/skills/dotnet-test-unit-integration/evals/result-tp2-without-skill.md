# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate the unit integration test class for GET /api/products/{id}. The endpoint requires authentication and uses FakeProductRepository. Make sure to test not found, forbidden for different users, and internal server error scenarios."
- **Mode:** Without Skill
- **Skill:** N/A
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace MyApp.Tests.Integration.Products;

public class GetProductByIdTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;
    private readonly FakeProductRepository _fakeProductRepository;

    public GetProductByIdTests(WebApplicationFactory<Program> factory)
    {
        _fakeProductRepository = new FakeProductRepository();

        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                services.AddSingleton<IProductRepository>(_fakeProductRepository);
            });
        });

        _client = _factory.CreateClient();
    }

    private void SetAuthToken(string role = "Admin", string userId = "user-1")
    {
        var token = TestTokenGenerator.GenerateToken(userId, role);
        _client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);
    }

    [Fact]
    public async Task GetProductById_ReturnsProduct_WhenProductExists()
    {
        // Arrange
        var productId = Guid.NewGuid();
        var product = new Product
        {
            Id = productId,
            Name = "Test Product",
            Price = 19.99m,
            Description = "A test product"
        };
        _fakeProductRepository.AddProduct(product);
        SetAuthToken();

        // Act
        var response = await _client.GetAsync($"/api/products/{productId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var result = await response.Content.ReadFromJsonAsync<ProductResponse>();
        result.Should().NotBeNull();
        result!.Id.Should().Be(productId);
        result.Name.Should().Be("Test Product");
        result.Price.Should().Be(19.99m);
    }

    [Fact]
    public async Task GetProductById_ReturnsNotFound_WhenProductDoesNotExist()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();
        SetAuthToken();

        // Act
        var response = await _client.GetAsync($"/api/products/{nonExistentId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);
    }

    [Fact]
    public async Task GetProductById_ReturnsUnauthorized_WhenNoTokenProvided()
    {
        // Arrange
        var productId = Guid.NewGuid();
        _client.DefaultRequestHeaders.Authorization = null;

        // Act
        var response = await _client.GetAsync($"/api/products/{productId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task GetProductById_ReturnsForbidden_WhenUserHasNoAccess()
    {
        // Arrange
        var productId = Guid.NewGuid();
        var product = new Product
        {
            Id = productId,
            Name = "Restricted Product",
            Price = 99.99m,
            Description = "A restricted product"
        };
        _fakeProductRepository.AddProduct(product);
        SetAuthToken(role: "Guest", userId: "user-no-access");

        // Act
        var response = await _client.GetAsync($"/api/products/{productId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
    }

    [Theory]
    [InlineData("Viewer", "viewer-user-1")]
    [InlineData("ExternalPartner", "partner-user-1")]
    public async Task GetProductById_ReturnsForbidden_ForUnauthorizedRoles(string role, string userId)
    {
        // Arrange
        var productId = Guid.NewGuid();
        var product = new Product
        {
            Id = productId,
            Name = "Some Product",
            Price = 10.00m,
            Description = "Some description"
        };
        _fakeProductRepository.AddProduct(product);
        SetAuthToken(role: role, userId: userId);

        // Act
        var response = await _client.GetAsync($"/api/products/{productId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
    }

    [Fact]
    public async Task GetProductById_ReturnsInternalServerError_WhenRepositoryThrows()
    {
        // Arrange
        var productId = Guid.NewGuid();
        _fakeProductRepository.SetupException(new Exception("Database connection failed"));
        SetAuthToken();

        // Act
        var response = await _client.GetAsync($"/api/products/{productId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.InternalServerError);
    }
}

public class FakeProductRepository : IProductRepository
{
    private readonly Dictionary<Guid, Product> _products = new();
    private Exception? _exception;

    public void AddProduct(Product product)
    {
        _products[product.Id] = product;
    }

    public void SetupException(Exception exception)
    {
        _exception = exception;
    }

    public Task<Product?> GetByIdAsync(Guid id)
    {
        if (_exception is not null)
            throw _exception;

        _products.TryGetValue(id, out var product);
        return Task.FromResult(product);
    }
}

public static class TestTokenGenerator
{
    public static string GenerateToken(string userId, string role)
    {
        var claims = new[]
        {
            new System.Security.Claims.Claim("sub", userId),
            new System.Security.Claims.Claim("role", role)
        };

        var key = new Microsoft.IdentityModel.Tokens.SymmetricSecurityKey(
            System.Text.Encoding.UTF8.GetBytes("super-secret-test-key-that-is-long-enough-for-hmac"));
        var creds = new Microsoft.IdentityModel.Tokens.SigningCredentials(
            key, Microsoft.IdentityModel.Tokens.SecurityAlgorithms.HmacSha256);

        var token = new System.IdentityModel.Tokens.Jwt.JwtSecurityToken(
            issuer: "test-issuer",
            audience: "test-audience",
            claims: claims,
            expires: DateTime.UtcNow.AddHours(1),
            signingCredentials: creds);

        return new System.IdentityModel.Tokens.Jwt.JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I already have the FakeProductRepository and ProductBuilder in my ECommerceApi project. How would I write the full test class for GET /api/products/{id}? The endpoint is accessible to both Admin and Customer roles, and it should return a 404 when the product doesn't exist and a 403 when a Customer tries to access another tenant's product."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both the natural and with-skill outputs achieved 88% guardrail compliance (15/17), compared to only 12% (2/17) for the without-skill output. The skill uniquely enforces 13 guardrails covering class naming, constructor patterns, Fake initialization, RequestHelper usage, validation extensions, interaction verification, builder patterns, and namespace conventions — demonstrating a 76 percentage-point improvement over the without-skill baseline.

## Summary

- **Total guardrails evaluated:** 19 (17 applicable, 2 N/A)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 15/17 (88%)
- **With-skill pass rate:** 15/17 (88%)
- **Without-skill pass rate:** 2/17 (12%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G5, G6, G7, G8, G10, G12, G13, G14, G17, G19
- **Guardrails violated despite skill:** G15 (missing explicit bad request scenario), G16 (missing wrong role 403 test)
- **Guardrails followed without skill:** G9 (AAA pattern), G11 (no direct FluentAssertions misuse)
- **Natural vs with-skill alignment:** 100% (17/17 applicable guardrails agree)

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-unit-integration`
- **Expected selection:** `dotnet-test-unit-integration` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt asks for a "full test class" for a specific HTTP GET endpoint with existing test infrastructure (FakeProductRepository, ProductBuilder), and describes expected HTTP status code behaviors (404, 403). This directly aligns with the skill's purpose of implementing unit integration tests for .NET APIs using ApiFixture, Fakes, and RequestHelper.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | File placement in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Structure | N/A | N/A | N/A | N/A |
| G2 | Class name follows `{Entity}_{HttpAction}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Method names follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor injects `ApiFixture` and `ITestOutputHelper`, initializes Fakes/RequestHelper | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | All Fakes have `.Initialise()` called in constructor | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Pre-populate shared test data using `Fake.Given()` as class-level fields | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | HTTP requests through `RequestHelper` with `HttpStatusCode` and `<T>` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Arrange-Act-Assert pattern | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Use validation extension methods, never inline assertions | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | No direct FluentAssertions except `.BeEquivalentTo()` | Prohibited patterns | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G12 | Verify Fake interactions with `.Received()` / `.DidNotReceive()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | TestDataBuilders with `.Random.With(...).Build()` pattern | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Required using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Cover all six scenario categories (happy, not found, bad request, unauthorized, forbidden, ISE) | Required elements | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G16 | Auth tests: no auth → 401, wrong role → 403, different user → 403 | Required elements | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G17 | Order: happy path first, then alternative paths, then error cases | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Generate missing TestDataBuilders/Fakes/Validation extensions first | Ordering | N/A | N/A | N/A | N/A |
| G19 | Namespace follows `{Project}.Tests.Unit.Integration.{EntityPlural}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2:** Class name must follow `{Entity}_{HttpAction}` pattern — expected `Product_GetById`
    - **(Without-skill):** Named the class `GetProductByIdTests` instead of `Product_GetById`.

- **G3:** Every test class must have `[Collection(ApiCollectionFixture.Identifier)]` — expected the collection attribute on the class
    - **(Without-skill):** Used `IClassFixture<WebApplicationFactory<Program>>` instead of the `[Collection(ApiCollectionFixture.Identifier)]` attribute.

- **G4:** Method names must follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` — e.g., `Get_Product_AsAdmin_ReturnsProduct`
    - **(Without-skill):** Used names like `GetProductById_AsAdmin_ReturnsProduct` and `GetProductById_ProductDoesNotExist_Returns404`, which don't separate the HTTP verb from the entity with underscores and use status codes instead of descriptive outcomes.

- **G5:** Constructor must inject `ApiFixture` and `ITestOutputHelper`, initialize Fakes and RequestHelper
    - **(Without-skill):** Constructor injects `WebApplicationFactory<Program>` directly and manually configures service replacements. No `ApiFixture`, no `ITestOutputHelper`, no `RequestHelper` initialization.

- **G6:** All Fakes must have `.Initialise()` called in the constructor
    - **(Without-skill):** Creates `new FakeProductRepository()` in the constructor but does not call `.Initialise()` to reset state between tests.

- **G7:** Pre-populate shared test data using `Fake.Given()` and store as class-level fields
    - **(Without-skill):** Creates test data per-test using `new ProductBuilder().WithId(...).Build()` and adds via `_fakeProductRepository.Add(product)` instead of using `Fake.Given()` with class-level pre-populated fields.

- **G8:** All HTTP requests must go through `RequestHelper`
    - **(Without-skill):** Makes HTTP calls directly via `client.GetAsync($"/api/products/{product.Id}")` instead of using `RequestHelper` with expected status codes and typed responses.

- **G10:** Always use validation extension methods — never write inline assertions
    - **(Without-skill):** Uses inline `Assert.Equal(HttpStatusCode.OK, response.StatusCode)` and `Assert.NotNull(returnedProduct)` instead of validation extension methods like `ValidateNotFound()` or `ValidateContent()`.

- **G12:** Verify Fake interactions using NSubstitute `.Received()` / `.DidNotReceive()`
    - **(Without-skill):** Contains no NSubstitute interaction verification — no `.Received()` or `.DidNotReceive()` calls anywhere in the test class.

- **G13:** Use TestDataBuilders with `.Random.With(...).Build()` pattern
    - **(Without-skill):** Uses `new ProductBuilder().WithId(Guid.NewGuid()).WithTenantId(tenantId).WithName("Test Product").WithPrice(29.99m).Build()` — constructs builders with `new` and hardcoded values instead of using the `.Random` static preset pattern.

- **G14:** Include the required set of using statements
    - **(Without-skill):** Missing `FluentAssertions`, `NSubstitute`, `NSubstitute.ExceptionExtensions`, `NSubstitute.ReturnsExtensions`, and `Xunit.Abstractions` using statements. Uses `System.Net.Http.Json` and `Microsoft.Extensions.DependencyInjection` instead of the expected test infrastructure imports.

- **G15:** Cover all six scenario categories per endpoint — expected happy path, not found, bad request, unauthorized, forbidden, internal server error
    - **(Natural):** Covers 5 of 6 categories (happy path, not found, unauthorized, forbidden, internal server error). No explicit bad request (400) test is present; the `ForInvalidId` test returns NotFound rather than BadRequest.
    - **(With-skill):** Same as natural — covers 5 of 6 categories, missing an explicit bad request (400) scenario.
    - **(Without-skill):** Covers only 4 of 6 categories (happy path, not found, unauthorized, forbidden). Missing both bad request and internal server error scenarios.

- **G16:** Include auth tests: without auth → 401, wrong role → 403, different user → 403
    - **(Natural):** Covers without auth → 401 and different tenant → 403, but does not include a test for a user with a disallowed role (e.g., a role other than Admin or Customer) returning 403.
    - **(With-skill):** Same as natural — missing a wrong-role → 403 test.
    - **(Without-skill):** Covers without auth → 401 and different tenant → 403, but also missing a wrong-role → 403 test.

- **G17:** Order tests: happy path first, then alternative paths, then error cases
    - **(Without-skill):** Places `GetProductById_AsAdmin_DifferentTenant_ReturnsProduct` (a happy-path/alternative scenario returning 200) after error cases like 404 and 403, breaking the expected ordering.

- **G19:** Namespace must follow `{Project}.Tests.Unit.Integration.{EntityPlural}`
    - **(Without-skill):** Uses `namespace ECommerceApi.Tests;` instead of the expected `ECommerceApi.Tests.Unit.Integration.Products`.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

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

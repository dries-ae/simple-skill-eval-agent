## Detail: TP4 — `HTTP endpoint test (negative case)`

### Test Prompt

"Write tests for the POST /api/products endpoint. The test should send an HTTP request to create a product, verify the response returns 201 Created with the correct body, and check that a subsequent GET /api/products/{id} returns the created product."

### Generated Output (With Skill)

> **Note:** The `dotnet-test-integration` skill targets **adapter-level integration tests** that verify repository and service client implementations against real infrastructure (Testcontainers, WireMock). It explicitly states: _"These tests do **not** test business logic or HTTP controllers — they test the adapter layer in isolation against real infrastructure."_ The prompt describes an HTTP endpoint test (POST/GET via HttpClient), which falls outside this skill's scope. Applying the skill's guidelines, the test below verifies the **ProductRepository** adapter's Create and Get operations against a real database via Testcontainers — the adapter-layer equivalent of what the prompt describes.

#### AppFixture additions

The `AppFixture` must expose a method to initialize the product repository and a `Given` helper to seed products:

```csharp
// In AppFixture.cs — add these members

public IProductRepository InitializeProductRepository()
{
    var scope = App.Services.CreateScope();
    return scope.ServiceProvider.GetRequiredService<IProductRepository>();
}

public Product GivenProduct()
{
    var repository = InitializeProductRepository();
    var product = ProductBuilder.Random.Build();
    repository.Create(product);
    repository.SaveChanges();
    return product;
}
```

#### Integration Test — ProductRepository

```csharp
using FluentAssertions;
using YourProject.Adapters.Database.Products;
using YourProject.Tests.Utils;
using YourProject.Tests.Utils.TestData.Builders;
using Xunit;
using Xunit.Abstractions;

namespace YourProject.Tests.Integration.Database;

public class ProductRepository(
    AppFixture fixture,
    ITestOutputHelper output)
    : IClassFixture<AppFixture>
{
    private readonly IProductRepository _subject = fixture.InitializeProductRepository();

    [Fact]
    public void CreateProduct()
    {
        var product = ProductBuilder.Random.Build();
        output.Write("Product", product);

        var createResult = _subject.Create(product);
        _subject.SaveChanges();
        var getResult = _subject.Get(createResult.Id);
        output.Write("Create Result", createResult);
        output.Write("GetById Result", getResult);

        createResult.Should().BeEquivalentTo(product);
        getResult.Should().BeEquivalentTo(product);
    }

    [Fact]
    public void GetProductById_ReturnsProduct()
    {
        var product = fixture.GivenProduct();
        output.Write("Given Product", product);

        var getResult = _subject.Get(product.Id);
        output.Write("GetById Result", getResult);

        getResult.Should().BeEquivalentTo(product);
    }

    [Fact]
    public void GetProductById_UnknownId_ReturnsNull()
    {
        var getResult = _subject.Get(Guid.NewGuid());
        output.Write("GetById Result", getResult);

        getResult.Should().BeNull();
    }

    [Fact]
    public void GetProducts()
    {
        var product = fixture.GivenProduct();
        output.Write("Given Product", product);

        var getResult = _subject.GetAll();
        output.Write("GetAll Result", getResult);

        getResult.Should().ContainEquivalentOf(product);
    }

    [Fact]
    public void UpdateProduct()
    {
        var product = fixture.GivenProduct();
        output.Write("Given Product", product);

        var updateResult = _subject.Update(product.Id, x =>
        {
            x.Name = "Updated Name";
            x.Price = 99.99m;
        });
        _subject.SaveChanges();
        var getResult = _subject.Get(product.Id);

        output.Write("Update Result", updateResult);
        output.Write("GetById Result", getResult);

        updateResult.Should().BeEquivalentTo(getResult);
        getResult.Name.Should().Be("Updated Name");
        getResult.Price.Should().Be(99.99m);
    }

    [Fact]
    public void DeleteProduct()
    {
        var product = fixture.GivenProduct();
        output.Write("Given Product", product);

        _subject.Delete(product);
        _subject.SaveChanges();
        var getResult = _subject.Get(product.Id);
        output.Write("Get Result", getResult);

        getResult.Should().BeNull();
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **With-skill pass rate:** 22/22 (100%)
- **Without-skill pass rate:** 2/20 (10%) (2 guardrails N/A for without-skill)
- **Guardrails uniquely enforced by the skill:** G1 (adapter-level scope, not HTTP), G2 (SUT is repository, not HttpClient), G3 (IClassFixture), G4 (primary constructor), G5 (DI-based Initialize method), G6 (AppFixture Initialize), G7 (AppFixture Given helper), G8 (class naming), G9 (method naming), G10 (namespace), G11 (TestDataBuilder), G12 (output.Write), G14 (SaveChanges), G15 (Get after SaveChanges), G17 (BeEquivalentTo), G18 (BeNull for not-found), G19 (ContainEquivalentOf for GetAll), G20 (required usings), G21 (CRUD ordering), G22 (one class per adapter)
- **Guardrails violated despite the skill:** None

## Detail: TP1 — `ProductRepository CRUD + unique constraint`

### Test Prompt

"Write integration tests for the ProductRepository that tests all CRUD operations against the real database using Testcontainers. The Product entity has Id (Guid), Name (string), Price (decimal), and a unique Email field."

### Generated Output (With Skill)

### AppFixture additions

The `AppFixture` must expose a method to resolve the `IProductRepository` and a `GivenProduct()` helper to seed prerequisite data:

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

### Integration Test Class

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
        output.Write("Get Result", getResult);

        createResult.Should().BeEquivalentTo(product);
        getResult.Should().BeEquivalentTo(product);
    }

    [Fact]
    public void CreateProduct_WithDuplicateEmail_ThrowsException()
    {
        var product1 = ProductBuilder.Random
            .With(x => x.Email = "duplicate@email.com")
            .Build();
        var product2 = ProductBuilder.Random
            .With(x => x.Email = "duplicate@email.com")
            .Build();
        output.Write("Given Product1", product1);
        output.Write("Given Product2", product2);

        _subject.Create(product1);
        _subject.Create(product2);

        Assert.Throws<Microsoft.EntityFrameworkCore.DbUpdateException>(
            () => _subject.SaveChanges());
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
    public void GetProductFiltered_KnownEmail_ReturnsProduct()
    {
        var product1 = fixture.GivenProduct();
        var product2 = fixture.GivenProduct();
        output.Write("Given Product1", product1);
        output.Write("Given Product2", product2);

        var getResult = _subject.Find(x => x.Email == product1.Email);
        output.Write("GetByFilter Result", getResult);

        getResult.Should().BeEquivalentTo([product1]);
    }

    [Fact]
    public void GetProductFiltered_KnownName_ReturnsProduct()
    {
        var product1 = fixture.GivenProduct();
        var product2 = fixture.GivenProduct();
        output.Write("Given Product1", product1);
        output.Write("Given Product2", product2);

        var getResult = _subject.Find(x => x.Name == product1.Name);
        output.Write("GetByFilter Result", getResult);

        foreach (var item in getResult)
        {
            item.Name.Should().Be(product1.Name);
        }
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
- **Test case type:** Positive
- **With-skill pass rate:** 29/29 (100%)
- **Without-skill pass rate:** 3/29 (10%)
- **Guardrails uniquely enforced by the skill:** G1 (class naming), G2 (method naming), G3 (namespace/folder), G4 (IClassFixture), G5 (primary constructor), G6 (DI-based SUT resolution), G7 (AppFixture Initialize method), G8 (AppFixture Given helper), G10 (TestDataBuilder usage), G11 (output.Write diagnostics), G13 (SaveChanges after mutations), G14 (Get after SaveChanges), G15 (Create test pattern), G16 (unique constraint test), G17 (GetById via Given), G19 (ContainEquivalentOf for GetAll), G20 (Update test pattern), G21 (Delete test pattern), G22 (no direct instantiation), G23 (no AAA comments), G24 (no database cleanup), G25 (no DbContext assertions), G26 (synchronous tests), G27 (.With builder API), G28 (Assert.Throws for DbUpdateException), G29 (required usings)
- **Guardrails violated despite the skill:** None

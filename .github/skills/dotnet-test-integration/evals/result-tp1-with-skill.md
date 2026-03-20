# Test Prompt Result

## Metadata
- **Test Prompt:** "Write integration tests for the ProductRepository that tests all CRUD operations against the real database using Testcontainers. The Product entity has Id (Guid), Name (string), Price (decimal), and a unique Email field."
- **Mode:** With Skill
- **Skill:** `dotnet-test-integration`
- **Generated at:** 2026-03-20

## Generated Output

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

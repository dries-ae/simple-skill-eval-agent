# Test Prompt Result

## Metadata
- **Test Prompt:** "Write integration tests for the ProductRepository that tests all CRUD operations against the real database using Testcontainers. The Product entity has Id (Guid), Name (string), Price (decimal), and a unique Email field."
- **Mode:** Without Skill
- **Skill:** N/A
- **Generated at:** March 20, 2026

## Generated Output

### Product.cs

```csharp
namespace MyApp.Domain;

public class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Email { get; set; } = string.Empty;
}
```

### IProductRepository.cs

```csharp
namespace MyApp.Domain;

public interface IProductRepository
{
    Task<Product?> GetByIdAsync(Guid id);
    Task<IEnumerable<Product>> GetAllAsync();
    Task AddAsync(Product product);
    Task UpdateAsync(Product product);
    Task DeleteAsync(Guid id);
}
```

### ProductRepository.cs

```csharp
using Microsoft.EntityFrameworkCore;
using MyApp.Domain;

namespace MyApp.Infrastructure;

public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;

    public ProductRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<Product?> GetByIdAsync(Guid id)
    {
        return await _context.Products.FindAsync(id);
    }

    public async Task<IEnumerable<Product>> GetAllAsync()
    {
        return await _context.Products.ToListAsync();
    }

    public async Task AddAsync(Product product)
    {
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
    }

    public async Task UpdateAsync(Product product)
    {
        _context.Products.Update(product);
        await _context.SaveChangesAsync();
    }

    public async Task DeleteAsync(Guid id)
    {
        var product = await _context.Products.FindAsync(id);
        if (product is not null)
        {
            _context.Products.Remove(product);
            await _context.SaveChangesAsync();
        }
    }
}
```

### AppDbContext.cs

```csharp
using Microsoft.EntityFrameworkCore;
using MyApp.Domain;

namespace MyApp.Infrastructure;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.Email).IsUnique();
            entity.Property(e => e.Name).IsRequired().HasMaxLength(200);
            entity.Property(e => e.Price).HasPrecision(18, 2);
            entity.Property(e => e.Email).IsRequired().HasMaxLength(256);
        });
    }
}
```

### DatabaseFixture.cs

```csharp
using Microsoft.EntityFrameworkCore;
using MyApp.Infrastructure;
using Testcontainers.MsSql;

namespace MyApp.IntegrationTests;

public class DatabaseFixture : IAsyncLifetime
{
    private readonly MsSqlContainer _msSqlContainer = new MsSqlBuilder()
        .WithImage("mcr.microsoft.com/mssql/server:2022-latest")
        .Build();

    public AppDbContext DbContext { get; private set; } = null!;

    public async Task InitializeAsync()
    {
        await _msSqlContainer.StartAsync();

        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlServer(_msSqlContainer.GetConnectionString())
            .Options;

        DbContext = new AppDbContext(options);
        await DbContext.Database.EnsureCreatedAsync();
    }

    public async Task DisposeAsync()
    {
        await DbContext.DisposeAsync();
        await _msSqlContainer.DisposeAsync();
    }
}
```

### ProductRepositoryTests.cs

```csharp
using FluentAssertions;
using Microsoft.EntityFrameworkCore;
using MyApp.Domain;
using MyApp.Infrastructure;

namespace MyApp.IntegrationTests;

public class ProductRepositoryTests : IClassFixture<DatabaseFixture>, IAsyncLifetime
{
    private readonly DatabaseFixture _fixture;
    private readonly ProductRepository _repository;

    public ProductRepositoryTests(DatabaseFixture fixture)
    {
        _fixture = fixture;
        _repository = new ProductRepository(_fixture.DbContext);
    }

    public async Task InitializeAsync()
    {
        // Clean the Products table before each test
        _fixture.DbContext.Products.RemoveRange(_fixture.DbContext.Products);
        await _fixture.DbContext.SaveChangesAsync();
        _fixture.DbContext.ChangeTracker.Clear();
    }

    public Task DisposeAsync() => Task.CompletedTask;

    private static Product CreateProduct(
        Guid? id = null,
        string name = "Test Product",
        decimal price = 19.99m,
        string email = "test@example.com")
    {
        return new Product
        {
            Id = id ?? Guid.NewGuid(),
            Name = name,
            Price = price,
            Email = email
        };
    }

    #region Create

    [Fact]
    public async Task AddAsync_ShouldInsertProductIntoDatabase()
    {
        // Arrange
        var product = CreateProduct();

        // Act
        await _repository.AddAsync(product);

        // Assert
        var result = await _fixture.DbContext.Products
            .AsNoTracking()
            .FirstOrDefaultAsync(p => p.Id == product.Id);

        result.Should().NotBeNull();
        result!.Name.Should().Be(product.Name);
        result.Price.Should().Be(product.Price);
        result.Email.Should().Be(product.Email);
    }

    [Fact]
    public async Task AddAsync_WithDuplicateEmail_ShouldThrowException()
    {
        // Arrange
        var product1 = CreateProduct(email: "duplicate@example.com");
        var product2 = CreateProduct(email: "duplicate@example.com");

        await _repository.AddAsync(product1);
        _fixture.DbContext.ChangeTracker.Clear();

        // Act
        var act = () => _repository.AddAsync(product2);

        // Assert
        await act.Should().ThrowAsync<DbUpdateException>();
    }

    #endregion

    #region Read

    [Fact]
    public async Task GetByIdAsync_WhenProductExists_ShouldReturnProduct()
    {
        // Arrange
        var product = CreateProduct();
        await _repository.AddAsync(product);
        _fixture.DbContext.ChangeTracker.Clear();

        // Act
        var result = await _repository.GetByIdAsync(product.Id);

        // Assert
        result.Should().NotBeNull();
        result!.Id.Should().Be(product.Id);
        result.Name.Should().Be(product.Name);
        result.Price.Should().Be(product.Price);
        result.Email.Should().Be(product.Email);
    }

    [Fact]
    public async Task GetByIdAsync_WhenProductDoesNotExist_ShouldReturnNull()
    {
        // Act
        var result = await _repository.GetByIdAsync(Guid.NewGuid());

        // Assert
        result.Should().BeNull();
    }

    [Fact]
    public async Task GetAllAsync_ShouldReturnAllProducts()
    {
        // Arrange
        var product1 = CreateProduct(name: "Product 1", email: "p1@example.com");
        var product2 = CreateProduct(name: "Product 2", email: "p2@example.com");

        await _repository.AddAsync(product1);
        await _repository.AddAsync(product2);
        _fixture.DbContext.ChangeTracker.Clear();

        // Act
        var results = (await _repository.GetAllAsync()).ToList();

        // Assert
        results.Should().HaveCount(2);
        results.Should().Contain(p => p.Name == "Product 1");
        results.Should().Contain(p => p.Name == "Product 2");
    }

    [Fact]
    public async Task GetAllAsync_WhenNoProducts_ShouldReturnEmptyCollection()
    {
        // Act
        var results = await _repository.GetAllAsync();

        // Assert
        results.Should().BeEmpty();
    }

    #endregion

    #region Update

    [Fact]
    public async Task UpdateAsync_ShouldModifyExistingProduct()
    {
        // Arrange
        var product = CreateProduct();
        await _repository.AddAsync(product);
        _fixture.DbContext.ChangeTracker.Clear();

        var productToUpdate = (await _repository.GetByIdAsync(product.Id))!;
        productToUpdate.Name = "Updated Product";
        productToUpdate.Price = 29.99m;
        productToUpdate.Email = "updated@example.com";

        // Act
        await _repository.UpdateAsync(productToUpdate);
        _fixture.DbContext.ChangeTracker.Clear();

        // Assert
        var result = await _fixture.DbContext.Products
            .AsNoTracking()
            .FirstOrDefaultAsync(p => p.Id == product.Id);

        result.Should().NotBeNull();
        result!.Name.Should().Be("Updated Product");
        result.Price.Should().Be(29.99m);
        result.Email.Should().Be("updated@example.com");
    }

    #endregion

    #region Delete

    [Fact]
    public async Task DeleteAsync_WhenProductExists_ShouldRemoveProduct()
    {
        // Arrange
        var product = CreateProduct();
        await _repository.AddAsync(product);
        _fixture.DbContext.ChangeTracker.Clear();

        // Act
        await _repository.DeleteAsync(product.Id);
        _fixture.DbContext.ChangeTracker.Clear();

        // Assert
        var result = await _fixture.DbContext.Products
            .AsNoTracking()
            .FirstOrDefaultAsync(p => p.Id == product.Id);

        result.Should().BeNull();
    }

    [Fact]
    public async Task DeleteAsync_WhenProductDoesNotExist_ShouldNotThrow()
    {
        // Act
        var act = () => _repository.DeleteAsync(Guid.NewGuid());

        // Assert
        await act.Should().NotThrowAsync();
    }

    #endregion
}
```

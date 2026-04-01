# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system using hexagonal architecture. We already have the IEmployeeRepository port and the AppFixture with WebApplicationFactory wired up. I need to add a fake for the employee repository so our unit integration tests can run against an in-memory substitute."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

### FakeEmployeeRepository.cs

```csharp
using NSubstitute;

namespace HrManagement.Tests.Fakes;

public class FakeEmployeeRepository
{
    public IEmployeeRepository Instance { get; }

    public FakeEmployeeRepository()
    {
        Instance = Substitute.For<IEmployeeRepository>();
    }

    public void SetupGetById(Guid id, Employee? employee)
    {
        Instance.GetByIdAsync(id, Arg.Any<CancellationToken>())
            .Returns(employee);
    }

    public void SetupGetAll(IEnumerable<Employee> employees)
    {
        Instance.GetAllAsync(Arg.Any<CancellationToken>())
            .Returns(employees.ToList());
    }

    public void SetupAdd(Employee employee)
    {
        Instance.AddAsync(employee, Arg.Any<CancellationToken>())
            .Returns(Task.CompletedTask);
    }

    public void SetupUpdate(Employee employee)
    {
        Instance.UpdateAsync(employee, Arg.Any<CancellationToken>())
            .Returns(Task.CompletedTask);
    }

    public void SetupDelete(Guid id)
    {
        Instance.DeleteAsync(id, Arg.Any<CancellationToken>())
            .Returns(Task.CompletedTask);
    }

    public void VerifyGetByIdWasCalled(Guid id)
    {
        Instance.Received(1).GetByIdAsync(id, Arg.Any<CancellationToken>());
    }

    public void VerifyAddWasCalled(Employee employee)
    {
        Instance.Received(1).AddAsync(employee, Arg.Any<CancellationToken>());
    }

    public void VerifyUpdateWasCalled(Employee employee)
    {
        Instance.Received(1).UpdateAsync(employee, Arg.Any<CancellationToken>());
    }

    public void VerifyDeleteWasCalled(Guid id)
    {
        Instance.Received(1).DeleteAsync(id, Arg.Any<CancellationToken>());
    }

    public void Reset()
    {
        Instance.ClearReceivedCalls();
    }
}
```

### Updated AppFixture.cs (relevant additions)

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;

namespace HrManagement.Tests;

public class AppFixture : WebApplicationFactory<Program>
{
    public FakeEmployeeRepository FakeEmployeeRepository { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove the real IEmployeeRepository registration
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(IEmployeeRepository));

            if (descriptor != null)
            {
                services.Remove(descriptor);
            }

            // Register the NSubstitute-backed fake
            services.AddSingleton(FakeEmployeeRepository.Instance);
        });
    }
}
```

### Example test usage

```csharp
using Xunit;
using System.Net;
using System.Net.Http.Json;

namespace HrManagement.Tests;

public class GetEmployeeTests : IClassFixture<AppFixture>
{
    private readonly AppFixture _fixture;
    private readonly HttpClient _client;

    public GetEmployeeTests(AppFixture fixture)
    {
        _fixture = fixture;
        _client = fixture.CreateClient();
    }

    [Fact]
    public async Task GetEmployee_WhenEmployeeExists_ReturnsOk()
    {
        // Arrange
        var employeeId = Guid.NewGuid();
        var employee = new Employee
        {
            Id = employeeId,
            FirstName = "Jane",
            LastName = "Doe",
            Email = "jane.doe@example.com"
        };

        _fixture.FakeEmployeeRepository.SetupGetById(employeeId, employee);

        // Act
        var response = await _client.GetAsync($"/api/employees/{employeeId}");

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);

        var result = await response.Content.ReadFromJsonAsync<Employee>();
        Assert.NotNull(result);
        Assert.Equal("Jane", result.FirstName);
        Assert.Equal("Doe", result.LastName);

        _fixture.FakeEmployeeRepository.VerifyGetByIdWasCalled(employeeId);
    }

    [Fact]
    public async Task GetEmployee_WhenNotFound_ReturnsNotFound()
    {
        // Arrange
        var employeeId = Guid.NewGuid();
        _fixture.FakeEmployeeRepository.SetupGetById(employeeId, null);

        // Act
        var response = await _client.GetAsync($"/api/employees/{employeeId}");

        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

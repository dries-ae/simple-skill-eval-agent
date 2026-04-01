# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system using hexagonal architecture. We already have the IEmployeeRepository port and the AppFixture with WebApplicationFactory wired up. I need to add a fake for the employee repository so our unit integration tests can run against an in-memory substitute."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 25, 2026

## Generated Output

### FakeEmployeeRepository

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using HrManagement.Core.Employees;

namespace HrManagement.Tests.Utils.TestDoubles.Fakes;

public class FakeEmployeeRepository
{
    public IEmployeeRepository Substitute { get; private set; }
    public List<Employee> Employees { get; private set; }

    public FakeEmployeeRepository()
    {
        Substitute = NSubstitute.Substitute.For<IEmployeeRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Employees = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<Employee>())
            .Returns(x =>
            {
                var employee = x.Arg<Employee>();
                Employees.Add(employee);
                return employee;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => Employees.SingleOrDefault(e => e.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(Employees);

        Substitute
            .Find(Arg.Any<Expression<Func<Employee, bool>>>())
            .Returns(x => Employees.Where(x.Arg<Expression<Func<Employee, bool>>>().Compile()));

        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<Employee>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<Employee>>();
                var employee = Employees.SingleOrDefault(e => e.Id == x.Arg<Guid>());
                update(employee);
                return employee;
            });

        Substitute
            .Delete(Arg.Do<Employee>(x => Employees.Remove(x)));
    }

    public Employee Given(Employee employee)
    {
        Employees.Add(employee);
        return employee;
    }

    public Employee Get(Guid id)
    {
        return Employees.Single(e => e.Id == id);
    }
}
```

### AppFixture Integration

Register the `FakeEmployeeRepository` in the existing `AppFixture` so the `WebApplicationFactory` replaces the real `IEmployeeRepository` with the fake substitute:

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using HrManagement.Tests.Utils.TestDoubles.Fakes;
using HrManagement.Core.Employees;

public class AppFixture : WebApplicationFactory<IApiMarker>
{
    public FakeEmployeeRepository FakeEmployeeRepository { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(IEmployeeRepository));
            services.AddSingleton<IEmployeeRepository>(_ =>
                FakeEmployeeRepository.Substitute);
        });
    }
}
```

### Usage in Tests

```csharp
public class EmployeeTests
{
    private readonly AppFixture _fixture;

    public EmployeeTests(AppFixture fixture)
    {
        _fixture = fixture;
        _fixture.FakeEmployeeRepository.Initialise();
    }

    [Fact]
    public async Task Example_Test()
    {
        // Arrange - pre-populate via Given helper
        var employee = _fixture.FakeEmployeeRepository.Given(new Employee
        {
            Id = Guid.NewGuid(),
            FirstName = "Jane",
            LastName = "Doe"
        });

        // Act - perform test action
        var response = await _httpClient.GetAsync($"/employees/{employee.Id}");

        // Assert - verify interactions
        await _fixture.FakeEmployeeRepository.Substitute
            .Received(1).Get(employee.Id);
    }
}
```

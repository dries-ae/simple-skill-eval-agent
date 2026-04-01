# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system using hexagonal architecture. We already have the IEmployeeRepository port and the AppFixture with WebApplicationFactory wired up. I need to add a fake for the employee repository so our unit integration tests can run against an in-memory substitute."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for a **fake** for an **outgoing port** (`IEmployeeRepository`) in a **hexagonal architecture** .NET solution, to be used with a **WebApplicationFactory**-based test fixture for **unit integration tests**. This maps directly to the `dotnet-test-utils-testdoubles-fakes` skill, which is specifically about generating Fake test doubles that wrap NSubstitute mocks to replace outgoing ports in a ports-and-adapters architecture. Other skills considered:

- `dotnet-test-unit-integration` — covers writing the tests themselves, not creating the fake infrastructure.
- `dotnet-test-utils-testdata-builders` / `dotnet-test-utils-testdata-factories` — about constructing test data objects, not test doubles.
- `dotnet-test-utils-validation-methods` — about assertion helpers, not fakes.
- `dotnet-dev-handler` / `dotnet-dev-http-controller` — about production code, not test utilities.

The `dotnet-test-utils-testdoubles-fakes` skill is the clear and unambiguous match.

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

Register the fake in the existing `AppFixture` (or `AppFactory`):

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using HrManagement.Core.Employees;
using HrManagement.Tests.Utils.TestDoubles.Fakes;

public class AppFactory : WebApplicationFactory<IApiMarker>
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
    private readonly ApiFixture _fixture;

    public EmployeeTests(ApiFixture fixture)
    {
        _fixture = fixture;
        _fixture.FakeEmployeeRepository.Initialise();
    }

    [Fact]
    public async Task Example_Test()
    {
        // Arrange - seed test data via the fake
        var employee = _fixture.FakeEmployeeRepository.Given(new Employee
        {
            Id = Guid.NewGuid(),
            FirstName = "Jane",
            LastName = "Doe"
        });

        // Act - call the API endpoint
        var response = await _httpClient.GetAsync($"/employees/{employee.Id}");

        // Assert - verify the response and interactions
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }
}
```

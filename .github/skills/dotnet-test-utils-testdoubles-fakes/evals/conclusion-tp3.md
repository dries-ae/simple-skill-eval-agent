# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I'm working on an HR management system using hexagonal architecture. We already have the IEmployeeRepository port and the AppFixture with WebApplicationFactory wired up. I need to add a fake for the employee repository so our unit integration tests can run against an in-memory substitute."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both the natural and with-skill outputs achieved 100% guardrail compliance (17/17), while the without-skill output passed only 2/16 applicable guardrails (12.5%). The skill enforces 14 guardrails that the without-skill output violates, demonstrating overwhelming value for this contextual, medium-detail prompt.

## Summary

- **Total guardrails evaluated:** 20
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 17/17 (100%)
- **With-skill pass rate:** 17/17 (100%)
- **Without-skill pass rate:** 2/16 (12.5%)
- **Guardrails uniquely enforced by skill:** G2, G3, G5, G6, G7, G8, G9, G10, G11, G14, G16, G17, G18, G19
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G20
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdoubles-fakes`
- **Expected selection:** `dotnet-test-utils-testdoubles-fakes` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt mentions creating a "fake" for an outgoing port (`IEmployeeRepository`) in a "hexagonal architecture" with an existing `AppFixture` and `WebApplicationFactory`, targeting "unit integration tests" with an "in-memory substitute." Every key term maps directly to the skill's domain. The runner correctly identified this over adjacent skills like `dotnet-test-unit-integration` (which covers the tests themselves) or `dotnet-test-utils-testdata-builders` (which covers data construction, not test doubles).

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Fake class must be named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Class must expose a `Substitute` property typed as the port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Repository Fakes must maintain an in-memory `List<T>` collection | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Service Fakes typically do NOT maintain in-memory collections | Structure | N/A | N/A | N/A | N/A |
| G5 | Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `Initialise()` must reset in-memory collection to `[]` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | `Initialise()` must call `Substitute.ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` must set up default method behaviors via `.Returns()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Mutating methods must update in-memory collection using `Arg.Any<T>()` and `x.Arg<T>()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Query methods must return from in-memory collection using LINQ | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | N/A | N/A | N/A | N/A |
| G13 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | ✅ Pass | ✅ Pass | N/A | N/A |
| G14 | Repository Fakes must provide `Given()` and `Get()` helper methods | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Service Fakes typically only need default behavior in `Initialise()` | Structure | N/A | N/A | N/A | N/A |
| G16 | Fakes must integrate via `ConfigureTestServices` replacing with `Substitute` property | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Use `Arg.Any<T>()` in `Initialise()` for flexible defaults | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Fakes replace outgoing ports in ports and adapters architecture | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |

### Guardrail Failure Details

- **G2:** Class must expose a `Substitute` property typed as the port interface
    - **(Without-skill):** Property is named `Instance` instead of the required `Substitute`. Expected `public IEmployeeRepository Substitute { get; }`.

- **G3:** Repository Fakes must maintain an in-memory `List<T>` collection
    - **(Without-skill):** No in-memory collection is maintained. The fake uses per-test setup methods (`SetupGetById`, `SetupGetAll`) instead of a central `List<Employee>` data store.

- **G5:** Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()`
    - **(Without-skill):** Constructor calls `Substitute.For<IEmployeeRepository>()` but does not call an `Initialise()` method. No `Initialise()` method exists.

- **G6:** Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;`
    - **(Without-skill):** Only `using NSubstitute;` is present. Missing `using NSubstitute.ClearExtensions;`.

- **G7:** `Initialise()` must reset in-memory collection to empty using `[]` syntax
    - **(Without-skill):** No `Initialise()` method exists. No in-memory collection to reset.

- **G8:** `Initialise()` must call `Substitute.ClearSubstitute()`
    - **(Without-skill):** No `Initialise()` method. Has a `Reset()` method that calls `Instance.ClearReceivedCalls()` instead of `ClearSubstitute()`.

- **G9:** `Initialise()` must set up default method behaviors
    - **(Without-skill):** No `Initialise()` method with centralized default behavior setup. Instead, individual `Setup*` methods must be called per-test.

- **G10:** Mutating methods must update in-memory collection using `Arg.Any<T>()` and `x.Arg<T>()` pattern
    - **(Without-skill):** No in-memory collection. Mutating setup methods (`SetupAdd`, `SetupUpdate`, `SetupDelete`) configure returns for specific arguments, not using the `Arg.Any<T>()` / `x.Arg<T>()` pattern to modify a collection.

- **G11:** Query methods must return data from in-memory collection using LINQ
    - **(Without-skill):** No in-memory collection. Query setup methods return pre-configured values rather than querying a collection with LINQ.

- **G14:** Repository Fakes must provide `Given()` and `Get()` helper methods
    - **(Without-skill):** No `Given()` or `Get()` helper methods. Provides `Setup*` and `Verify*` methods instead.

- **G16:** Fakes must integrate via `ConfigureTestServices` replacing with `Substitute` property
    - **(Without-skill):** Uses `ConfigureServices` instead of `ConfigureTestServices`. Registers `FakeEmployeeRepository.Instance` instead of `FakeEmployeeRepository.Substitute`.

- **G17:** Prefer `Returns(_ => value)` lambda syntax over `Returns(value)`
    - **(Without-skill):** Uses plain `.Returns(employee)`, `.Returns(employees.ToList())`, `.Returns(Task.CompletedTask)` instead of lambda syntax.

- **G18:** Use `Arg.Any<T>()` in `Initialise()` for flexible defaults
    - **(Without-skill):** No `Initialise()` method. Setup methods accept specific values rather than using `Arg.Any<T>()` for flexible defaults.

- **G19:** Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes`
    - **(Without-skill):** Uses `HrManagement.Tests.Fakes` instead of `HrManagement.Tests.Utils.TestDoubles.Fakes`.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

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

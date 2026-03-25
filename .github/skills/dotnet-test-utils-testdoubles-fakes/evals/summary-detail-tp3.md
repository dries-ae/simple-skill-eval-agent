## Summary Detail: TP3 — `FakeLeaveRequestRepository (vague CRUD)`

### Test Prompt

"I'm working on an HR management system (HrPlatform.Api) and I already have FakeEmployeeRepository and FakePayrollService set up in our test doubles. Now I need to add a fake for ILeaveRequestRepository — it follows the standard repository pattern with the usual CRUD operations. Can you generate it?"

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 21/21 (100%)
- **With-skill pass rate:** 21/21 (100%)
- **Without-skill pass rate:** 4/19 (21.1%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G6, G7, G8, G9, G10, G11, G12, G13, G14, G18, G19, G21, G22, G23
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G15, G16, G20
- **Natural vs with-skill alignment:** 100%

The skill was correctly triggered in the natural run despite the prompt being intentionally vague about method signatures, and both the natural and with-skill outputs achieved 100% guardrail compliance — producing identical, fully conformant NSubstitute-based fakes with proper naming, structure, `Initialise()` patterns, `Given`/`Get` helpers, and CRUD behavior setup. The without-skill output took a fundamentally different approach (direct interface implementation instead of NSubstitute wrapper), failing 15 of 19 applicable guardrails, which demonstrates that the skill is essential for enforcing the NSubstitute-based fake pattern required by this codebase's conventions.

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Expected:** `dotnet-test-utils-testdoubles-fakes` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks to generate a fake for `ILeaveRequestRepository`, references existing fakes (`FakeEmployeeRepository`, `FakePayrollService`), and mentions "test doubles" — all strong signals that directly match the `dotnet-test-utils-testdoubles-fakes` skill description. No other skill covers NSubstitute-based fake generation for outgoing port interfaces.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must expose a `Substitute` property typed as the port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Repository fakes must maintain an in-memory `List<T>` collection property | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Service fakes must NOT have in-memory collections | Structure | N/A | N/A | N/A | N/A |
| G6 | Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Must include `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Must have `Initialise()` method with `[]` reset and `ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` must set up default behaviors with `.Returns()` / `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Repository fakes must provide a `Given([Entity])` helper method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Repository fakes must provide a `Get(Guid)` helper method | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Mutating methods must update in-memory collection and return modified entity | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Use `Arg.Any<T>()` for flexible argument matching in `Initialise()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Use `x.Arg<T>()` to extract argument values in `.Returns()` callbacks | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Query methods must return data from in-memory collection using LINQ | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G16 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Async `Task<bool>` methods can leverage NSubstitute auto-wrapping | Code style | N/A | N/A | N/A | N/A |
| G18 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G19 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G20 | Fakes are specifically for outgoing ports (interfaces) | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G21 | Integration with WebApplicationFactory via `ConfigureTestServices`, `RemoveAll` + `AddSingleton`/`AddTransient` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Tests can override default behavior via `Substitute` property | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Must support NSubstitute verification patterns (`Received`, `DidNotReceive`, `Arg.Is<T>`) | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2 (Without Skill):** Namespace is `HrPlatform.Api.Tests.TestDoubles` instead of the required `HrPlatform.Api.Tests.Utils.TestDoubles.Fakes`.
- **G3 (Without Skill):** No `Substitute` property; the class directly implements `ILeaveRequestRepository` instead of wrapping a NSubstitute mock.
- **G4 (Without Skill):** Uses a private field `_leaveRequests` instead of a public `List<T>` property for tracking state.
- **G6 (Without Skill):** Constructor does not use `NSubstitute.Substitute.For<T>()` or call `Initialise()`; directly initializes a plain list.
- **G7 (Without Skill):** No `using NSubstitute;` or `using NSubstitute.ClearExtensions;` directives present. NSubstitute is not used at all.
- **G8 (Without Skill):** No `Initialise()` method; has a `Clear()` method that calls `_leaveRequests.Clear()` instead of using `[]` syntax, and no `ClearSubstitute()` call.
- **G9 (Without Skill):** No default behavior setup with `.Returns()` or `.ReturnsForAnyArgs()`; methods are directly implemented on the class.
- **G10 (Without Skill):** Provides a `Seed()` method instead of the required `Given([Entity])` helper method.
- **G11 (Without Skill):** No `Get(Guid)` helper method; has `GetAll()` returning a read-only list but no single-entity retrieval by ID.
- **G12 (Without Skill):** Mutating methods (`AddAsync`, `UpdateAsync`, `DeleteAsync`) all return `Task` (void) instead of returning the modified entity.
- **G13 (Without Skill):** No `Arg.Any<T>()` usage; NSubstitute is not used.
- **G14 (Without Skill):** No `x.Arg<T>()` usage; NSubstitute is not used.
- **G21 (Without Skill):** Uses `ConfigureServices` instead of `ConfigureTestServices`, manual `services.Remove(descriptor)` instead of `RemoveAll`, and registers the fake class directly instead of its `Substitute` property.
- **G22 (Without Skill):** No `Substitute` property exists, so tests cannot override default behavior via NSubstitute `.Returns()` or `.Throws()`.
- **G23 (Without Skill):** No NSubstitute verification support; `Received(n)`, `DidNotReceive()`, and `Arg.Is<T>()` patterns cannot be used.

## Generated Outputs

### Natural

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using HrPlatform.Api.Adapters.Database.LeaveRequests;
using HrPlatform.Api.Core.LeaveRequests;

namespace HrPlatform.Api.Tests.Utils.TestDoubles.Fakes;

public class FakeLeaveRequestRepository
{
    public ILeaveRequestRepository Substitute { get; private set; }
    public List<LeaveRequest> LeaveRequests { get; private set; }

    public FakeLeaveRequestRepository()
    {
        Substitute = NSubstitute.Substitute.For<ILeaveRequestRepository>();
        Initialise();
    }

    public void Initialise()
    {
        LeaveRequests = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<LeaveRequest>())
            .Returns(x =>
            {
                var leaveRequest = x.Arg<LeaveRequest>();
                LeaveRequests.Add(leaveRequest);
                return leaveRequest;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => LeaveRequests.SingleOrDefault(lr => lr.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(LeaveRequests);

        Substitute
            .Find(Arg.Any<Expression<Func<LeaveRequest, bool>>>())
            .Returns(x => LeaveRequests.Where(x.Arg<Expression<Func<LeaveRequest, bool>>>().Compile()));

        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<LeaveRequest>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<LeaveRequest>>();
                var leaveRequest = LeaveRequests.SingleOrDefault(lr => lr.Id == x.Arg<Guid>());
                update(leaveRequest);
                return leaveRequest;
            });

        Substitute
            .Delete(Arg.Do<LeaveRequest>(x => LeaveRequests.Remove(x)));
    }

    public LeaveRequest Given(LeaveRequest leaveRequest)
    {
        LeaveRequests.Add(leaveRequest);
        return leaveRequest;
    }

    public LeaveRequest Get(Guid id)
    {
        return LeaveRequests.Single(lr => lr.Id == id);
    }
}
```

### With Skill

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using HrPlatform.Api.Adapters.Database.LeaveRequests;
using HrPlatform.Api.Core.LeaveRequests;

namespace HrPlatform.Api.Tests.Utils.TestDoubles.Fakes;

public class FakeLeaveRequestRepository
{
    public ILeaveRequestRepository Substitute { get; private set; }
    public List<LeaveRequest> LeaveRequests { get; private set; }

    public FakeLeaveRequestRepository()
    {
        Substitute = NSubstitute.Substitute.For<ILeaveRequestRepository>();
        Initialise();
    }

    public void Initialise()
    {
        LeaveRequests = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<LeaveRequest>())
            .Returns(x =>
            {
                var leaveRequest = x.Arg<LeaveRequest>();
                LeaveRequests.Add(leaveRequest);
                return leaveRequest;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => LeaveRequests.SingleOrDefault(lr => lr.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(LeaveRequests);

        Substitute
            .Find(Arg.Any<Expression<Func<LeaveRequest, bool>>>())
            .Returns(x => LeaveRequests.Where(x.Arg<Expression<Func<LeaveRequest, bool>>>().Compile()));

        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<LeaveRequest>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<LeaveRequest>>();
                var leaveRequest = LeaveRequests.SingleOrDefault(lr => lr.Id == x.Arg<Guid>());
                update(leaveRequest);
                return leaveRequest;
            });

        Substitute
            .Delete(Arg.Do<LeaveRequest>(x => LeaveRequests.Remove(x)));
    }

    public LeaveRequest Given(LeaveRequest leaveRequest)
    {
        LeaveRequests.Add(leaveRequest);
        return leaveRequest;
    }

    public LeaveRequest Get(Guid id)
    {
        return LeaveRequests.Single(lr => lr.Id == id);
    }
}
```

### Integration with Test Fixture

```csharp
public class ApiFixture : WebApplicationFactory<IApiMarker>
{
    public FakeEmployeeRepository FakeEmployeeRepository { get; } = new();
    public FakePayrollService FakePayrollService { get; } = new();
    public FakeLeaveRequestRepository FakeLeaveRequestRepository { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(IEmployeeRepository));
            services.AddSingleton<IEmployeeRepository>(_ =>
                FakeEmployeeRepository.Substitute);

            services.RemoveAll(typeof(IPayrollService));
            services.AddTransient<IPayrollService>(_ =>
                FakePayrollService.Substitute);

            services.RemoveAll(typeof(ILeaveRequestRepository));
            services.AddSingleton<ILeaveRequestRepository>(_ =>
                FakeLeaveRequestRepository.Substitute);
        });
    }
}
```

### Usage in Tests

```csharp
public class LeaveRequestTests
{
    private readonly ApiFixture _fixture;

    public LeaveRequestTests(ApiFixture fixture)
    {
        _fixture = fixture;
        _fixture.FakeEmployeeRepository.Initialise();
        _fixture.FakePayrollService.Initialise();
        _fixture.FakeLeaveRequestRepository.Initialise();
    }

    [Fact]
    public async Task Example_Test()
    {
        // Arrange - setup test data
        var leaveRequest = _fixture.FakeLeaveRequestRepository.Given(new LeaveRequest { ... });

        // Act - perform test action
        var response = await _httpClient.GetAsync(...);

        // Assert - verify interactions
        await _fixture.FakeLeaveRequestRepository.Substitute
            .Received(1).Get(leaveRequest.Id);
    }
}
```

### Without Skill

### ILeaveRequestRepository Interface

```csharp
using HrPlatform.Api.Domain;

namespace HrPlatform.Api.Ports;

public interface ILeaveRequestRepository
{
    Task<LeaveRequest?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<IEnumerable<LeaveRequest>> GetAllAsync(CancellationToken cancellationToken = default);
    Task AddAsync(LeaveRequest leaveRequest, CancellationToken cancellationToken = default);
    Task UpdateAsync(LeaveRequest leaveRequest, CancellationToken cancellationToken = default);
    Task DeleteAsync(Guid id, CancellationToken cancellationToken = default);
}
```

### FakeLeaveRequestRepository

```csharp
using HrPlatform.Api.Domain;
using HrPlatform.Api.Ports;

namespace HrPlatform.Api.Tests.TestDoubles;

public class FakeLeaveRequestRepository : ILeaveRequestRepository
{
    private readonly List<LeaveRequest> _leaveRequests = new();

    public Task<LeaveRequest?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
    {
        var leaveRequest = _leaveRequests.FirstOrDefault(lr => lr.Id == id);
        return Task.FromResult(leaveRequest);
    }

    public Task<IEnumerable<LeaveRequest>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        return Task.FromResult<IEnumerable<LeaveRequest>>(_leaveRequests.ToList());
    }

    public Task AddAsync(LeaveRequest leaveRequest, CancellationToken cancellationToken = default)
    {
        _leaveRequests.Add(leaveRequest);
        return Task.CompletedTask;
    }

    public Task UpdateAsync(LeaveRequest leaveRequest, CancellationToken cancellationToken = default)
    {
        var existing = _leaveRequests.FindIndex(lr => lr.Id == leaveRequest.Id);
        if (existing >= 0)
        {
            _leaveRequests[existing] = leaveRequest;
        }
        return Task.CompletedTask;
    }

    public Task DeleteAsync(Guid id, CancellationToken cancellationToken = default)
    {
        var leaveRequest = _leaveRequests.FirstOrDefault(lr => lr.Id == id);
        if (leaveRequest != null)
        {
            _leaveRequests.Remove(leaveRequest);
        }
        return Task.CompletedTask;
    }

    // Helper methods for test setup and verification

    public void Seed(params LeaveRequest[] leaveRequests)
    {
        _leaveRequests.AddRange(leaveRequests);
    }

    public void Clear()
    {
        _leaveRequests.Clear();
    }

    public IReadOnlyList<LeaveRequest> GetAll() => _leaveRequests.AsReadOnly();
}
```

### Registration in Test Fixture

```csharp
public class ApiFixture : WebApplicationFactory<Program>
{
    public FakeEmployeeRepository FakeEmployeeRepository { get; } = new();
    public FakePayrollService FakePayrollService { get; } = new();
    public FakeLeaveRequestRepository FakeLeaveRequestRepository { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove the real registration
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(ILeaveRequestRepository));
            if (descriptor != null)
            {
                services.Remove(descriptor);
            }

            // Register the fake
            services.AddSingleton<ILeaveRequestRepository>(FakeLeaveRequestRepository);
        });
    }
}
```

### Example Test Usage

```csharp
public class LeaveRequestTests : IClassFixture<ApiFixture>
{
    private readonly ApiFixture _fixture;
    private readonly HttpClient _client;

    public LeaveRequestTests(ApiFixture fixture)
    {
        _fixture = fixture;
        _client = fixture.CreateClient();
        _fixture.FakeLeaveRequestRepository.Clear();
    }

    [Fact]
    public async Task GetLeaveRequest_ReturnsLeaveRequest_WhenExists()
    {
        // Arrange
        var leaveRequest = new LeaveRequest
        {
            Id = Guid.NewGuid(),
            EmployeeId = Guid.NewGuid(),
            StartDate = DateTime.Today,
            EndDate = DateTime.Today.AddDays(5),
            Status = LeaveStatus.Pending
        };
        _fixture.FakeLeaveRequestRepository.Seed(leaveRequest);

        // Act
        var response = await _client.GetAsync($"/api/leave-requests/{leaveRequest.Id}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }

    [Fact]
    public async Task CreateLeaveRequest_AddsToRepository()
    {
        // Arrange
        var request = new CreateLeaveRequestDto
        {
            EmployeeId = Guid.NewGuid(),
            StartDate = DateTime.Today.AddDays(1),
            EndDate = DateTime.Today.AddDays(3),
            Reason = "Vacation"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/leave-requests", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        _fixture.FakeLeaveRequestRepository.GetAll().Should().HaveCount(1);
    }
}
```

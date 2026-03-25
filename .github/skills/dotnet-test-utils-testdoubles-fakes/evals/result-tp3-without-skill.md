# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system (HrPlatform.Api) and I already have FakeEmployeeRepository and FakePayrollService set up in our test doubles. Now I need to add a fake for ILeaveRequestRepository — it follows the standard repository pattern with the usual CRUD operations. Can you generate it?"
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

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

To register `FakeLeaveRequestRepository` in your test setup (e.g., with `WebApplicationFactory`), add the following alongside your existing fakes:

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

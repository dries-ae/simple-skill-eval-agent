# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system (HrPlatform.Api) and I already have FakeEmployeeRepository and FakePayrollService set up in our test doubles. Now I need to add a fake for ILeaveRequestRepository — it follows the standard repository pattern with the usual CRUD operations. Can you generate it?"
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 24, 2026

## Generated Output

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

Register `FakeLeaveRequestRepository` alongside the existing fakes in the test fixture:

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

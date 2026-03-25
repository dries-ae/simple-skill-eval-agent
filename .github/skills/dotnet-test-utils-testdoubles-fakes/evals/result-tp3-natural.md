# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system (HrPlatform.Api) and I already have FakeEmployeeRepository and FakePayrollService set up in our test doubles. Now I need to add a fake for ILeaveRequestRepository — it follows the standard repository pattern with the usual CRUD operations. Can you generate it?"
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to generate a **Fake** for an **ILeaveRequestRepository** interface — a test double wrapping a repository port. The user mentions existing fakes (`FakeEmployeeRepository`, `FakePayrollService`) and a ports-and-adapters style .NET solution. This maps directly to the **dotnet-test-utils-testdoubles-fakes** skill, which provides guidelines for generating Fake classes that wrap NSubstitute mocks around outgoing port interfaces (repositories and services) for use in automated tests. No other skill is a closer match:

- `dotnet-test-utils-testdata-builders` / `dotnet-test-utils-testdata-factories` deal with constructing test data, not test doubles.
- `dotnet-test-unit-integration` covers test class structure, not the fakes themselves.
- `dotnet-dev-handler` / `dotnet-dev-http-controller` cover production code, not test infrastructure.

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

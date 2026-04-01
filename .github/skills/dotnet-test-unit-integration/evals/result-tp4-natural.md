# Test Prompt Result

## Metadata
- **Test Prompt:** "Write integration tests for the PostgreSQL AppointmentRepository adapter in the ClinicApi project using Testcontainers. The repository implements IAppointmentRepository and I need to verify that Create, GetById, and Delete work correctly against a real database."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-integration`
- **Skill applied:** `dotnet-test-integration`
- **Generated at:** March 26, 2026

## Skill Selection Reasoning

The prompt explicitly asks for **integration tests** for a **PostgreSQL repository adapter** using **Testcontainers** against a **real database**. This matches the `dotnet-test-integration` skill perfectly, which is described as: "Integration tests verify that adapter implementations (e.g. repositories, external service clients) work correctly against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock)."

I did **not** select `dotnet-test-unit-integration` because that skill is for in-memory testing with Fakes and WebApplicationFactory — the user explicitly requests real database testing with Testcontainers, which is the domain of `dotnet-test-integration`.

Other skills considered and rejected:
- `dotnet-dev-handler` — about handler/business logic development, not testing
- `dotnet-dev-http-controller` — about HTTP controller development, not testing
- `dotnet-test-utils-testdata-builders` — utility skill for builder classes, not test classes
- `dotnet-test-utils-testdata-factories` — utility skill for factories, not test classes
- `dotnet-test-utils-testdoubles-fakes` — about fakes/NSubstitute, not real infrastructure
- `dotnet-test-utils-validation-methods` — utility skill for validation helpers, not test classes
- `agent-customization` — about VS Code agent files, irrelevant

## Generated Output

### ClinicApi.Tests.Integration/Database/AppointmentRepository.cs

```csharp
using FluentAssertions;
using ClinicApi.Adapters.Database.Entities;
using ClinicApi.Tests.Utils;
using ClinicApi.Tests.Utils.TestData.Builders;
using Xunit;
using Xunit.Abstractions;

namespace ClinicApi.Tests.Integration.Database;

public class AppointmentRepository(
    AppFixture fixture,
    ITestOutputHelper output)
    : IClassFixture<AppFixture>
{
    private readonly IAppointmentRepository _subject = fixture.InitializeAppointmentRepository();

    [Fact]
    public void CreateAppointment()
    {
        var appointment = AppointmentBuilder.Random.Build();
        output.Write("Appointment", appointment);

        var createResult = _subject.Create(appointment);
        _subject.SaveChanges();
        var getResult = _subject.Get(createResult.Id);
        output.Write("Create Result", createResult);
        output.Write("Get Result", getResult);

        createResult.Should().BeEquivalentTo(appointment);
        getResult.Should().BeEquivalentTo(appointment);
    }

    [Fact]
    public void GetAppointmentById_ReturnsAppointment()
    {
        var appointment = fixture.GivenAppointment();
        output.Write("Given Appointment", appointment);

        var getResult = _subject.Get(appointment.Id);
        output.Write("GetById Result", getResult);

        getResult.Should().BeEquivalentTo(appointment);
    }

    [Fact]
    public void GetAppointmentById_UnknownId_ReturnsNull()
    {
        var getResult = _subject.Get(Guid.NewGuid());
        output.Write("GetById Result", getResult);

        getResult.Should().BeNull();
    }

    [Fact]
    public void DeleteAppointment()
    {
        var appointment = fixture.GivenAppointment();
        output.Write("Given Appointment", appointment);

        _subject.Delete(appointment);
        _subject.SaveChanges();
        var getResult = _subject.Get(appointment.Id);
        output.Write("Get Result", getResult);

        getResult.Should().BeNull();
    }
}
```

### ClinicApi.Tests.Integration/AppFixture.cs

```csharp
using ClinicApi.Database;
using Xunit;
using Microsoft.Extensions.DependencyInjection;
using ClinicApi.Core.Entities;
using ClinicApi.Tests.Utils.TestData.Builders;
using ClinicApi.Tests.Utils.TestDoubles.TestContainers;

namespace ClinicApi.Tests.Integration;

public class AppFixture : IAsyncLifetime
{
    public AppFactory App { get; private set; }
    public DatabaseContainer DbContainer { get; }

    public AppFixture()
    {
        DbContainer = new DatabaseContainer();
    }

    public async Task InitializeAsync()
    {
        await DbContainer.Start();
        App = new AppFactory(DbContainer.ConnectionString);

        var scope = App.Services.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await DbContainer.Migrate(dbContext);
    }

    public IAppointmentRepository InitializeAppointmentRepository()
    {
        var scope = App.Services.CreateScope();
        return scope.ServiceProvider.GetRequiredService<IAppointmentRepository>();
    }

    public async Task DisposeAsync()
    {
        await App.DisposeAsync();
        await DbContainer.Stop();
    }

    public Appointment GivenAppointment()
    {
        var repository = InitializeAppointmentRepository();
        var appointment = AppointmentBuilder.Random.Build();
        repository.Create(appointment);
        repository.SaveChanges();
        return appointment;
    }
}
```

### ClinicApi.Tests.Integration/AppFactory.cs

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Logging;
using ClinicApi.Database;

namespace ClinicApi.Tests.Integration;

public class AppFactory(string dbConnectionString)
    : WebApplicationFactory<IApiMarker>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureLogging(logging =>
        {
            logging.ClearProviders();
        });

        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(DbContextOptions<AppDbContext>));
            services.AddDbContext<AppDbContext>(x =>
            {
                x.UseNpgsql(dbConnectionString);
            });
        });
    }
}
```

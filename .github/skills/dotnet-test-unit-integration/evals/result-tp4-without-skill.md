# Test Prompt Result

## Metadata
- **Test Prompt:** "Write integration tests for the PostgreSQL AppointmentRepository adapter in the ClinicApi project using Testcontainers. The repository implements IAppointmentRepository and I need to verify that Create, GetById, and Delete work correctly against a real database."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 26, 2026

## Generated Output

```csharp
using System;
using System.Threading.Tasks;
using ClinicApi.Domain.Models;
using ClinicApi.Domain.Ports;
using ClinicApi.Infrastructure.Repositories;
using FluentAssertions;
using Microsoft.Extensions.DependencyInjection;
using Npgsql;
using Testcontainers.PostgreSql;
using Xunit;

namespace ClinicApi.Tests.Integration.Repositories;

public class AppointmentRepositoryTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgresContainer = new PostgreSqlBuilder()
        .WithImage("postgres:16-alpine")
        .WithDatabase("clinicdb")
        .WithUsername("postgres")
        .WithPassword("postgres")
        .Build();

    private AppointmentRepository _sut = null!;

    public async Task InitializeAsync()
    {
        await _postgresContainer.StartAsync();

        var connectionString = _postgresContainer.GetConnectionString();

        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        await using var command = new NpgsqlCommand(
            """
            CREATE TABLE IF NOT EXISTS appointments (
                id UUID PRIMARY KEY,
                patient_name VARCHAR(200) NOT NULL,
                doctor_name VARCHAR(200) NOT NULL,
                scheduled_at TIMESTAMP WITH TIME ZONE NOT NULL,
                duration_minutes INT NOT NULL,
                notes TEXT
            );
            """, connection);

        await command.ExecuteNonQueryAsync();

        _sut = new AppointmentRepository(connectionString);
    }

    public async Task DisposeAsync()
    {
        await _postgresContainer.DisposeAsync();
    }

    [Fact]
    public async Task Create_ShouldPersistAppointment()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            PatientName = "John Doe",
            DoctorName = "Dr. Smith",
            ScheduledAt = DateTimeOffset.UtcNow.AddDays(1),
            DurationMinutes = 30,
            Notes = "Initial consultation"
        };

        // Act
        await _sut.Create(appointment);

        // Assert
        var result = await _sut.GetById(appointment.Id);
        result.Should().NotBeNull();
        result!.Id.Should().Be(appointment.Id);
        result.PatientName.Should().Be(appointment.PatientName);
        result.DoctorName.Should().Be(appointment.DoctorName);
        result.ScheduledAt.Should().BeCloseTo(appointment.ScheduledAt, TimeSpan.FromSeconds(1));
        result.DurationMinutes.Should().Be(appointment.DurationMinutes);
        result.Notes.Should().Be(appointment.Notes);
    }

    [Fact]
    public async Task GetById_WhenAppointmentExists_ShouldReturnAppointment()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            PatientName = "Jane Doe",
            DoctorName = "Dr. Johnson",
            ScheduledAt = DateTimeOffset.UtcNow.AddDays(3),
            DurationMinutes = 45,
            Notes = "Follow-up visit"
        };
        await _sut.Create(appointment);

        // Act
        var result = await _sut.GetById(appointment.Id);

        // Assert
        result.Should().NotBeNull();
        result!.Id.Should().Be(appointment.Id);
        result.PatientName.Should().Be("Jane Doe");
        result.DoctorName.Should().Be("Dr. Johnson");
    }

    [Fact]
    public async Task GetById_WhenAppointmentDoesNotExist_ShouldReturnNull()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();

        // Act
        var result = await _sut.GetById(nonExistentId);

        // Assert
        result.Should().BeNull();
    }

    [Fact]
    public async Task Delete_WhenAppointmentExists_ShouldRemoveAppointment()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            PatientName = "Bob Williams",
            DoctorName = "Dr. Brown",
            ScheduledAt = DateTimeOffset.UtcNow.AddDays(7),
            DurationMinutes = 60,
            Notes = "Annual checkup"
        };
        await _sut.Create(appointment);

        // Act
        await _sut.Delete(appointment.Id);

        // Assert
        var result = await _sut.GetById(appointment.Id);
        result.Should().BeNull();
    }

    [Fact]
    public async Task Delete_WhenAppointmentDoesNotExist_ShouldNotThrow()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();

        // Act
        var act = () => _sut.Delete(nonExistentId);

        // Assert
        await act.Should().NotThrowAsync();
    }
}
```

### Required NuGet Packages

```xml
<PackageReference Include="FluentAssertions" Version="6.*" />
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.*" />
<PackageReference Include="Npgsql" Version="8.*" />
<PackageReference Include="Testcontainers.PostgreSql" Version="3.*" />
<PackageReference Include="xunit" Version="2.*" />
<PackageReference Include="xunit.runner.visualstudio" Version="2.*" />
```

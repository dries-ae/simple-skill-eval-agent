# Test Prompt Result

## Metadata
- **Test Prompt:** "I need unit integration tests for the PATCH /api/invoices/{id} endpoint. The InvoicePatchDto has optional fields. Use InvoicePatchDtoBuilder for the request body and validate the response with ValidateContent. Also verify that the FakeInvoiceRepository received the update call."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using NSubstitute;
using Xunit;

namespace Api.Tests.UnitIntegration.Invoices;

public class PatchInvoiceTests : IClassFixture<ApiFixture>
{
    private readonly ApiFixture _fixture;
    private readonly HttpClient _client;

    public PatchInvoiceTests(ApiFixture fixture)
    {
        _fixture = fixture;
        _client = fixture.CreateClient();
    }

    [Fact]
    public async Task PatchInvoice_WithAllFields_ReturnsOkAndUpdatesRepository()
    {
        // Arrange
        var invoiceId = Guid.NewGuid();
        var existingInvoice = new Invoice
        {
            Id = invoiceId,
            InvoiceNumber = "INV-001",
            Amount = 100.00m,
            Description = "Original description",
            Status = "Draft"
        };

        _fixture.FakeInvoiceRepository.GetByIdAsync(invoiceId)
            .Returns(existingInvoice);

        _fixture.FakeInvoiceRepository.UpdateAsync(Arg.Any<Invoice>())
            .Returns(Task.CompletedTask);

        var patchDto = new InvoicePatchDtoBuilder()
            .WithAmount(250.00m)
            .WithDescription("Updated description")
            .WithStatus("Sent")
            .Build();

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchDto);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var content = await response.ValidateContent<InvoiceDto>();
        content.Id.Should().Be(invoiceId);
        content.Amount.Should().Be(250.00m);
        content.Description.Should().Be("Updated description");
        content.Status.Should().Be("Sent");

        await _fixture.FakeInvoiceRepository.Received(1).UpdateAsync(Arg.Is<Invoice>(i =>
            i.Id == invoiceId &&
            i.Amount == 250.00m &&
            i.Description == "Updated description" &&
            i.Status == "Sent"));
    }

    [Fact]
    public async Task PatchInvoice_WithOnlyAmount_ReturnsOkAndUpdatesOnlyAmount()
    {
        // Arrange
        var invoiceId = Guid.NewGuid();
        var existingInvoice = new Invoice
        {
            Id = invoiceId,
            InvoiceNumber = "INV-002",
            Amount = 100.00m,
            Description = "Original description",
            Status = "Draft"
        };

        _fixture.FakeInvoiceRepository.GetByIdAsync(invoiceId)
            .Returns(existingInvoice);

        _fixture.FakeInvoiceRepository.UpdateAsync(Arg.Any<Invoice>())
            .Returns(Task.CompletedTask);

        var patchDto = new InvoicePatchDtoBuilder()
            .WithAmount(500.00m)
            .Build();

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchDto);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var content = await response.ValidateContent<InvoiceDto>();
        content.Id.Should().Be(invoiceId);
        content.Amount.Should().Be(500.00m);
        content.Description.Should().Be("Original description");
        content.Status.Should().Be("Draft");

        await _fixture.FakeInvoiceRepository.Received(1).UpdateAsync(Arg.Is<Invoice>(i =>
            i.Id == invoiceId &&
            i.Amount == 500.00m));
    }

    [Fact]
    public async Task PatchInvoice_WithOnlyDescription_ReturnsOkAndUpdatesOnlyDescription()
    {
        // Arrange
        var invoiceId = Guid.NewGuid();
        var existingInvoice = new Invoice
        {
            Id = invoiceId,
            InvoiceNumber = "INV-003",
            Amount = 200.00m,
            Description = "Old description",
            Status = "Draft"
        };

        _fixture.FakeInvoiceRepository.GetByIdAsync(invoiceId)
            .Returns(existingInvoice);

        _fixture.FakeInvoiceRepository.UpdateAsync(Arg.Any<Invoice>())
            .Returns(Task.CompletedTask);

        var patchDto = new InvoicePatchDtoBuilder()
            .WithDescription("New description")
            .Build();

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchDto);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var content = await response.ValidateContent<InvoiceDto>();
        content.Id.Should().Be(invoiceId);
        content.Amount.Should().Be(200.00m);
        content.Description.Should().Be("New description");

        await _fixture.FakeInvoiceRepository.Received(1).UpdateAsync(Arg.Is<Invoice>(i =>
            i.Id == invoiceId &&
            i.Description == "New description"));
    }

    [Fact]
    public async Task PatchInvoice_WithEmptyBody_ReturnsOkWithNoChanges()
    {
        // Arrange
        var invoiceId = Guid.NewGuid();
        var existingInvoice = new Invoice
        {
            Id = invoiceId,
            InvoiceNumber = "INV-004",
            Amount = 300.00m,
            Description = "Unchanged",
            Status = "Draft"
        };

        _fixture.FakeInvoiceRepository.GetByIdAsync(invoiceId)
            .Returns(existingInvoice);

        _fixture.FakeInvoiceRepository.UpdateAsync(Arg.Any<Invoice>())
            .Returns(Task.CompletedTask);

        var patchDto = new InvoicePatchDtoBuilder().Build();

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchDto);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var content = await response.ValidateContent<InvoiceDto>();
        content.Id.Should().Be(invoiceId);
        content.Amount.Should().Be(300.00m);
        content.Description.Should().Be("Unchanged");
        content.Status.Should().Be("Draft");

        await _fixture.FakeInvoiceRepository.Received(1).UpdateAsync(Arg.Any<Invoice>());
    }

    [Fact]
    public async Task PatchInvoice_WithNonExistentId_ReturnsNotFound()
    {
        // Arrange
        var invoiceId = Guid.NewGuid();

        _fixture.FakeInvoiceRepository.GetByIdAsync(invoiceId)
            .Returns((Invoice?)null);

        var patchDto = new InvoicePatchDtoBuilder()
            .WithAmount(100.00m)
            .Build();

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchDto);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);

        await _fixture.FakeInvoiceRepository.DidNotReceive().UpdateAsync(Arg.Any<Invoice>());
    }
}
```

### InvoicePatchDtoBuilder

```csharp
namespace Api.Tests.Builders;

public class InvoicePatchDtoBuilder
{
    private decimal? _amount;
    private string? _description;
    private string? _status;

    public InvoicePatchDtoBuilder WithAmount(decimal amount)
    {
        _amount = amount;
        return this;
    }

    public InvoicePatchDtoBuilder WithDescription(string description)
    {
        _description = description;
        return this;
    }

    public InvoicePatchDtoBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public InvoicePatchDto Build()
    {
        return new InvoicePatchDto
        {
            Amount = _amount,
            Description = _description,
            Status = _status
        };
    }
}
```

### ValidateContent Extension Method

```csharp
using System.Net.Http.Json;
using FluentAssertions;

namespace Api.Tests.Extensions;

public static class HttpResponseMessageExtensions
{
    public static async Task<T> ValidateContent<T>(this HttpResponseMessage response)
    {
        response.IsSuccessStatusCode.Should().BeTrue(
            $"Expected success status code but got {response.StatusCode}");

        var content = await response.Content.ReadFromJsonAsync<T>();
        content.Should().NotBeNull();

        return content!;
    }
}
```

### ApiFixture

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using NSubstitute;

namespace Api.Tests.UnitIntegration;

public class ApiFixture : WebApplicationFactory<Program>
{
    public IInvoiceRepository FakeInvoiceRepository { get; } = Substitute.For<IInvoiceRepository>();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            services.AddSingleton(FakeInvoiceRepository);
        });
    }
}
```

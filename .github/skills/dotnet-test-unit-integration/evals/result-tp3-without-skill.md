# Test Prompt Result

## Metadata
- **Test Prompt:** "Add unit integration tests for the Invoice PATCH endpoint."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace Api.Tests.Integration;

public class PatchInvoiceTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    private readonly WebApplicationFactory<Program> _factory;

    public PatchInvoiceTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace real dependencies with test doubles as needed
                // e.g., services.AddScoped<IInvoiceRepository, FakeInvoiceRepository>();
            });
        });
        _client = _factory.CreateClient();
    }

    [Fact]
    public async Task PatchInvoice_WithValidPayload_ReturnsOk()
    {
        // Arrange
        var invoiceId = await CreateTestInvoice();
        var patchPayload = new
        {
            Description = "Updated description",
            DueDate = DateTime.UtcNow.AddDays(30)
        };

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchPayload);

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);

        var updatedInvoice = await response.Content.ReadFromJsonAsync<InvoiceResponse>();
        Assert.NotNull(updatedInvoice);
        Assert.Equal("Updated description", updatedInvoice.Description);
    }

    [Fact]
    public async Task PatchInvoice_WithNonExistentId_ReturnsNotFound()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();
        var patchPayload = new
        {
            Description = "Updated description"
        };

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{nonExistentId}", patchPayload);

        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    [Fact]
    public async Task PatchInvoice_WithInvalidPayload_ReturnsBadRequest()
    {
        // Arrange
        var invoiceId = await CreateTestInvoice();
        var invalidPayload = new
        {
            Amount = -100 // Negative amount should be invalid
        };

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", invalidPayload);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    [Fact]
    public async Task PatchInvoice_WithEmptyBody_ReturnsBadRequest()
    {
        // Arrange
        var invoiceId = await CreateTestInvoice();

        // Act
        var response = await _client.PatchAsJsonAsync<object?>($"/api/invoices/{invoiceId}", null);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    [Fact]
    public async Task PatchInvoice_UpdatesOnlyProvidedFields()
    {
        // Arrange
        var invoiceId = await CreateTestInvoice();
        var originalResponse = await _client.GetFromJsonAsync<InvoiceResponse>($"/api/invoices/{invoiceId}");

        var patchPayload = new
        {
            Description = "Only this field changes"
        };

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchPayload);

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);

        var updatedInvoice = await response.Content.ReadFromJsonAsync<InvoiceResponse>();
        Assert.NotNull(updatedInvoice);
        Assert.Equal("Only this field changes", updatedInvoice.Description);
        Assert.Equal(originalResponse!.Amount, updatedInvoice.Amount); // Unchanged field preserved
    }

    [Fact]
    public async Task PatchInvoice_WithInvalidId_ReturnsBadRequest()
    {
        // Arrange
        var patchPayload = new
        {
            Description = "Updated"
        };

        // Act
        var response = await _client.PatchAsJsonAsync("/api/invoices/not-a-guid", patchPayload);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    [Fact]
    public async Task PatchInvoice_UpdateStatus_ReturnsOk()
    {
        // Arrange
        var invoiceId = await CreateTestInvoice();
        var patchPayload = new
        {
            Status = "Paid"
        };

        // Act
        var response = await _client.PatchAsJsonAsync($"/api/invoices/{invoiceId}", patchPayload);

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);

        var updatedInvoice = await response.Content.ReadFromJsonAsync<InvoiceResponse>();
        Assert.NotNull(updatedInvoice);
        Assert.Equal("Paid", updatedInvoice.Status);
    }

    private async Task<Guid> CreateTestInvoice()
    {
        var newInvoice = new
        {
            InvoiceNumber = $"INV-{Guid.NewGuid():N}",
            Description = "Test invoice",
            Amount = 250.00m,
            DueDate = DateTime.UtcNow.AddDays(30),
            Status = "Draft"
        };

        var response = await _client.PostAsJsonAsync("/api/invoices", newInvoice);
        response.EnsureSuccessStatusCode();

        var created = await response.Content.ReadFromJsonAsync<InvoiceResponse>();
        return created!.Id;
    }
}

public class InvoiceResponse
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public DateTime DueDate { get; set; }
    public string Status { get; set; } = string.Empty;
}
```

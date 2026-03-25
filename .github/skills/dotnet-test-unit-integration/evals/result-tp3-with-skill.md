# Test Prompt Result

## Metadata
- **Test Prompt:** "Add unit integration tests for the Invoice PATCH endpoint."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using InvoiceApi.Core.Invoices;
using InvoiceApi.Tests.Utils;
using InvoiceApi.Tests.Utils.TestData.Builders;
using InvoiceApi.Tests.Utils.Validation;

namespace InvoiceApi.Tests.Unit.Integration.Invoices;

[Collection(ApiCollectionFixture.Identifier)]
public class Invoice_Patch
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    private readonly Invoice _givenInvoice;

    public Invoice_Patch(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeInvoiceRepository.Initialise();

        _givenInvoice = _fixture.FakeInvoiceRepository
            .Given(InvoiceBuilder.Random.Build());

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/invoices/");
        _requestHelper.AuthorizeHttpClient(_givenInvoice.OwnerId, UserRole.User.ToString());
    }

    [Fact]
    public async Task Patch_Invoice_UpdatesInvoice()
    {
        // Arrange
        var request = InvoicePatchDtoBuilder.Random.Build();

        // Act
        var response = await _requestHelper.PatchAsync<InvoiceDto>(request, _givenInvoice.Id, HttpStatusCode.OK);

        // Assert
        var updatedInvoice = _fixture.FakeInvoiceRepository.Get(response.Id);

        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Get(_givenInvoice.Id);
        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Update(Arg.Is<Invoice>(x => x.ValidateContent(request)));

        response.Should().BeEquivalentTo(updatedInvoice);
    }

    [Fact]
    public async Task Patch_Invoice_WithPartialUpdate_UpdatesOnlyProvidedFields()
    {
        // Arrange
        var request = InvoicePatchDtoBuilder.Random
            .With(x => x.Description = "Updated description")
            .Build();

        // Act
        var response = await _requestHelper.PatchAsync<InvoiceDto>(request, _givenInvoice.Id, HttpStatusCode.OK);

        // Assert
        var updatedInvoice = _fixture.FakeInvoiceRepository.Get(response.Id);

        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Update(Arg.Is<Invoice>(x => x.ValidateContent(request)));

        response.Should().BeEquivalentTo(updatedInvoice);
    }

    [Fact]
    public async Task Patch_Invoice_ForUnknownId_ReturnsNotFound()
    {
        // Arrange
        var unknownId = Guid.NewGuid();
        var request = InvoicePatchDtoBuilder.Random.Build();

        _fixture.FakeInvoiceRepository.Substitute
            .Get(unknownId)
            .ReturnsNull();

        // Act
        var response = await _requestHelper.PatchAsync<ProblemDetails>(request, unknownId, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Get(unknownId);
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());

        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"PATCH /api/invoices/{unknownId}");
    }

    [Fact]
    public async Task Patch_Invoice_WithoutRequiredProperties_ReturnsBadRequest()
    {
        // Arrange
        var request = new {};

        // Act
        var response = await _requestHelper.PatchAsync<ValidationProblemDetails>(request, _givenInvoice.Id, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());

        response.ValidateContains("Amount", "The Amount field is required.");
    }

    [Fact]
    public async Task Patch_Invoice_WithInvalidData_ReturnsBadRequest()
    {
        // Arrange
        var request = InvoicePatchDtoBuilder.Random
            .With(x => x.Amount = -1)
            .Build();

        // Act
        var response = await _requestHelper.PatchAsync<ValidationProblemDetails>(request, _givenInvoice.Id, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Get(_givenInvoice.Id);
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());

        response.ValidateBadRequest("Invalid data - Amount must be a positive value");
    }

    [Fact]
    public async Task Patch_Invoice_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        var request = InvoicePatchDtoBuilder.Random.Build();

        _fixture.FakeInvoiceRepository.Substitute
            .Update(Arg.Any<Invoice>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.PatchAsync(request, _givenInvoice.Id, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Patch_Invoice_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        var request = InvoicePatchDtoBuilder.Random.Build();

        // Act
        await _requestHelper.PatchAsync(request, _givenInvoice.Id, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());
    }

    [Fact]
    public async Task Patch_Invoice_ForDifferentUser_ReturnsForbidden()
    {
        // Arrange
        var differentUserId = Guid.NewGuid();
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(differentUserId);

        var request = InvoicePatchDtoBuilder.Random.Build();

        // Act
        var response = await _requestHelper.PatchAsync<ProblemDetails>(request, _givenInvoice.Id, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Get(_givenInvoice.Id);
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"PATCH /api/invoices/{_givenInvoice.Id}");
    }
}
```

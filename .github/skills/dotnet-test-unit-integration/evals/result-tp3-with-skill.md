# Test Prompt Result

## Metadata
- **Test Prompt:** "I need unit integration tests for the PATCH /api/invoices/{id} endpoint. The InvoicePatchDto has optional fields. Use InvoicePatchDtoBuilder for the request body and validate the response with ValidateContent. Also verify that the FakeInvoiceRepository received the update call."
- **Mode:** With Skill
- **Skill:** `dotnet-test-unit-integration`
- **Generated at:** March 20, 2026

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
        _requestHelper.AuthorizeHttpClient(_givenInvoice.Id, UserRole.User.ToString());
    }

    [Fact]
    public async Task Patch_Invoice_UpdatesInvoice()
    {
        // Arrange
        var request = InvoicePatchDtoBuilder.Random.Build();

        // Act
        var response = await _requestHelper.PatchAsync<InvoiceDto>(_givenInvoice.Id, request, HttpStatusCode.OK);

        // Assert
        response.ValidateContent(_givenInvoice, request);

        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Update(Arg.Is<Invoice>(x => x.ValidateContent(request)));

        var updatedInvoice = _fixture.FakeInvoiceRepository.Get(response.Id);
        updatedInvoice.ValidateContent(request);
    }

    [Fact]
    public async Task Patch_Invoice_WithoutOptionalFields_UpdatesInvoice()
    {
        // Arrange
        var request = new {};

        // Act
        var response = await _requestHelper.PatchAsync<InvoiceDto>(_givenInvoice.Id, request, HttpStatusCode.OK);

        // Assert
        response.ValidateContent(_givenInvoice);

        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Update(Arg.Any<Invoice>());
    }

    [Fact]
    public async Task Patch_Invoice_WithPartialFields_UpdatesOnlyProvidedFields()
    {
        // Arrange
        var request = InvoicePatchDtoBuilder.Random
            .With(x => x.Description = "Updated description")
            .Build();

        // Act
        var response = await _requestHelper.PatchAsync<InvoiceDto>(_givenInvoice.Id, request, HttpStatusCode.OK);

        // Assert
        response.ValidateContent(_givenInvoice, request);

        _fixture.FakeInvoiceRepository.Substitute
            .Received(1).Update(Arg.Is<Invoice>(x => x.ValidateContent(request)));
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
        var response = await _requestHelper.PatchAsync<ProblemDetails>(unknownId, request, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());

        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"PATCH /api/invoices/{unknownId}");
    }

    [Fact]
    public async Task Patch_Invoice_WithInvalidData_ReturnsBadRequest()
    {
        // Arrange
        var request = InvoicePatchDtoBuilder.Random
            .With(x => x.Amount = -1)
            .Build();

        // Act
        var response = await _requestHelper.PatchAsync<ValidationProblemDetails>(_givenInvoice.Id, request, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());

        response.ValidateContains("Amount", "The field Amount must be a positive number.");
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
        await _requestHelper.PatchAsync(_givenInvoice.Id, request, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Patch_Invoice_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        var request = InvoicePatchDtoBuilder.Random.Build();

        // Act
        await _requestHelper.PatchAsync(_givenInvoice.Id, request, HttpStatusCode.Unauthorized);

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
        var response = await _requestHelper.PatchAsync<ProblemDetails>(_givenInvoice.Id, request, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeInvoiceRepository.Substitute
            .DidNotReceive().Update(Arg.Any<Invoice>());

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"PATCH /api/invoices/{_givenInvoice.Id}");
    }
}
```

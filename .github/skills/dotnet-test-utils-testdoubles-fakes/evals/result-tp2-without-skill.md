# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a Fake for my IEmailNotificationService port. It has two async methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateEmailAsync(string email) which returns Task<bool>. Generate the Fake class for use in my unit integration tests."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
public interface IEmailNotificationService
{
    Task<bool> SendEmailAsync(string recipient, string subject, string body);
    Task<bool> ValidateEmailAsync(string email);
}
```

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

public class FakeEmailNotificationService : IEmailNotificationService
{
    private readonly List<SentEmail> _sentEmails = new();
    private readonly List<string> _validatedEmails = new();

    public bool SendEmailResult { get; set; } = true;
    public bool ValidateEmailResult { get; set; } = true;
    public Func<string, string, string, Task<bool>>? SendEmailHandler { get; set; }
    public Func<string, Task<bool>>? ValidateEmailHandler { get; set; }

    public IReadOnlyList<SentEmail> SentEmails => _sentEmails;
    public IReadOnlyList<string> ValidatedEmails => _validatedEmails;

    public Task<bool> SendEmailAsync(string recipient, string subject, string body)
    {
        _sentEmails.Add(new SentEmail(recipient, subject, body));

        if (SendEmailHandler is not null)
        {
            return SendEmailHandler(recipient, subject, body);
        }

        return Task.FromResult(SendEmailResult);
    }

    public Task<bool> ValidateEmailAsync(string email)
    {
        _validatedEmails.Add(email);

        if (ValidateEmailHandler is not null)
        {
            return ValidateEmailHandler(email);
        }

        return Task.FromResult(ValidateEmailResult);
    }

    public void Reset()
    {
        _sentEmails.Clear();
        _validatedEmails.Clear();
        SendEmailResult = true;
        ValidateEmailResult = true;
        SendEmailHandler = null;
        ValidateEmailHandler = null;
    }

    public record SentEmail(string Recipient, string Subject, string Body);
}
```

### Usage Example

```csharp
[Fact]
public async Task Should_send_email_successfully()
{
    // Arrange
    var fakeEmailService = new FakeEmailNotificationService();
    fakeEmailService.SendEmailResult = true;

    var sut = new SomeServiceThatUsesEmail(fakeEmailService);

    // Act
    var result = await sut.NotifyUserAsync("user@example.com", "Welcome", "Hello!");

    // Assert
    Assert.True(result);
    Assert.Single(fakeEmailService.SentEmails);
    Assert.Equal("user@example.com", fakeEmailService.SentEmails[0].Recipient);
    Assert.Equal("Welcome", fakeEmailService.SentEmails[0].Subject);
    Assert.Equal("Hello!", fakeEmailService.SentEmails[0].Body);
}

[Fact]
public async Task Should_validate_email()
{
    // Arrange
    var fakeEmailService = new FakeEmailNotificationService();
    fakeEmailService.ValidateEmailResult = false;

    var sut = new SomeServiceThatUsesEmail(fakeEmailService);

    // Act
    var result = await sut.CheckEmailAsync("invalid-email");

    // Assert
    Assert.False(result);
    Assert.Single(fakeEmailService.ValidatedEmails);
    Assert.Equal("invalid-email", fakeEmailService.ValidatedEmails[0]);
}
```

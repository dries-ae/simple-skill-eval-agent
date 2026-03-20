# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension class for a Customer entity that can validate a Customer against another Customer, a CustomerCreateDto, and a CustomerPatchDto. The Customer has an Id (Guid) and a CreatedAt (DateTime) that are generated server-side."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
public static class CustomerValidationExtensions
{
    public static void ShouldBeEquivalentTo(this Customer actual, Customer expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        actual.Id.Should().Be(expected.Id);
        actual.FirstName.Should().Be(expected.FirstName);
        actual.LastName.Should().Be(expected.LastName);
        actual.Email.Should().Be(expected.Email);
        actual.PhoneNumber.Should().Be(expected.PhoneNumber);
        actual.CreatedAt.Should().Be(expected.CreatedAt);
    }

    public static void ShouldBeEquivalentTo(this Customer actual, CustomerCreateDto expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        // Id is server-generated, so we only verify it's set
        actual.Id.Should().NotBeEmpty();

        actual.FirstName.Should().Be(expected.FirstName);
        actual.LastName.Should().Be(expected.LastName);
        actual.Email.Should().Be(expected.Email);
        actual.PhoneNumber.Should().Be(expected.PhoneNumber);

        // CreatedAt is server-generated, so we only verify it's set
        actual.CreatedAt.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
    }

    public static void ShouldBeEquivalentTo(this Customer actual, CustomerPatchDto expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        // Id is not part of the patch DTO, so we only verify it's still set
        actual.Id.Should().NotBeEmpty();

        if (expected.FirstName is not null)
            actual.FirstName.Should().Be(expected.FirstName);

        if (expected.LastName is not null)
            actual.LastName.Should().Be(expected.LastName);

        if (expected.Email is not null)
            actual.Email.Should().Be(expected.Email);

        if (expected.PhoneNumber is not null)
            actual.PhoneNumber.Should().Be(expected.PhoneNumber);
    }
}
```

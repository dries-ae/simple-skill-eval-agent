# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the `Customer` domain entity using Bogus to generate random realistic data for Name, Email, and PhoneNumber properties."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using Bogus;

namespace MyProject.Tests.TestUtils;

public static class CustomerTestDataFactory
{
    private static readonly Faker _faker = new();

    public static Customer Create(
        string? name = null,
        string? email = null,
        string? phoneNumber = null)
    {
        return new Customer
        {
            Name = name ?? _faker.Person.FullName,
            Email = email ?? _faker.Internet.Email(),
            PhoneNumber = phoneNumber ?? _faker.Phone.PhoneNumber()
        };
    }

    public static List<Customer> CreateMany(int count = 3)
    {
        return Enumerable.Range(0, count)
            .Select(_ => Create())
            .ToList();
    }
}
```

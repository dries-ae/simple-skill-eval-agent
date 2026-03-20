# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the Customer entity with a Random preset that generates realistic test data using Bogus. The builder should support With methods for overriding Name, Email, and CreatedAt properties."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

```csharp
using Bogus;

public class CustomerBuilder
{
    private string _name;
    private string _email;
    private DateTime _createdAt;
    private Guid _id;

    private CustomerBuilder()
    {
    }

    public static CustomerBuilder Random()
    {
        var faker = new Faker();
        return new CustomerBuilder
        {
            _id = Guid.NewGuid(),
            _name = faker.Person.FullName,
            _email = faker.Internet.Email(),
            _createdAt = faker.Date.Past(2)
        };
    }

    public CustomerBuilder WithName(string name)
    {
        _name = name;
        return this;
    }

    public CustomerBuilder WithEmail(string email)
    {
        _email = email;
        return this;
    }

    public CustomerBuilder WithCreatedAt(DateTime createdAt)
    {
        _createdAt = createdAt;
        return this;
    }

    public Customer Build()
    {
        return new Customer
        {
            Id = _id,
            Name = _name,
            Email = _email,
            CreatedAt = _createdAt
        };
    }
}
```

### Usage Example

```csharp
// Create a customer with all random data
var customer = CustomerBuilder.Random().Build();

// Create a customer with a specific name
var namedCustomer = CustomerBuilder.Random()
    .WithName("John Doe")
    .Build();

// Create a customer with specific email and creation date
var specificCustomer = CustomerBuilder.Random()
    .WithEmail("test@example.com")
    .WithCreatedAt(new DateTime(2025, 1, 15))
    .Build();
```

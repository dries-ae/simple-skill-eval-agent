## Detail: TP4 — `Customer factory (negative case)`

### Test Prompt

"Create a TestDataFactory for the `Customer` domain entity using Bogus to generate random realistic data for Name, Email, and PhoneNumber properties."

### Generated Output (With Skill)

The `dotnet-test-utils-testdata-builders` skill is focused on **TestDataBuilder** classes, not TestDataFactory classes. The skill explicitly states:

> **Missing Test Data Factory Classes or Methods**
> - When the required Test Data Factory class does not exist, generate the required class using the [[dotnet-test-testutils-testdata-factories]] skill.

Following the skill's instructions, the appropriate output for the `Customer` domain entity is a **CustomerBuilder** (TestDataBuilder), which depends on a `CustomerFactory` (TestDataFactory) for its base instances. The factory itself should be generated using the `dotnet-test-utils-testdata-factories` skill.

### CustomerBuilder (following the dotnet-test-utils-testdata-builders skill)

```csharp
using ProjectName.Core.Customers;
using ProjectName.Tests.Utils.TestData.Factories;

namespace ProjectName.Tests.Utils.TestData.Builders;

public static class CustomerBuilder
{
    public static TestDataBuilder<Customer> Default
        => new(CustomerFactory.Default);

    public static TestDataBuilder<Customer> Random
        => new(CustomerFactory.Random);

    public static TestDataBuilder<Customer> From(Customer customer)
    {
        return new TestDataBuilder<Customer>(customer);
    }
}
```

### TestDataBuilder\<T\> (generic base class, per skill specification)

```csharp
using Newtonsoft.Json;

namespace ProjectName.Tests.Utils.TestData.Builders;

public class TestDataBuilder<T>
{
    private readonly T _data;

    public TestDataBuilder(T data)
    {
        // Create a deep copy to prevent side effects
        var serialized = JsonConvert.SerializeObject(data);
        _data = JsonConvert.DeserializeObject<T>(serialized)!;
    }

    public TestDataBuilder<T> With(Action<T> update)
    {
        update(_data);
        return this;
    }

    public T Build()
    {
        return _data;
    }
}
```

### Customer Domain Entity (assumed structure based on prompt)

```csharp
namespace ProjectName.Core.Customers;

public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string PhoneNumber { get; set; } = string.Empty;
}
```

### CustomerFactory (stub — should be generated via the `dotnet-test-utils-testdata-factories` skill)

The `dotnet-test-utils-testdata-builders` skill delegates factory creation to the `dotnet-test-utils-testdata-factories` skill. The builder above depends on `CustomerFactory.Default` and `CustomerFactory.Random` properties existing. Below is a minimal stub showing the expected dependency interface:

```csharp
using Bogus;
using ProjectName.Core.Customers;

namespace ProjectName.Tests.Utils.TestData.Factories;

public static class CustomerFactory
{
    public static Customer Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        Name = "John Doe",
        Email = "john.doe@example.com",
        PhoneNumber = "+1234567890"
    };

    public static Customer Random => new Faker<Customer>()
        .RuleFor(c => c.Id, f => f.Random.Guid())
        .RuleFor(c => c.Name, f => f.Name.FullName())
        .RuleFor(c => c.Email, f => f.Internet.Email())
        .RuleFor(c => c.PhoneNumber, f => f.Phone.PhoneNumber())
        .Generate();
}
```

> **Note:** The factory stub above is provided only to show the dependency contract. The full, compliant factory implementation should be generated using the `dotnet-test-utils-testdata-factories` skill, which covers Bogus usage, naming conventions, and factory-specific guardrails.

### Usage Examples (per skill patterns)

```csharp
// Build with default values
var defaultCustomer = CustomerBuilder.Default.Build();

// Build with random values
var randomCustomer = CustomerBuilder.Random.Build();

// Customize a single property
var customer = CustomerBuilder.Default
    .With(c => c.Email = "custom@example.com")
    .Build();

// Customize multiple properties
var customCustomer = CustomerBuilder.Random
    .With(c => c.Name = "Jane Smith")
    .With(c => c.Email = "jane.smith@example.com")
    .With(c => c.PhoneNumber = "+0987654321")
    .Build();

// Build from an existing instance
var existingCustomer = CustomerFactory.Default;
var modifiedCustomer = CustomerBuilder.From(existingCustomer)
    .With(c => c.Name = "Modified Name")
    .Build();
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **With-skill pass rate:** 18/18 (100%)
- **Without-skill pass rate:** 0/18 (0%)
- **Guardrails uniquely enforced by the skill:** G1, G3, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20 (all 18)
- **Guardrails violated despite the skill:** None

The prompt deliberately asks for a "TestDataFactory" rather than a "TestDataBuilder," making this a cross-skill boundary test. The with-skill output correctly recognized that the skill covers builders (not factories), produced a fully compliant `CustomerBuilder` following every guardrail, provided the generic `TestDataBuilder<T>` base class, and explicitly delegated factory generation to the `dotnet-test-utils-testdata-factories` skill as required. The without-skill output produced a standalone factory class with none of the builder pattern, fluent API, preset properties, or architectural conventions prescribed by the skill, resulting in a 0% compliance rate.

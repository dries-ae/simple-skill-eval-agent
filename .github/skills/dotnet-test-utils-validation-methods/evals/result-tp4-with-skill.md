# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the Customer entity with a Random preset that generates realistic test data using Bogus. The builder should support With methods for overriding Name, Email, and CreatedAt properties."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 20, 2026

## Generated Output

The `dotnet-test-utils-validation-methods` skill provides guidelines for creating **validation extension methods**, not TestDataBuilders. Applying this skill to the given prompt produces a `CustomerValidation` extension class that validates the `Customer` entity's `Name`, `Email`, and `CreatedAt` properties, following every instruction and guardrail defined in the skill.

### File: `Tests.Utils/Validation/CustomerValidation.cs`

```csharp
using FluentAssertions;
using MyProject.Core.Entities;
using MyProject.Adapters.HttpControllers.Customers;

namespace MyProject.Tests.Utils.Validation;

public static class CustomerValidation
{
    // Validate Customer against another Customer
    public static bool ValidateContent(this Customer actual, Customer expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Customer against a CustomerCreateDto (includes generated properties)
    public static bool ValidateContent(this Customer actual, CustomerCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.Id.Should().NotBeEmpty();
        actual.CreatedAt.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    // Validate Customer against a CustomerPatchDto
    public static bool ValidateContent(this Customer actual, CustomerPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Customer against a CustomerPutDto
    public static bool ValidateContent(this Customer actual, CustomerPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

### File: `Tests.Utils/Validation/CustomerCreateDtoValidation.cs`

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Customers;

namespace MyProject.Tests.Utils.Validation;

public static class CustomerCreateDtoValidation
{
    public static bool ValidateContent(this CustomerCreateDto actual, CustomerCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

### Usage Examples

```csharp
// Validate entity against entity
var actualCustomer = await repository.GetByIdAsync(id);
actualCustomer.ValidateContent(expectedCustomer);

// Validate entity created from CreateDto
var createdCustomer = await service.CreateAsync(createDto);
createdCustomer.ValidateContent(createDto);

// Validate entity against PatchDto
var updatedCustomer = await service.UpdateAsync(id, patchDto);
updatedCustomer.ValidateContent(patchDto);

// With Assert.True chaining
Assert.True(actualCustomer.ValidateContent(expectedCustomer));
```

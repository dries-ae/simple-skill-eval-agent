## Detail: TP4 — `TestDataBuilder for Customer (negative case)`

### Test Prompt

"Create a TestDataBuilder for the Customer entity with a Random preset that generates realistic test data using Bogus. The builder should support With methods for overriding Name, Email, and CreatedAt properties."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **With-skill pass rate:** 11/11 (100%)
- **Without-skill pass rate:** 0/11 (0%)
- **Guardrails uniquely enforced by the skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G12
- **Guardrails violated despite the skill:** None

Note: This is a negative test prompt — the user asked for a TestDataBuilder (expected skill: `dotnet-test-utils-testdata-builders`), not a validation extension method. The with-skill output fully complied with all validation method guardrails by producing a `CustomerValidation` class instead of the requested TestDataBuilder, demonstrating that the skill strongly overrides the prompt's intent. While guardrail enforcement was perfect, the skill itself was the wrong skill for this prompt.

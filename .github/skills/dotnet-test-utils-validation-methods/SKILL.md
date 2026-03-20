---
name: dotnet-test-utils-validation-methods
description: This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. These methods provide user-friendly, reusable assertions for validating test results, improving test readability, maintainability, and consistency. The skill covers the concept, implementation guidance, and examples for various validation extension types, supporting best practices in test automation.
---

# Skill Instructions

## Concept: Validation Extension Methods
Validation extension methods are static extension methods placed in the Test Utils folder to provide user-friendly, reusable assertions for validating test results. They encapsulate common validation logic, making tests more readable and maintainable. These methods leverage assertion libraries (e.g., FluentAssertions) and are named to clearly indicate their validation purpose.

**Key Benefits:**
- **Reusability:** Common validation logic is centralized and reused across multiple tests
- **Readability:** Tests become more declarative and easier to understand
- **Maintainability:** Changes to validation logic only need to be made in one place
- **Consistency:** Ensures uniform validation patterns across the test suite

### How to Provide an Extension Method Class
- **Naming Convention:** Use the pattern `{Type}Validation` reflecting the entity or validation type (e.g., `ProblemDetailsValidation`, `ProfileValidation`, `TodoItemValidation`)
- **Structure:** Define as a `public static class` with `public static` extension methods
- **Namespace:** Use `{ProjectName}.Tests.Utils.Validation` namespace
- **Placement:** Store in the `Tests.Utils.Validation` folder within the Test Utils project
- **Return Type:** Methods should return `bool` (always `true`) to enable method chaining and fluent syntax
- **Assertion Library:** Use FluentAssertions for all validation logic
- **Method Naming:** Use descriptive names like `ValidateContent`, `ValidateBadRequest`, `ValidateExpression`, etc.

### General Structure of a Validation Extension Class
A Validation extension class is a static class placed in the `Tests.Utils.Validation` folder. It contains static extension methods for a specific entity or result type, using assertion libraries to validate test outcomes. Each method should be named to clearly indicate its validation purpose and return a boolean for easy chaining.

**File Structure Template:**
```csharp
using FluentAssertions;
using MyProject.Core.Entities;
using MyProject.Adapters.HttpControllers.Entities;

namespace MyProject.Tests.Utils.Validation;

public static class EntityValidation
{
    // Validate entity against another entity
    public static bool ValidateContent(this Entity actual, Entity expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
    
    // Validate entity against a CreateDto with additional generated property checks
    public static bool ValidateContent(this Entity actual, EntityCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }
    
    // Validate entity against a PatchDto
    public static bool ValidateContent(this Entity actual, EntityPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
    
    // Validate entity against a PutDto
    public static bool ValidateContent(this Entity actual, EntityPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

**Key Patterns:**
- **Method Overloading:** Use the same method name (`ValidateContent`) with different parameter types to validate the same entity type against various input types (Entity, CreateDto, UpdateDto, etc.)
- **BeEquivalentTo:** Use for general property-by-property comparison when structure matches
- **Specific Assertions:** Add explicit assertions for generated or computed properties (Id, CreationDate, etc.)
- **DateTime Validation:** Use `BeCloseTo` with a tolerance (e.g., 5 seconds) for timestamp fields
- **Collections:** Use `BeEquivalentTo` for collections or `Contain` for partial matches

---

## Types of Validation Extensions

The following sections provide detailed examples of different validation extension types found in real-world projects. Use these as reference patterns when creating new validation extension classes.

---

### 1. ProblemDetailsValidation
**Purpose:** Validates API error responses encapsulated in `ProblemDetails` objects (ASP.NET Core standard error format).

**File Structure:**
```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace TodoApi.Tests.Utils.Validation;

public static class ProblemDetailsValidation
{
    // Basic BadRequest validation with detail message
    public static bool ValidateBadRequest(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("BadRequest");
        actual.Title.Should().Be("Bad Request Information");
        actual.Detail.Should().Be(detail);
        return true;
    }

    // BadRequest validation with instance path
    public static bool ValidateBadRequest(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateBadRequest(detail);
    }

    // UnprocessableEntity validation
    public static bool ValidateUnprocessableEntity(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("UnprocessableEntity");
        actual.Title.Should().Be("Operation could not be completed successfully");
        actual.Detail.Should().Be(detail);
        return true;
    }

    // Forbidden validation
    public static bool ValidateForbidden(this ProblemDetails actual, string detail, string instance)
    {
        actual.Type.Should().Be("Forbidden");
        actual.Title.Should().Be("User Action Not Allowed");
        actual.Status.Should().Be(403);
        actual.Detail.Should().Be(detail);
        actual.Instance.Should().Be(instance);
        return true;
    }

    // NotFound validation
    public static bool ValidateNotFound(this ProblemDetails actual, string detail, string instance)
    {
        actual.Type.Should().Be("NotFound");
        actual.Title.Should().Be("Not Found");
        actual.Status.Should().Be(404);
        actual.Detail.Should().Be(detail);
        actual.Instance.Should().Be(instance);
        return true;
    }
}
```

**Usage Examples:**
```csharp
// In a test method
var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
problemDetails.ValidateBadRequest("Invalid input data");
problemDetails.ValidateForbidden("User not authorized", "/api/items/123");
problemDetails.ValidateNotFound("Item not found", "/api/items/999");
```

**Key Patterns:**
- Method overloading for optional parameters (with/without instance path)
- Method chaining by calling one validation method from another
- Consistent property validation (Type, Title, Status, Detail, Instance)
- Always return `true` to allow fluent chaining

---

### 2. ValidationProblemDetailsValidation
**Purpose:** Validates model validation errors in `ValidationProblemDetails` (ASP.NET Core validation error format).

**File Structure:**
```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace TodoApi.Tests.Utils.Validation;

public static class ValidationProblemDetailsValidation
{
    // Validate that a specific property has a specific error message
    public static bool ValidateContains(this ValidationProblemDetails actual, string propertyName, string message)
    {
        actual.Errors.Should().ContainKey(propertyName);
        actual.Errors[propertyName].Should().Contain(message);
        return true;
    }
}
```

**Usage Examples:**
```csharp
// In a test method
var validationProblemDetails = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>();
validationProblemDetails.ValidateContains("Name", "The Name field is required.");
validationProblemDetails.ValidateContains("Email", "Invalid email format.");
```

**Key Patterns:**
- Validates dictionary-based error structures
- Uses `ContainKey` for property presence and `Contain` for message validation
- Allows for partial message matching within error arrays

---

### 3. Entity Validation (Domain Entities)
**Purpose:** Validates domain entities against other entities or DTOs for content equivalence.

**Example - TodoItemValidation:**
```csharp
using FluentAssertions;
using TodoApi.Adapters.HttpControllers.GroupActivities;
using TodoApi.Adapters.HttpControllers.TodoItems;
using TodoApi.Core.TodoItems;

namespace TodoApi.Tests.Utils.Validation;

public static class TodoItemValidation
{
    // Validate TodoItem against another TodoItem
    public static bool ValidateContent(this TodoItem actual, TodoItem expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate TodoItem against CreateDto (includes generated properties)
    public static bool ValidateContent(this TodoItem actual, TodoItemCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }
    
    // Validate TodoItem against GroupActivityCreateDto (different DTO type)
    public static bool ValidateContent(this TodoItem actual, GroupActivityCreateDto expected)
    {
        actual.Id.Should().NotBeEmpty();
        actual.Title.Should().Be(expected.Title);
        actual.Description.Should().Be(expected.Description);
        actual.DueDate.Should().Be(expected.DueDate);
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        actual.Completed.Should().BeFalse();
        return true;
    }

    // Validate TodoItem against PatchDto
    public static bool ValidateContent(this TodoItem actual, TodoItemPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate TodoItem against PutDto
    public static bool ValidateContent(this TodoItem actual, TodoItemPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

**Example - ProfileValidation:**
```csharp
using FluentAssertions;
using TodoApi.Adapters.HttpControllers.Profiles;
using TodoApi.Core.Profiles;

namespace TodoApi.Tests.Utils.Validation;

public static class ProfileValidation
{
    public static bool ValidateContent(this Profile actual, Profile expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
    
    public static bool ValidateContent(this Profile actual, ProfileCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    public static bool ValidateContent(this Profile actual, ProfilePatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
    
    public static bool ValidateContent(this Profile actual, ProfilePutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

**Usage Examples:**
```csharp
// Validate entity against entity
var actualItem = await repository.GetByIdAsync(id);
actualItem.ValidateContent(expectedItem);

// Validate entity against CreateDto
var createdItem = await repository.CreateAsync(createDto);
createdItem.ValidateContent(createDto);

// Validate entity against PatchDto
var updatedItem = await repository.UpdateAsync(id, patchDto);
updatedItem.ValidateContent(patchDto);
```

**Key Patterns:**
- **Method Overloading:** Same method name (`ValidateContent`) with different parameter types
- **BeEquivalentTo:** Primary assertion for structural comparison
- **Generated Properties:** Explicit validation for Id (NotBeEmpty) and timestamps (BeCloseTo)
- **Default Values:** Validation of expected default states (e.g., Completed.Should().BeFalse())
- **Timestamp Tolerance:** Use 5-second tolerance for CreationDate validation

---

### 4. DTO Validation
**Purpose:** Validates DTOs against other DTOs (useful for mapping or transformation tests).

**Example - ProfileCreateDtoValidation:**
```csharp
using FluentAssertions;
using TodoApi.Adapters.HttpControllers.Profiles;

namespace TodoApi.Tests.Utils.Validation;

public static class ProfileCreateDtoValidation
{
    public static bool ValidateContent(this ProfileCreateDto actual, ProfileCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

**Example - TodoItemPutDtoValidation:**
```csharp
using FluentAssertions;
using TodoApi.Adapters.HttpControllers.TodoItems;

namespace TodoApi.Tests.Utils.Validation;

public static class TodoItemPutDtoValidation
{
    public static bool ValidateContent(this TodoItemPutDto actual, TodoItemPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

**Usage Examples:**
```csharp
// Validate DTO mapping
var mappedDto = mapper.Map<ProfileCreateDto>(sourceDto);
mappedDto.ValidateContent(expectedDto);
```

**Key Patterns:**
- Simple equivalence validation
- Used primarily for mapper/transformation tests
- Can be extended with specific property validations if needed

---

### 5. Complex Entity Validation with Relationships
**Purpose:** Validates entities with related data or aggregated information.

**Example - GroupActivityDetailsDtoValidation:**
```csharp
using FluentAssertions;
using TodoApi.Adapters.HttpControllers.GroupActivities;
using TodoApi.Core.GroupActivities;
using TodoApi.Core.TodoItems;

namespace TodoApi.Tests.Utils.Validation;

public static class GroupActivityDetailsDtoValidation
{
    // Validate with a single related TodoItem
    public static bool ValidateContent(
        this GroupActivityDetailsDto groupActivityDetailsDto, 
        GroupActivity groupActivity, 
        TodoItem todoItem)
    {
        return ValidateContent(groupActivityDetailsDto, groupActivity, [todoItem]);
    }
    
    // Validate with multiple related TodoItems
    public static bool ValidateContent(
        this GroupActivityDetailsDto groupActivityDetailsDto, 
        GroupActivity groupActivity, 
        IEnumerable<TodoItem> todoItems)
    {
        groupActivityDetailsDto.Id.Should().Be(groupActivity.Id);
        groupActivityDetailsDto.Title.Should().Be(groupActivity.Title);
        groupActivityDetailsDto.Description.Should().Be(groupActivity.Description);
        groupActivityDetailsDto.DueDate.Should().Be(groupActivity.DueDate);
        groupActivityDetailsDto.ProfileIds.Should().BeEquivalentTo(todoItems.Select(x => x.ProfileId));
        groupActivityDetailsDto.TodoItemIds.Should().Contain(todoItems.Select(x => x.Id));
        return true;
    }
}
```

**Example - GroupActivityItemValidation:**
```csharp
using FluentAssertions;
using TodoApi.Core.GroupActivities;
using TodoApi.Core.TodoItems;

namespace TodoApi.Tests.Utils.Validation;

public static class GroupActivityItemValidation
{
    public static bool ValidateContent(
        this GroupActivityItem groupActivityItem, 
        GroupActivity groupActivity, 
        TodoItem todoItem)
    {
        groupActivityItem.Id.Should().NotBeEmpty();
        groupActivityItem.GroupActivityId.Should().Be(groupActivity.Id);
        groupActivityItem.ProfileId.Should().Be(todoItem.ProfileId);
        groupActivityItem.TodoItemId.Should().Be(todoItem.Id);
        return true;
    }
}
```

**Usage Examples:**
```csharp
// Validate aggregate DTO
var detailsDto = await service.GetGroupActivityDetailsAsync(id);
detailsDto.ValidateContent(groupActivity, todoItems);

// Validate relationship entity
var groupActivityItem = await repository.GetByIdsAsync(groupActivityId, todoItemId);
groupActivityItem.ValidateContent(groupActivity, todoItem);
```

**Key Patterns:**
- **Multiple Parameters:** Accept related entities as additional parameters
- **Collection Validation:** Use `BeEquivalentTo` for exact matches, `Contain` for partial matches
- **Collection Projections:** Use LINQ `.Select()` to extract specific properties for validation
- **Method Overloading:** Provide convenience methods for single vs. multiple related items
- **Relationship IDs:** Validate foreign key properties explicitly

---

### 6. ExpressionValidation (LINQ/Predicate Testing)
**Purpose:** Validates LINQ expressions or predicates by testing them against known test data.

**File Structure:**
```csharp
using System.Linq.Expressions;
using FluentAssertions;
using TodoApi.Core.TodoItems;
using TodoApi.Tests.Utils.TestData.Builders;

namespace TodoApi.Tests.Utils.Validation;

public static class ExpressionValidation
{
    // Validate expression with a success factor action
    public static bool ValidateExpression(
        this Expression<Func<TodoItem, bool>> expression, 
        Action<TodoItem> successFactor)
    {
        var compiledExpression = expression.Compile();
        var targetForSuccess = TodoItemBuilder.Random
            .With(successFactor)
            .Build();
        var targetForFailure = TodoItemBuilder.Random
            .Build();
        
        compiledExpression(targetForSuccess).Should().BeTrue();
        compiledExpression(targetForFailure).Should().BeFalse();
        
        return true;
    }

    // Validate expression with multiple success targets
    public static bool ValidateExpression(
        this Expression<Func<TodoItem, bool>> expression, 
        IEnumerable<TodoItem> targetsForSuccess)
    {
        var compiledExpression = expression.Compile();
        var targetForFailure = TodoItemBuilder.Random
            .Build();
        
        compiledExpression(targetForFailure).Should().BeFalse();
        foreach (var targetForSuccess in targetsForSuccess)
        {
            compiledExpression(targetForSuccess).Should().BeTrue();
        }
        
        return true;
    }
}
```

**Usage Examples:**
```csharp
// Test a filter expression
Expression<Func<TodoItem, bool>> expression = x => x.Completed == true;
expression.ValidateExpression(item => item.Completed = true);

// Test with multiple success cases
var completedItems = new[] { item1, item2, item3 };
expression.ValidateExpression(completedItems);
```

**Key Patterns:**
- **Expression Compilation:** Use `.Compile()` to convert expressions to executable delegates
- **Test Data Builders:** Leverage builder pattern for creating test data
- **Positive/Negative Testing:** Validate both success and failure cases
- **Action-Based Setup:** Use `Action<T>` to configure success scenarios
- **Multiple Assertions:** Test against multiple success targets for comprehensive validation

---

### 7. CreateDto-Based Entity Validation
**Purpose:** Validates that entities created from DTOs have correct properties, including generated values.

**Example - GroupActivityValidation:**
```csharp
using FluentAssertions;
using TodoApi.Adapters.HttpControllers.GroupActivities;
using TodoApi.Core.GroupActivities;

namespace TodoApi.Tests.Utils.Validation;

public static class GroupActivityValidation
{
    public static bool ValidateContent(
        this GroupActivity groupActivity, 
        GroupActivityCreateDto groupActivityCreateDto)
    {
        groupActivity.Title.Should().Be(groupActivityCreateDto.Title);
        groupActivity.Description.Should().Be(groupActivityCreateDto.Description);
        groupActivity.DueDate.Should().Be(groupActivityCreateDto.DueDate);
        groupActivity.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        groupActivity.Id.Should().NotBeEmpty();
        return true;
    }
}
```

**Usage Examples:**
```csharp
// Validate entity created from DTO
var createDto = new GroupActivityCreateDto { Title = "Test", Description = "Desc", DueDate = DateTime.UtcNow };
var created = await service.CreateAsync(createDto);
created.ValidateContent(createDto);
```

**Key Patterns:**
- Explicit property-by-property validation instead of `BeEquivalentTo`
- Validation of generated properties (Id, CreationDate)
- Validation of default values not present in CreateDto
- Use of `BeCloseTo` for timestamp validation

---

## Best Practices and Patterns

### When to Create a Validation Extension
- **One class per entity/DTO type:** Create `TodoItemValidation` for TodoItem, `ProfileValidation` for Profile, etc.
- **Reusable validations:** If the same validation logic is used in 2+ tests
- **Complex validation logic:** When validation involves multiple assertions or calculations
- **Relationship validation:** When validating aggregated data or related entities

### Naming Patterns
- **Class Name:** `{Type}Validation` (e.g., `ProblemDetailsValidation`, `TodoItemValidation`)
- **Method Name:** Use intent-based names:
  - `ValidateContent` - for entity/DTO content validation
  - `Validate{ErrorType}` - for error responses (e.g., `ValidateBadRequest`, `ValidateNotFound`)
  - `ValidateExpression` - for LINQ expression validation
  - `ValidateContains` - for collection/dictionary membership

### Method Overloading Strategy
Use method overloading to support different validation scenarios:
```csharp
// Same entity, different comparison targets
public static bool ValidateContent(this TodoItem actual, TodoItem expected) { }
public static bool ValidateContent(this TodoItem actual, TodoItemCreateDto expected) { }
public static bool ValidateContent(this TodoItem actual, TodoItemPatchDto expected) { }

// Same validation, different parameter combinations
public static bool ValidateBadRequest(this ProblemDetails actual, string detail) { }
public static bool ValidateBadRequest(this ProblemDetails actual, string detail, string instance) { }
```

### FluentAssertions Usage Patterns

**1. Structural Comparison:**
```csharp
actual.Should().BeEquivalentTo(expected);
```

**2. Property-by-Property Validation:**
```csharp
actual.Id.Should().Be(expected.Id);
actual.Title.Should().Be(expected.Title);
```

**3. Generated Property Validation:**
```csharp
actual.Id.Should().NotBeEmpty();  // GUIDs
actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));  // Timestamps
```

**4. Collection Validation:**
```csharp
actual.Items.Should().BeEquivalentTo(expected.Items);  // Exact match
actual.Items.Should().Contain(expected.Items);  // Partial match
actual.ProfileIds.Should().BeEquivalentTo(collection.Select(x => x.ProfileId));  // Projected values
```

**5. Dictionary/Error Validation:**
```csharp
actual.Errors.Should().ContainKey(propertyName);
actual.Errors[propertyName].Should().Contain(message);
```

### Return Type and Chaining
- **Always return `true`:** Enables fluent chaining in tests
- **Consistent return pattern:** Every validation method should return `bool`
```csharp
// Enables this test syntax:
Assert.True(actualItem.ValidateContent(expectedItem));

// Or direct usage without Assert:
actualItem.ValidateContent(expectedItem);
```

### Method Chaining Pattern
Implement method chaining by calling one validation from another:
```csharp
public static bool ValidateBadRequest(this ProblemDetails actual, string detail, string instance)
{
    actual.Instance.Should().Be(instance);
    return actual.ValidateBadRequest(detail);  // Chain to base validation
}
```

---

## Decision Guide: Choosing Validation Approaches

### When to use `BeEquivalentTo`:
- DTOs with matching structure (CreateDto → Entity with same properties)
- Entity-to-Entity comparisons
- When all properties should match

### When to use Property-by-Property validation:
- Generated properties need validation (Id, CreationDate)
- Partial property matching required
- Different structures being compared
- Custom validation logic for specific properties

### When to validate Collections:
- `BeEquivalentTo`: Exact collection match (order doesn't matter)
- `Contain`: Partial match (subset validation)
- Projected validation: Extract specific properties for comparison

---

## Summary

### Key Principles
1. **One Validation Class per Type:** Create focused validation classes for each entity/DTO type
2. **Use Method Overloading:** Support multiple validation scenarios with the same method name
3. **Return bool (true):** Enable fluent chaining and consistent test syntax
4. **Leverage FluentAssertions:** Use appropriate assertion methods for different validation needs
5. **Validate Generated Properties:** Explicitly check Ids, timestamps, and default values
6. **Support Relationships:** Provide validation methods that accept related entities
7. **Clear Naming:** Use descriptive class and method names that indicate validation intent
8. **Reusability First:** Centralize common validation logic for consistency across tests

### File Organization
```
Tests.Utils/
  Validation/
    ProblemDetailsValidation.cs
    ValidationProblemDetailsValidation.cs
    TodoItemValidation.cs
    ProfileValidation.cs
    GroupActivityValidation.cs
    GroupActivityDetailsDtoValidation.cs
    ExpressionValidation.cs
    ...
```

This approach ensures consistent, maintainable, and readable test validations across your codebase.

---
*Generated on 2026-02-12*
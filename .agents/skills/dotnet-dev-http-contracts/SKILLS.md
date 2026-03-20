---
name: dotnet-dev-http-contracts
description: This agent skill provides guidelines on HTTP contract development in .Net AspNetCore using the System.ComponentModel.DataAnnotations package. Guidelines in this skill follow the REST pattern.
---

# Skill Instructions

## 1. Naming Conventions
- Use descriptive names for DTOs: `EntityCreateDto`, `EntityPatchDto`, `EntityPutDto`, `EntityDetailsViewDto`.
- **Suffix with `Dto`** and prefix with the operation type (Create, Patch, Put).
- For view/response DTOs, use the pattern `EntityDetailsViewDto` to indicate it's a read-only representation.
- Entity name should be singular (e.g., `TodoItem`, `Profile`, `GroupActivity`).

## 2. Property Structuring & DataAnnotations
- Use public properties with `{ get; set; }`.
- Apply `[Required]` for mandatory fields that must be provided by the client.
- Use `[MaxLength(n)]` to enforce string length limits (e.g., `[MaxLength(50)]` for names, `[MaxLength(500)]` for descriptions).
- Apply `[EmailAddress]` for email validation.
- Use nullable types (`string?`, `Guid?`, `DateTime?`) for optional fields.
- For custom validations, create custom validation attributes (e.g., `[NotPastDate]`).

## 3. Nullability Guidelines
### CreateDto
- Use `required` keyword combined with `[Required]` attribute for mandatory fields.
- For optional fields that have default values, use nullable types without `required` (e.g., `public bool? Completed { get; set; }`).
- The `Id` property should be nullable (`Guid?`) to allow client-side ID generation or server-side generation.
- Required reference properties (like foreign keys) should be nullable Guid with required keyword: `public required Guid? ProfileId { get; set; }`.

### PatchDto
- **All properties must be nullable** to distinguish between "not updating" and "updating to null/default".
- Do not use `[Required]` attribute on any properties.
- Do not use `required` keyword on any properties.
- Apply validation attributes (like `[MaxLength]`) to ensure valid values when provided.

### PutDto
- Use `required` keyword combined with `[Required]` attribute for all mandatory fields.
- The `Id` property must be required and non-nullable: `public required Guid Id { get; set; }`.
- Non-nullable value types can omit `required` if they have a default value (e.g., `public bool Completed { get; set; }`).

### DetailsViewDto (Response DTOs)
- All properties should use `required` keyword to ensure they are always populated.
- Properties should be non-nullable unless the domain allows null.
- No validation attributes needed (these are response objects, not input).

## 4. Property Ordering Best Practices
Order properties logically within DTOs:
1. **Id properties first** (entity Id, then foreign key Ids)
2. **Core/required properties** (Title, Name, etc.)
3. **Descriptive properties** (Description, etc.)
4. **Collections** (ProfileIds, TodoItemIds, etc.)
5. **Temporal properties** (DueDate, CreationDate, etc.)
6. **Status/flags** (Completed, IsActive, etc.)

## 5. Collection Properties
- Use `IEnumerable<T>` for collections in DTOs (not `List<T>` or arrays).
- For CreateDto: Use `required` if the collection must be provided: `public required IEnumerable<Guid> ProfileIds { get; set; }`.
- For PatchDto: Collections should be nullable: `public IEnumerable<Guid>? ProfileIds { get; set; }`.
- For DetailsViewDto: Use `required` for collections: `public required IEnumerable<Guid> ProfileIds { get; set; }`.

## 6. DateTime Handling
- Use `DateTime` type (not `DateTimeOffset` unless timezone is critical).
- Apply custom validation attributes for business rules (e.g., `[NotPastDate]` for DueDate).
- In CreateDto, use nullable DateTime with required for fields that must be provided: `public required DateTime? DueDate { get; set; }`.
- In DetailsViewDto, use non-nullable DateTime: `public required DateTime DueDate { get; set; }`.

## 7. Serialization/Deserialization
- Ensure all DTOs have public properties and a parameterless constructor (implicit).
- Avoid non-serializable types.
- The use of `required` keyword is compatible with System.Text.Json serialization.

## 8. File Organization
- Place DTOs in a dedicated folder following the pattern: `/Adapters/HttpControllers/{EntityName}/ApiContracts.cs` or `/Adapters/HttpControllers/{EntityName}/HttpContracts.cs`.
- Group all DTOs for a single entity in one file.
- Keep DTOs separate from domain models.
- Use appropriate namespaces (e.g., `TodoApi.Adapters.HttpControllers.TodoItems`).

## 9. Custom Validation Attributes
- Create custom validation attributes for domain-specific rules.
- Place them in a shared location (e.g., `/Adapters/HttpControllers/ValidationAttributes`).
- Example: `[NotPastDate]` to ensure dates are not in the past.

### Custom Validation Attribute Example
```csharp
using System.ComponentModel.DataAnnotations;

namespace TodoApi.Adapters.HttpControllers.ValidationAttributes;

public class NotPastDateAttribute : ValidationAttribute
{
    public override bool IsValid(object value)
    {
        if (value is DateTime date)
        {
            return date.Date >= DateTime.Now.Date;
        }
        return true;
    }

    public override string FormatErrorMessage(string name)
    {
        return $"{name} cannot be in the past.";
    }
}
```


# Complete CRUD Contract Examples

## Example 1: Simple Entity (e.g. Profile)

### ProfileCreateDto
```csharp
public class ProfileCreateDto
{
    public Guid? Id { get; set; }
    [Required]
    [MaxLength(50)]
    public required string FirstName { get; set; }
    [Required]
    [MaxLength(50)]
    public required string LastName { get; set; }
    [Required]
    [MaxLength(50)] 
    public required string GithubUsername { get; set; }
    [Required]
    [MaxLength(100)]
    public required string Email { get; set; }
}
```

### ProfilePatchDto
```csharp
public class ProfilePatchDto
{
    [MaxLength(50)] 
    public string? FirstName { get; set; }
    [MaxLength(50)] 
    public string? LastName { get; set; }
    [MaxLength(50)] 
    public string? GithubUsername { get; set; }
    [MaxLength(100)]
    public string? Email { get; set; }
}
```

### ProfilePutDto
```csharp
public class ProfilePutDto
{
    [Required] 
    public required Guid Id { get; set; }
    [Required] 
    [MaxLength(50)] 
    public required string FirstName { get; set; }
    [Required] 
    [MaxLength(50)] 
    public required string LastName { get; set; }
    [Required] 
    [MaxLength(50)] 
    public required string GithubUsername { get; set; }
    [Required] 
    [MaxLength(100)] 
    public required string Email { get; set; }
}
```

### ProfileDetailsViewDto
```csharp
public class ProfileDetailsViewDto
{
    public required Guid Id { get; set; }
    public required string FirstName { get; set; }
    public required string LastName { get; set; }
    public required string GithubUsername { get; set; }
    public required string Email { get; set; }
}
```

## Example 2: Entity with Foreign Keys and Optional Fields (e.g. TodoItem)

### TodoItemCreateDto
```csharp
public class TodoItemCreateDto
{
    public Guid? Id { get; set; }
    [Required]
    public required Guid? ProfileId { get; set; }
    [Required]
    [MaxLength(50)]
    public required string Title { get; set; }
    [Required]
    [MaxLength(500)]
    public required string Description { get; set; }
    [Required]
    [NotPastDate]
    public required DateTime? DueDate { get; set; }
    public bool? Completed { get; set; }
}
```

### TodoItemPatchDto
```csharp
public class TodoItemPatchDto
{
    public Guid? ProfileId { get; set; }
    [MaxLength(50)]
    public string? Title { get; set; }
    [MaxLength(500)]
    public string? Description { get; set; }
    [NotPastDate]
    public DateTime? DueDate { get; set; }
    public bool? Completed { get; set; }
}
```

### TodoItemPutDto
```csharp
public class TodoItemPutDto
{
    [Required]
    public required Guid Id { get; set; }
    [Required]
    public required Guid ProfileId { get; set; }
    [Required]
    [MaxLength(50)]
    public required string Title { get; set; }
    [Required]
    [MaxLength(500)]
    public required string Description { get; set; }
    [Required]
    [NotPastDate]
    public required DateTime DueDate { get; set; }
    public bool Completed { get; set; }
}
```

### TodoItemDetailsViewDto
```csharp
public class TodoItemDetailsViewDto
{
    public required Guid Id { get; set; }
    public required Guid ProfileId { get; set; }
    public required string Title { get; set; }
    public required string Description { get; set; }
    public required bool Completed { get; set; }
    public required DateTime DueDate { get; set; }
    public required DateTime CreationDate { get; set; }
}
```

## Example 3: Entity with Collections (e.g. GroupActivity)

### GroupActivityCreateDto
```csharp
public class GroupActivityCreateDto
{
    public Guid? Id { get; set; }
    [Required] 
    [MaxLength(50)] 
    public required string Title { get; set; }
    [Required] 
    [MaxLength(500)] 
    public required string Description { get; set; }
    [Required] 
    public required DateTime DueDate { get; set; }
    [Required]
    public required IEnumerable<Guid> ProfileIds { get; set; }
}
```

### GroupActivityPatchDto
```csharp
public class GroupActivityPatchDto
{
    [MaxLength(50)]
    public string? Title { get; set; }
    [MaxLength(500)]
    public string? Description { get; set; }
    public DateTime? DueDate { get; set; }
    public IEnumerable<Guid>? ProfileIds { get; set; }
}
```

### GroupActivityPutDto
```csharp
public class GroupActivityPutDto
{
    [Required]
    public required Guid Id { get; set; }
    [Required]
    [MaxLength(50)]
    public required string Title { get; set; }
    [Required]
    [MaxLength(500)]
    public required string Description { get; set; }
    [Required]
    public required DateTime DueDate { get; set; }
    [Required]
    public required IEnumerable<Guid> ProfileIds { get; set; }
}
```

### GroupActivityDetailsDto
```csharp
public class GroupActivityDetailsDto
{
    public required Guid Id { get; set; }
    public required string Title { get; set; }
    public required string Description { get; set; }
    public required IEnumerable<Guid> ProfileIds { get; set; }
    public required IEnumerable<Guid> TodoItemIds { get; set; } 
    public required DateTime DueDate { get; set; }
    public required DateTime CreationDate { get; set; }
}
```

## Key Patterns Summary

### CreateDto Pattern
- Optional `Id` property for client-side generation: `public Guid? Id { get; set; }`
- Required fields use both `required` keyword and `[Required]` attribute
- Foreign keys: `public required Guid? ProfileId { get; set; }`
- DateTime fields: `public required DateTime? DueDate { get; set; }` (when validation needed)
- Optional flags: `public bool? Completed { get; set; }`
- Required collections: `public required IEnumerable<Guid> ProfileIds { get; set; }`

### PatchDto Pattern
- All properties are nullable
- No `required` keyword on any property
- No `[Required]` attributes
- Keep `[MaxLength]` and other format validators
- Example: `public string? Title { get; set; }`

### PutDto Pattern
- Required `Id`: `public required Guid Id { get; set; }`
- All business-required fields use `required` and `[Required]`
- Foreign keys are non-nullable: `public required Guid ProfileId { get; set; }`
- DateTime fields: `public required DateTime DueDate { get; set; }`
- Value type flags without required: `public bool Completed { get; set; }`

### DetailsViewDto Pattern
- All properties use `required` keyword
- No validation attributes needed
- Include computed/server-generated fields: `public required DateTime CreationDate { get; set; }`
- Collections: `public required IEnumerable<Guid> TodoItemIds { get; set; }`

## Validation Attribute Usage

### Common Attributes
- `[Required]` - Field must be provided (use with `required` keyword)
- `[MaxLength(n)]` - String length validation
- `[EmailAddress]` - Email format validation
- `[NotPastDate]` - Custom attribute for date validation

### When to Use Which Attributes
- **CreateDto**: `[Required]`, `[MaxLength]`, custom validators
- **PatchDto**: `[MaxLength]`, custom validators (NO `[Required]`)
- **PutDto**: `[Required]`, `[MaxLength]`, custom validators
- **DetailsViewDto**: No validation attributes needed


## Additional Recommendations
- Place all DTOs for a single entity in one file (e.g., `ApiContracts.cs` or `HttpContracts.cs`).
- Use XML comments for documentation on public DTOs and properties.
- Consider guidelines for DTO versioning and backward compatibility.
- Keep DTOs in the `/Adapters/HttpControllers/{EntityName}/` folder.
- Use proper namespace structure: `{ProjectName}.Adapters.HttpControllers.{EntityName}`.

## Common Pitfalls to Avoid

### ❌ Incorrect Patterns
```csharp
// DON'T: Use [Required] in PatchDto
public class EntityPatchDto {
    [Required]  // ❌ Wrong - prevents partial updates
    public string? Name { get; set; }
}

// DON'T: Omit required keyword with [Required]
public class EntityCreateDto {
    [Required]  // ❌ Incomplete - should also use 'required' keyword
    public string Name { get; set; }
}

// DON'T: Use List<T> for collections
public class EntityCreateDto {
    public List<Guid> ProfileIds { get; set; }  // ❌ Use IEnumerable<Guid>
}

// DON'T: Non-nullable foreign keys in CreateDto
public class EntityCreateDto {
    [Required]
    public required Guid ProfileId { get; set; }  // ❌ Should be Guid?
}

// DON'T: Validation attributes on DetailsViewDto
public class EntityDetailsViewDto {
    [Required]  // ❌ Not needed on response DTOs
    [MaxLength(50)]  // ❌ Not needed on response DTOs
    public required string Name { get; set; }
}
```

### ✅ Correct Patterns
```csharp
// DO: No [Required] in PatchDto
public class EntityPatchDto {
    [MaxLength(50)]  // ✅ Format validation only
    public string? Name { get; set; }
}

// DO: Use both required keyword and [Required] attribute
public class EntityCreateDto {
    [Required]
    [MaxLength(50)]
    public required string Name { get; set; }  // ✅ Both keywords
}

// DO: Use IEnumerable<T> for collections
public class EntityCreateDto {
    [Required]
    public required IEnumerable<Guid> ProfileIds { get; set; }  // ✅
}

// DO: Nullable Guid for foreign keys in CreateDto
public class EntityCreateDto {
    [Required]
    public required Guid? ProfileId { get; set; }  // ✅
}

// DO: No validation attributes on DetailsViewDto
public class EntityDetailsViewDto {
    public required string Name { get; set; }  // ✅ Clean response DTO
}
```

## Quick Decision Tree

### "Should I use `required` keyword?"
- **CreateDto**: YES for mandatory fields, NO for optional fields
- **PatchDto**: NEVER
- **PutDto**: YES for all mandatory fields (including Id)
- **DetailsViewDto**: ALWAYS

### "Should I use `[Required]` attribute?"
- **CreateDto**: YES for mandatory fields (with `required` keyword)
- **PatchDto**: NEVER
- **PutDto**: YES for all mandatory fields
- **DetailsViewDto**: NEVER

### "Should the property be nullable?"
- **CreateDto**: Id is nullable, foreign keys are nullable, optional fields are nullable
- **PatchDto**: ALL properties are nullable
- **PutDto**: Only truly optional fields are nullable (not Id or foreign keys)
- **DetailsViewDto**: Only if domain allows null

### "Should I use validation attributes like `[MaxLength]`?"
- **CreateDto, PatchDto, PutDto**: YES for format validation
- **DetailsViewDto**: NO (it's a response, not input)


---
*Generated on 2026-02-12*
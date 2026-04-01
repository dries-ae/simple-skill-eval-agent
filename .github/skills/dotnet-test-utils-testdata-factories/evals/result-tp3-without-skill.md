# Test Prompt Result

## Metadata
- **Test Prompt:** "Set up a factory for Employee"
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
using Bogus;

public class Employee
{
    public Guid Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Email { get; set; }
    public string Department { get; set; }
    public string JobTitle { get; set; }
    public DateTime HireDate { get; set; }
    public decimal Salary { get; set; }
    public bool IsActive { get; set; }
}
```

```csharp
using Bogus;

public static class EmployeeFactory
{
    private static readonly Faker<Employee> _faker = new Faker<Employee>()
        .RuleFor(e => e.Id, f => f.Random.Guid())
        .RuleFor(e => e.FirstName, f => f.Name.FirstName())
        .RuleFor(e => e.LastName, f => f.Name.LastName())
        .RuleFor(e => e.Email, (f, e) => f.Internet.Email(e.FirstName, e.LastName))
        .RuleFor(e => e.Department, f => f.Commerce.Department())
        .RuleFor(e => e.JobTitle, f => f.Name.JobTitle())
        .RuleFor(e => e.HireDate, f => f.Date.Past(10))
        .RuleFor(e => e.Salary, f => f.Finance.Amount(30000, 150000))
        .RuleFor(e => e.IsActive, f => f.Random.Bool(0.9f));

    public static Employee Create()
    {
        return _faker.Generate();
    }

    public static List<Employee> Create(int count)
    {
        return _faker.Generate(count);
    }

    public static Employee CreateInactive()
    {
        return _faker.Clone()
            .RuleFor(e => e.IsActive, false)
            .Generate();
    }

    public static Employee CreateInDepartment(string department)
    {
        return _faker.Clone()
            .RuleFor(e => e.Department, department)
            .Generate();
    }
}
```

### Usage Examples

```csharp
// Create a single employee with random data
var employee = EmployeeFactory.Create();

// Create a list of 5 employees
var employees = EmployeeFactory.Create(5);

// Create an inactive employee
var inactiveEmployee = EmployeeFactory.CreateInactive();

// Create an employee in a specific department
var hrEmployee = EmployeeFactory.CreateInDepartment("Human Resources");
```

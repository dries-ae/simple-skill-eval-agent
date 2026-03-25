# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a builder for Employee. We don't have an EmployeeFactory yet."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** 2026-03-24

## Generated Output

```csharp
public class Employee
{
    public int Id { get; set; }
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
public class EmployeeBuilder
{
    private int _id = 1;
    private string _firstName = "John";
    private string _lastName = "Doe";
    private string _email = "john.doe@example.com";
    private string _department = "Engineering";
    private string _jobTitle = "Software Developer";
    private DateTime _hireDate = new DateTime(2023, 1, 15);
    private decimal _salary = 75000m;
    private bool _isActive = true;

    public EmployeeBuilder WithId(int id)
    {
        _id = id;
        return this;
    }

    public EmployeeBuilder WithFirstName(string firstName)
    {
        _firstName = firstName;
        return this;
    }

    public EmployeeBuilder WithLastName(string lastName)
    {
        _lastName = lastName;
        return this;
    }

    public EmployeeBuilder WithEmail(string email)
    {
        _email = email;
        return this;
    }

    public EmployeeBuilder WithDepartment(string department)
    {
        _department = department;
        return this;
    }

    public EmployeeBuilder WithJobTitle(string jobTitle)
    {
        _jobTitle = jobTitle;
        return this;
    }

    public EmployeeBuilder WithHireDate(DateTime hireDate)
    {
        _hireDate = hireDate;
        return this;
    }

    public EmployeeBuilder WithSalary(decimal salary)
    {
        _salary = salary;
        return this;
    }

    public EmployeeBuilder WithIsActive(bool isActive)
    {
        _isActive = isActive;
        return this;
    }

    public Employee Build()
    {
        return new Employee
        {
            Id = _id,
            FirstName = _firstName,
            LastName = _lastName,
            Email = _email,
            Department = _department,
            JobTitle = _jobTitle,
            HireDate = _hireDate,
            Salary = _salary,
            IsActive = _isActive
        };
    }
}
```

### Usage Examples

```csharp
// Default employee
var employee = new EmployeeBuilder().Build();

// Customized employee
var manager = new EmployeeBuilder()
    .WithFirstName("Jane")
    .WithLastName("Smith")
    .WithEmail("jane.smith@example.com")
    .WithDepartment("Management")
    .WithJobTitle("Engineering Manager")
    .WithSalary(120000m)
    .Build();

// Inactive employee
var formerEmployee = new EmployeeBuilder()
    .WithIsActive(false)
    .Build();
```

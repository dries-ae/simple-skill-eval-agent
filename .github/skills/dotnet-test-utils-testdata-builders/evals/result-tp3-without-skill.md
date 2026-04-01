# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a TestDataBuilder for Employee."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
public class EmployeeBuilder
{
    private int _id = 1;
    private string _firstName = "John";
    private string _lastName = "Doe";
    private string _email = "john.doe@example.com";
    private string _department = "Engineering";
    private string _jobTitle = "Software Developer";
    private DateTime _dateOfBirth = new DateTime(1990, 1, 15);
    private DateTime _hireDate = new DateTime(2020, 6, 1);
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

    public EmployeeBuilder WithDateOfBirth(DateTime dateOfBirth)
    {
        _dateOfBirth = dateOfBirth;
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
            DateOfBirth = _dateOfBirth,
            HireDate = _hireDate,
            Salary = _salary,
            IsActive = _isActive
        };
    }

    public static EmployeeBuilder Default() => new EmployeeBuilder();

    public static implicit operator Employee(EmployeeBuilder builder) => builder.Build();
}
```

### Usage Example

```csharp
// Build with all defaults
var employee = EmployeeBuilder.Default().Build();

// Customize specific properties
var manager = EmployeeBuilder.Default()
    .WithFirstName("Jane")
    .WithLastName("Smith")
    .WithJobTitle("Engineering Manager")
    .WithDepartment("Engineering")
    .WithSalary(120000m)
    .Build();

// Using implicit conversion
Employee intern = EmployeeBuilder.Default()
    .WithJobTitle("Intern")
    .WithSalary(35000m)
    .WithHireDate(DateTime.Today);
```

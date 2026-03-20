# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the `ProjectSummaryDto` that aggregates data from a `Project` entity and its associated `Task[]` items. There is no ProjectFactory yet so please create that too."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### Domain Entities

```csharp
public class Project
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public DateTime StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public string Status { get; set; } = "Active";
    public List<TaskItem> Tasks { get; set; } = new();
}

public class TaskItem
{
    public Guid Id { get; set; }
    public Guid ProjectId { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public bool IsCompleted { get; set; }
    public int Priority { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? CompletedAt { get; set; }
}
```

### DTO

```csharp
public class ProjectSummaryDto
{
    public Guid ProjectId { get; set; }
    public string ProjectName { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public DateTime StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public int TotalTasks { get; set; }
    public int CompletedTasks { get; set; }
    public double CompletionPercentage { get; set; }
}
```

### ProjectFactory

```csharp
using Bogus;

public static class ProjectFactory
{
    private static readonly Faker<Project> _faker = new Faker<Project>()
        .RuleFor(p => p.Id, f => f.Random.Guid())
        .RuleFor(p => p.Name, f => f.Commerce.ProductName())
        .RuleFor(p => p.Description, f => f.Lorem.Sentence())
        .RuleFor(p => p.StartDate, f => f.Date.Past(1))
        .RuleFor(p => p.EndDate, (f, p) => f.Random.Bool(0.3f) ? f.Date.Future(1, p.StartDate) : null)
        .RuleFor(p => p.Status, f => f.PickRandom("Active", "Completed", "OnHold"))
        .RuleFor(p => p.Tasks, _ => new List<TaskItem>());

    private static readonly Faker<TaskItem> _taskFaker = new Faker<TaskItem>()
        .RuleFor(t => t.Id, f => f.Random.Guid())
        .RuleFor(t => t.Title, f => f.Lorem.Sentence(3))
        .RuleFor(t => t.Description, f => f.Lorem.Paragraph())
        .RuleFor(t => t.IsCompleted, f => f.Random.Bool())
        .RuleFor(t => t.Priority, f => f.Random.Int(1, 5))
        .RuleFor(t => t.CreatedAt, f => f.Date.Past(1))
        .RuleFor(t => t.CompletedAt, (f, t) => t.IsCompleted ? f.Date.Recent(30) : null);

    public static Project CreateProject()
    {
        return _faker.Generate();
    }

    public static Project CreateProjectWithTasks(int taskCount = 3)
    {
        var project = _faker.Generate();
        var tasks = _taskFaker.Generate(taskCount);
        foreach (var task in tasks)
        {
            task.ProjectId = project.Id;
        }
        project.Tasks = tasks;
        return project;
    }

    public static TaskItem CreateTask(Guid? projectId = null)
    {
        var task = _taskFaker.Generate();
        if (projectId.HasValue)
        {
            task.ProjectId = projectId.Value;
        }
        return task;
    }

    public static List<TaskItem> CreateTasks(int count, Guid? projectId = null)
    {
        var tasks = _taskFaker.Generate(count);
        if (projectId.HasValue)
        {
            foreach (var task in tasks)
            {
                task.ProjectId = projectId.Value;
            }
        }
        return tasks;
    }
}
```

### ProjectSummaryDtoBuilder

```csharp
public class ProjectSummaryDtoBuilder
{
    private Guid _projectId = Guid.NewGuid();
    private string _projectName = "Default Project";
    private string _status = "Active";
    private DateTime _startDate = DateTime.UtcNow.AddMonths(-1);
    private DateTime? _endDate = null;
    private int _totalTasks = 0;
    private int _completedTasks = 0;
    private double _completionPercentage = 0.0;

    public ProjectSummaryDtoBuilder WithProjectId(Guid projectId)
    {
        _projectId = projectId;
        return this;
    }

    public ProjectSummaryDtoBuilder WithProjectName(string projectName)
    {
        _projectName = projectName;
        return this;
    }

    public ProjectSummaryDtoBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public ProjectSummaryDtoBuilder WithStartDate(DateTime startDate)
    {
        _startDate = startDate;
        return this;
    }

    public ProjectSummaryDtoBuilder WithEndDate(DateTime? endDate)
    {
        _endDate = endDate;
        return this;
    }

    public ProjectSummaryDtoBuilder WithTotalTasks(int totalTasks)
    {
        _totalTasks = totalTasks;
        return this;
    }

    public ProjectSummaryDtoBuilder WithCompletedTasks(int completedTasks)
    {
        _completedTasks = completedTasks;
        return this;
    }

    public ProjectSummaryDtoBuilder WithCompletionPercentage(double completionPercentage)
    {
        _completionPercentage = completionPercentage;
        return this;
    }

    public ProjectSummaryDtoBuilder FromProject(Project project)
    {
        _projectId = project.Id;
        _projectName = project.Name;
        _status = project.Status;
        _startDate = project.StartDate;
        _endDate = project.EndDate;
        _totalTasks = project.Tasks.Count;
        _completedTasks = project.Tasks.Count(t => t.IsCompleted);
        _completionPercentage = _totalTasks > 0
            ? Math.Round((double)_completedTasks / _totalTasks * 100, 2)
            : 0.0;
        return this;
    }

    public ProjectSummaryDtoBuilder FromProjectWithTasks(Project project, TaskItem[] tasks)
    {
        _projectId = project.Id;
        _projectName = project.Name;
        _status = project.Status;
        _startDate = project.StartDate;
        _endDate = project.EndDate;
        _totalTasks = tasks.Length;
        _completedTasks = tasks.Count(t => t.IsCompleted);
        _completionPercentage = _totalTasks > 0
            ? Math.Round((double)_completedTasks / _totalTasks * 100, 2)
            : 0.0;
        return this;
    }

    public ProjectSummaryDto Build()
    {
        return new ProjectSummaryDto
        {
            ProjectId = _projectId,
            ProjectName = _projectName,
            Status = _status,
            StartDate = _startDate,
            EndDate = _endDate,
            TotalTasks = _totalTasks,
            CompletedTasks = _completedTasks,
            CompletionPercentage = _completionPercentage
        };
    }

    public static ProjectSummaryDtoBuilder Default() => new();

    public static ProjectSummaryDtoBuilder ForCompletedProject()
    {
        var project = ProjectFactory.CreateProjectWithTasks(5);
        foreach (var task in project.Tasks)
        {
            task.IsCompleted = true;
            task.CompletedAt = DateTime.UtcNow.AddDays(-1);
        }
        project.Status = "Completed";
        project.EndDate = DateTime.UtcNow;

        return new ProjectSummaryDtoBuilder().FromProject(project);
    }

    public static ProjectSummaryDtoBuilder ForActiveProjectWithMixedTasks()
    {
        var project = ProjectFactory.CreateProjectWithTasks(4);
        project.Tasks[0].IsCompleted = true;
        project.Tasks[1].IsCompleted = true;
        project.Tasks[2].IsCompleted = false;
        project.Tasks[3].IsCompleted = false;
        project.Status = "Active";

        return new ProjectSummaryDtoBuilder().FromProject(project);
    }
}
```

### Usage Examples

```csharp
// Simple default build
var dto = ProjectSummaryDtoBuilder.Default().Build();

// Build from a factory-generated project with tasks
var project = ProjectFactory.CreateProjectWithTasks(5);
var dto2 = ProjectSummaryDtoBuilder.Default()
    .FromProject(project)
    .Build();

// Build with specific overrides
var dto3 = ProjectSummaryDtoBuilder.Default()
    .WithProjectName("My Custom Project")
    .WithTotalTasks(10)
    .WithCompletedTasks(7)
    .WithCompletionPercentage(70.0)
    .Build();

// Use a preset for a completed project
var completedDto = ProjectSummaryDtoBuilder.ForCompletedProject().Build();

// Use a preset for an active project with mixed task states
var activeDto = ProjectSummaryDtoBuilder.ForActiveProjectWithMixedTasks().Build();
```

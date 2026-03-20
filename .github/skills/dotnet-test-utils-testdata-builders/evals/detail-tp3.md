## Detail: TP3 — `ProjectSummaryDto with missing factory`

### Test Prompt

"Generate a TestDataBuilder for the `ProjectSummaryDto` that aggregates data from a `Project` entity and its associated `Task[]` items. There is no ProjectFactory yet so please create that too."

### Generated Output (With Skill)

### File: `TestData/Factories/ProjectFactory.cs`

Generated using the `dotnet-test-utils-testdata-factories` skill because no `ProjectFactory` exists yet (guardrail G13).

```csharp
using Bogus;
using {Namespace}.Core.Projects;

namespace {Namespace}.Tests.Utils.TestData.Factories;

public static class ProjectFactory
{
    private static readonly Faker<Project> Generator = new Faker<Project>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Name, faker => faker.Lorem.Sentence(3))
        .RuleFor(x => x.Description, faker => faker.Rant.Review())
        .RuleFor(x => x.StartDate, faker =>
        {
            var dt = faker.Date.Past();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CreationDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Project Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            Name = "Default Project Name",
            Description = "Default Project Description",
            StartDate = new DateTime(),
            DueDate = new DateTime(),
            CreationDate = new DateTime()
        };

    public static Project Random
        => Generator.Generate();
}
```

### File: `TestData/Factories/TaskFactory.cs`

Also generated using the `dotnet-test-utils-testdata-factories` skill because a `TaskFactory` is required for the `Default` and `Random` presets of the `ProjectSummaryDtoBuilder` (guardrail G13).

```csharp
using Bogus;
using {Namespace}.Core.Tasks;

namespace {Namespace}.Tests.Utils.TestData.Factories;

public static class TaskFactory
{
    private static readonly Faker<Task> Generator = new Faker<Task>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.ProjectId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Title, faker => faker.Lorem.Sentence(3))
        .RuleFor(x => x.Description, faker => faker.Rant.Review())
        .RuleFor(x => x.Completed, faker => faker.Random.Bool())
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CreationDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Task Default
        => new()
        {
            Id = new Guid("66666666-ffff-ffff-ffff-666666666666"),
            ProjectId = ProjectFactory.Default.Id,
            Title = "Default Task Title",
            Description = "Default Task Description",
            Completed = false,
            DueDate = new DateTime(),
            CreationDate = new DateTime()
        };

    public static Task Random
        => Generator.Generate();
}
```

### File: `TestData/Builders/ProjectSummaryDtoBuilder.cs`

Complex DTO builder that aggregates data from a `Project` entity and its associated `Task[]` items (guardrails G2, G6, G8, G14).

```csharp
using {Namespace}.Adapters.HttpControllers.Projects;
using {Namespace}.Core.Projects;
using {Namespace}.Core.Tasks;
using {Namespace}.Tests.Utils.TestData.Factories;

namespace {Namespace}.Tests.Utils.TestData.Builders;

public static class ProjectSummaryDtoBuilder
{
    public static TestDataBuilder<ProjectSummaryDto> Default
        => From(ProjectFactory.Default, TaskFactory.Default);

    public static TestDataBuilder<ProjectSummaryDto> Random
        => From(ProjectFactory.Random, TaskFactory.Random);

    public static TestDataBuilder<ProjectSummaryDto> From(Project project, params Task[] tasks)
    {
        var data = new ProjectSummaryDto
        {
            Id = project.Id,
            Name = project.Name,
            Description = project.Description,
            StartDate = project.StartDate,
            DueDate = project.DueDate,
            CreationDate = project.CreationDate,
            TaskIds = tasks.Select(t => t.Id),
            TaskCount = tasks.Length,
            CompletedTaskCount = tasks.Count(t => t.Completed)
        };
        return new TestDataBuilder<ProjectSummaryDto>(data);
    }
}
```

### Usage Examples

```csharp
// Build with default values (one default task)
var defaultSummary = ProjectSummaryDtoBuilder.Default.Build();

// Build with random values (one random task)
var randomSummary = ProjectSummaryDtoBuilder.Random.Build();

// Build from specific project and tasks
var project = ProjectFactory.Default;
var tasks = new[] { TaskFactory.Default, TaskFactory.Random };
var summary = ProjectSummaryDtoBuilder.From(project, tasks)
    .With(dto => dto.Name = "Custom Project Name")
    .Build();

// Build with no tasks
var emptyProject = ProjectSummaryDtoBuilder.From(ProjectFactory.Random)
    .Build();

// Build from factory presets and customize
var customSummary = ProjectSummaryDtoBuilder.Default
    .With(dto => dto.Name = "Overridden Name")
    .With(dto => dto.TaskCount = 5)
    .Build();
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 18/18 (100%)
- **Without-skill pass rate:** 2/18 (11%)
- **Guardrails uniquely enforced by the skill:** G1, G2, G5, G6, G7, G8, G9, G10, G11, G12, G13, G15, G16, G17, G18, G19
- **Guardrails violated despite the skill:** None

The skill produced a dramatic improvement, with a 100% pass rate versus 11% without the skill. The without-skill output used a conventional non-static builder with per-property `WithXxx()` methods and no generic `TestDataBuilder<T>` base class, violating nearly every structural and architectural guardrail. The with-skill output precisely followed the complex DTO builder template, correctly used `params` for related entities, delegated to factory presets, and invoked the factory skill for missing dependencies.

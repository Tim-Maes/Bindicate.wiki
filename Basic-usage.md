# Basic Usage

After installing Bindicate, you can start using it to automatically register your services.

## Registering services

Add the following line in your application's startup code to register all services decorated with Bindicate attributes:

```csharp
builder.Services
    .AddAutowiringForAssembly(Assembly.GetExecutingAssembly())
    .Register();
```

## Service registration with Attributes

### Class-Only Registrations

Decorate your class with an attribute to register it with a specific lifetime.

```csharp
[AddTransient]
public class SimpleTaskRunner
{
    public void RunTask()
    {
        // Implementation
    }
}
```

### Interface Implementations

Decorate your class and specify the interface it implements

```sharp
[AddScoped(typeof(IMyTaskRunner))]
public class TaskRunner : IMyTaskRunner
{
    public void Run()
    {
        // Implementation
    }
}

public interface IMyTaskRunner
{
    void Run();
}
```


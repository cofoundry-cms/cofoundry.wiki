In order for Cofoundry to correctly configure itself with the hosting environment it needs to control the order in which certain configuration tasks are run. If you too want to tap into this startup process you can make use of `IStartupTask` classes.

This is particularly useful if you're creating a plugin or just want to keep your application code modular.

## Creating a Startup Task

Creating a startup task is as simple as creating a class that implements `IStartupTask`. Startup tasks are registered automatically with the DI container so you can take advantage of constructor injection. Here's an example of our startup task that bootstraps the `IMessageAggregator` framework:

```csharp
using Cofoundry.Web;

public class MessageSubscriptionInitializerStartupTask : IStartupTask
{
    private readonly IMessageSubscriptionInitializer _messageSubscriptionInitializer;

    public MessageSubscriptionInitializerStartupTask(
        IMessageSubscriptionInitializer messageSubscriptionInitializer
        )
    {
        _messageSubscriptionInitializer = messageSubscriptionInitializer;
    }
    
    /// <summary>
    /// An integer representing the ordering (lower values first). Can use custom 
    /// values but using the enum StartupTaskOrdering is recommended.
    /// </summary>
    public int Ordering
    {
        get { return (int)StartupTaskOrdering.Normal; }
    }

    public void Run(IAppBuilder app)
    {
        _messageSubscriptionInitializer.Initialize();
    }
}
```

## Startup Task Ordering

The `Ordering` property allows us to customize which order the tasks run in. Although it is possible to use an integer value, this should be used as a last resort and more commonly you should use the the values of the `StartupTaskOrdering` enum.
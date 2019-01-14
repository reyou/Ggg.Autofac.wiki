### AutofacModule registration

![](https://i.imgur.com/fuW2Pz1.png)
````
 public class AutofacModule : Module
    {
        /// <summary>Override to add registrations to the container.</summary>
        /// <remarks>
        /// Note that the ContainerBuilder parameter is unique to this module.
        /// </remarks>
        /// <param name="builder">The builder through which components can be
        /// registered.</param>
        protected override void Load(ContainerBuilder builder)
        {
            // The generic ILogger<TCategoryName> service was added to the ServiceCollection by ASP.NET Core.
            // It was then registered with Autofac using the Populate method in ConfigureServices.
            builder.Register(c => new ValuesService(c.Resolve<ILogger<ValuesService>>()))
                .As<IValuesService>()
                .InstancePerLifetimeScope();
        }
    }
````
***

### Application Execution
* https://autofac.readthedocs.io/en/latest/getting-started/index.html#structuring-the-application  

During application execution, you’ll need to make use of the components you registered. **You do this by resolving them from a lifetime scope.**

The container itself is a lifetime scope, and you can technically just resolve things right from the container. **It is not recommended to resolve from the container directly, however**.

However, **the container lives for the lifetime of your application**. If you resolve a lot of stuff directly from the container, you may end up with a lot of things hanging around waiting to be disposed. That’s not good (and you may see a “memory leak” doing that).

Instead, **create a child lifetime scope from the container and resolve from that**. When you’re done resolving components, dispose of the child scope and everything gets cleaned up for you.

(When you’re working with the Autofac integration libraries, this child scope creation is largely done for you so you don’t have to think about it.)

```
 private static void WriteDate()
        {
            // Create the scope, resolve your IDateWriter,
            // use it, then dispose of the scope.
            using (ILifetimeScope scope = Container.BeginLifetimeScope())
            {
                IDateWriter writer = scope.Resolve<IDateWriter>();
                writer.WriteDate();
            }
        }
```

* http://blog.ploeh.dk/2010/02/03/ServiceLocatorIsAnAntiPattern.aspx  

Note: generally speaking, service location is largely considered an anti-pattern ([see article](http://blog.ploeh.dk/2010/02/03/ServiceLocatorIsAnAntiPattern.aspx)). That is, **manually creating scopes everywhere and sprinkling use of the container through your code is not necessarily the best way to go**. Using the Autofac integration libraries you usually **won’t have to do what we did in the sample app above**. Instead, **things get resolved from a central, “top level” location in the application and manual resolution is rare**. Of course, how you design your app is up to you.

### Property injection
**Property injection is not recommended in the majority of cases**. Alternatives like the Null Object pattern, overloaded constructors or constructor parameter default values make it possible to create cleaner, “immutable” components with optional dependencies using constructor injection. **While constructor parameter injection is the preferred method of passing values to a component being constructed**, you can also use property or method injection to provide values.



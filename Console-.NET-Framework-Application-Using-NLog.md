### Introduction

The following example shows how to use NLog as a tracer for ``NTrace``.

It is used within a console application, but could be also used for other scenarios (even ASP.NET), as this adapter behaves like each other tracer.
In addition this example used an IoC approach which is much more how a real project would look like.

### Setup Dependencies

First of all this example sets up a DI environment. For this, [Autofac](https://autofac.org) is used. Please note that all examples will use this container for consistency. You are free to use your own favorite, of course.

    static private IContainer IocContainer;

    ...
    
    private static void SetupDependencies()
    {
      ContainerBuilder oBuilder = new ContainerBuilder();

      RegisterTypes(oBuilder);

      IocContainer = oBuilder.Build();
    }

    private static void RegisterTypes(ContainerBuilder builder)
    {
      if (builder == null)
      {
        throw new ArgumentNullException(nameof(builder));
      }

      builder.RegisterType<DefaultTraceManagementService>().As<ITraceManagementService>().SingleInstance();
      builder.RegisterType<DefaultTraceService>().As<ITraceService>().SingleInstance();
      builder.RegisterType<ApplicationDefaultService>().As<IApplicationService>().SingleInstance();
    }

Here all the required types are registered for later use. The ``ApplicationService`` would not be needed but fits in the DI approach to avoid dependencies within the application itself.

### Setup Trace-Management

After defining the dependencies the trace-setup can be defined. Here the ``NLog`` comes into play. Thus the NTrace-Adapter for NLog is added as a tracer. You are free to add additional if you need.

    private static void SetupTraceManagement()
    {
      ITraceManagementService oManagementService = IocContainer.Resolve<ITraceManagementService>();

      // add NLog tracer - configuration is done in app.config
      oManagementService.AddTracer(new NLogAdapter(LogManager.GetCurrentClassLogger()));

      // allow all types of messages to be written
      oManagementService.Categories = TraceCategories.All;
    }

The NLog-Logger is implementing the interface ``ILogger`` which is used for the ``NLogAdapter``. You can choose to configure ``NLog`` programmatically or - like in this case - use the application's configuration file. Please refer the ``NLog`` documentation of how to setup the configuration properly.

In this example I used a colored console logger to demonstrate its usage.

### Execution

The ``ApplicationService`` which is responsible for the runtime behavior is implementing ``IApplicationService``, including several methods: ``BeginApplication``, ``ExecuteApplication`` and ``EndApplication``

Each method writes some trace-messages and/or throws an example exception to demonstrate the outcome.

Here is an example of the ``ExecuteApplication`` implementation:

    public void ExecuteApplication()
    {
      this.TraceService.BeginMethod();

      try
      {
        this.TraceService.Info("This is an info message", TraceCategories.Method);
        this.TraceService.Warn("This is a warning message");
        this.TraceService.Error("This is an error message");
        this.TraceService.Info("This is a debug message");

        // raise exception to be catched in the main program
        throw new Exception("This is an example exception");
      }
      finally
      {
        this.TraceService.EndMethod();
      }
    }

When executing the application you see the following output:

![Figure 1](https://github.com/roedicker/NTrace/raw/develop/docs/Samples/Console%20Framework%20Application/Example-02/_assets/figure-01.png)

### Summary

This example demonstrates the usage of integrating ``NLog`` in the ``NTrace`` management. You can combine the build-in tracers with the adapters and also you are able to implement your own if required.

You can find the entire example here: [Example-02][example-docs] | [Example-02.zip][example-raw] :floppy_disk:

[example-docs]: https://github.com/roedicker/NTrace/tree/develop/docs/Samples/Console%20Framework%20Application/Example-02
[example-raw]: https://github.com/roedicker/NTrace/raw/develop/docs/Samples/Console%20Framework%20Application/Example-02.zip

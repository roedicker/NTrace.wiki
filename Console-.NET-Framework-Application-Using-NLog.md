### Introduction

The following example shows how to use NLog as a tracer for ``NTrace``.

It is used within a console application, but could be also used for other scenarios (even ASP.NET), as this adapter behaves like each other tracer.
In addition this example used an IoC approach which is much more how a real project would look like.

### Setup Dependencies

First of all this example sets up a DI environment. For this Autofac is used. Please note that all examples will use this container for consistency. You are free to use your own favorite, of course.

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

### Execution

### Summary


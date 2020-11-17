The simplest way to use ``NTrace`` for a .NET Framework console application is to instantiate a ``TraceManagementService`` and the ``TraceService`` itself.
The management service is used to setup the used tracers and also to define the behavior of the trace.

The following is initializing a trace service using a console tracer writing all messages:

    // initialize trace services
    TraceManagementService = new DefaultTraceManagementService();
    TraceService = new DefaultTraceService(TraceManagementService);

    // add tracers (e.g. console tracer)
    TraceManagementService.AddTracer(new ConsoleTracer());

    // configure tracing (e.g. trace all kind of messages)
    TraceManagementService.Categories = TraceCategories.All;

At the end of you application you should inform all the added tracers that they should stop writing any data. This could also include to flush data or close files properly. The specific behavior depends on the used tracers.

Notifying tracers end of writing trace massages is done via:

    // signal end of tracing
    TraceService.EndWrite();

Here is the entire application:

    using System;

    using NTrace;
    using NTrace.Services;

    namespace Example_01
    {
      public static class Program
      {
        private static ITraceManagementService TraceManagementService;
        private static ITraceService TraceService;

        public static void Main(string[] args)
        {
          BeginApplication();

          ExecuteApplication();

          EndApplication();
        }

        private static void BeginApplication()
        {
          // initialize trace services
          TraceManagementService = new DefaultTraceManagementService();
          TraceService = new DefaultTraceService(TraceManagementService);

          // add tracers (e.g. console tracer)
          TraceManagementService.AddTracer(new ConsoleTracer());

          // configure tracing (e.g. trace all kind of messages)
          TraceManagementService.Categories = TraceCategories.All;
        }

        private static void EndApplication()
        {
          // signal end of tracing
          TraceService.EndWrite();
        }

        private static void ExecuteApplication()
        {
          TraceService.BeginMethod();

          try
          {
            TraceService.Info("This is the execution of the application");
          }
          finally
          {
            TraceService.EndMethod();
          }
        }
      }
    }

Executing this application will output the following to the console:

    2020-11-17 12:12:45 INF   +----------------------------------------------------------------------------------+
    2020-11-17 12:12:45 INF   | ExecuteApplication                                                               |
    2020-11-17 12:12:45 INF   +----------------------------------------------------------------------------------+
    2020-11-17 12:12:45 INF   This is the execution of the application

You can find the entire example here: [Example-01][example-docs] | [Example-01.zip][example-raw] :floppy_disk:

[example-docs]: https://github.com/roedicker/NTrace/tree/develop/docs/Samples/Console%20Framework%20Application/Example-01
[example-raw]: https://github.com/roedicker/NTrace/raw/develop/docs/Samples/Console%20Framework%20Application/Example-01.zip

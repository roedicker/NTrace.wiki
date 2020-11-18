# NTrace Adapter for NLog

NTrace is open for extensions. So you can use the included trace adapter or write your own tracer. This section is about how to use NTrace in combination with the famous NLog package. See [NLog - Wiki](https://github.com/NLog/NLog/wiki) for more details.

The adapter implements the ``ITracer`` interface and wraps the NLog. Though this adapter supports writing messages for ``Error``, ``Warning`` and ``Info`` only.

By design it is recommended to use Dependency Injection, but you can manage this on your own.

As it implements the ``ITracer`` interface it can be used as any other tracer.

See a full explained example using this adapter in action here: [Console .NET Framework Application Using NLog][example-02]

[example-02]: https://github.com/roedicker/NTrace/wiki/Console-.NET-Framework-Application-Using-NLog

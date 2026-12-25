=======================================
AssemblyLoadContext and Lifetime Scopes
=======================================

In .NET Core `the AssemblyLoadContext was introduced <https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/understanding-assemblyloadcontext>`_, allowing developers to dynamically load and unload assemblies from their application. This is very useful for developers writing applications with plugin-based architectures.

In order to unload the assemblies in an ``AssemblyLoadContext`` when an assembly is no longer needed, no references to types in that assembly can be held by anything outside the loaded context. This includes Autofac, which by default holds a variety of internal references and caches for types that have been registered.

As of Autofac 7.0, we've added support for indicating to Autofac that a given lifetime scope represents types loaded for a given ``AssemblyLoadContext``; when a lifetime scope created for a specific ``AssemblyLoadContext`` is unloaded, Autofac will make a *best-effort* attempt to remove all references we hold for types from the loaded context, to allow the ``AssemblyLoadContext`` to be unloaded.

You indicate that a lifetime scope is for an ``AssemblyLoadContext`` with the new ``BeginLoadContextLifetimeScope`` method. Here's a full example:

.. sourcecode:: csharp

    //
    // In PluginDefinition project.
    //

    public interface IPlugin
    {
      void DoSomething();
    }

    //
    // In MyPlugin project.
    //

    public class MyPlugin : IPlugin
    {
        public void DoSomething()
        {
          Console.WriteLine("Hello World");
        }
    }

    //
    // In the application.
    //

    var builder = new ContainerBuilder();

    // Components defined in the "Default" load context will be available in load context lifetime scopes.
    builder.RegisterType<DefaultComponent>();

    var container = builder.Build();

    var loadContext = new AssemblyLoadContext("PluginContext", isCollectible: true);

    using (var scope = container.BeginLoadContextLifetimeScope(loadContext, builder =>
    {
      var pluginAssembly = loadContext.LoadFromAssemblyPath("plugins/MyPlugin.dll");

      builder.RegisterAssemblyTypes(pluginAssembly).AsImplementedInterfaces();
    }))
    {
      // The application should reference the PluginDefinition project, which means the
      // default load context will have loaded the IPlugin interface already. When the
      // MyPlugin assembly gets loaded it should share the same type and allow resolution
      // with the common interface.
      var plugin = scope.Resolve<IPlugin>();

      plugin.DoSomething();
    }

    loadContext.Unload();

.. note::

  If you capture a reference to any resolved components, or any types in the loaded assembly, outside Autofac it's highly likely you won't be able to unload your load context.

  AssemblyLoadContexts are tricky to use in such a way that unloading is guaranteed every time (whether using Autofac or not). See the dotnet documentation on `troubleshooting unloadability <https://learn.microsoft.com/en-us/dotnet/standard/assembly/unloadability#troubleshoot-unloadability-issues>`_ if you run into problems.

From Autofac 10, a load context scope looks up a service the way any child scope does, unless the service's type, key, or generic arguments come from its load context, such as ``IRepository<MyPlugin>`` or ``Func<MyPlugin>``. For those, it runs its own copy of each registration source above it rather than asking its parents. What the container's open generics, adapters, and decorators make for the plugin's types belongs to the load context scope and is released with it, including ``SingleInstance`` components.

Autofac can't tell that a service involves the plugin when nothing in the service names a plugin type. A registration source in the container that returns plugin types for an application's service, such as one that scans loaded assemblies for implementations of ``IPlugin``, keeps the load context alive, as does a keyed service whose key is an application object holding a plugin type. Register such a source in the load context scope, and use plugin types, or instances of them, as keys.

You can create additional lifetime scopes from your "load context scope" using the regular ``BeginLifetimeScope`` method, without needing to further track your load context.

That means you can load a plugin, then the plugin can resolve ``ILifetimeScope`` and create new scopes, with all the assembly metadata being isolated to that initial "load context scope".

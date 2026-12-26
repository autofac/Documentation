=======================================
AssemblyLoadContext and Lifetime Scopes
=======================================

An `AssemblyLoadContext <https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/understanding-assemblyloadcontext>`_ lets an application load plugin assemblies and unload them again. A collectible context unloads only once nothing outside it refers to its types, and that includes the container. A lifetime scope created with ``BeginLoadContextLifetimeScope`` keeps what Autofac holds for a load context's types in that scope, so the context can unload once the scope is disposed.

Autofac 7.0 added load context scopes, and Autofac 10 changed how they look up services; see :doc:`../whats-new/upgradingfrom9to10`. Autofac 10 has them only for applications on .NET 10 or later; earlier .NET versions get its ``netstandard2.1`` build, which doesn't include them.

Loading and Unloading a Plugin
==============================

.. sourcecode:: csharp

    //
    // In the PluginDefinition project, which the application and plugins both reference.
    //

    public interface IPlugin
    {
        void DoSomething();
    }

    public interface IRepository<T>
    {
    }

    public class Repository<T> : IRepository<T>
    {
    }

    //
    // In the MyPlugin project, built to plugins/MyPlugin.dll.
    //

    public class MyPlugin : IPlugin
    {
        private readonly IRepository<MyPlugin> _repository;

        public MyPlugin(IRepository<MyPlugin> repository)
        {
            _repository = repository;
        }

        public void DoSomething()
        {
            Console.WriteLine("Hello World");
        }
    }

    //
    // In the application.
    //

    using System.Runtime.CompilerServices;
    using System.Runtime.Loader;
    using Autofac;

    public static class PluginHost
    {
        public static void Main()
        {
            var builder = new ContainerBuilder();

            // The application's components, which plugins can use.
            builder.RegisterGeneric(typeof(Repository<>)).As(typeof(IRepository<>));

            using var container = builder.Build();

            RunPlugin(container, "plugins/MyPlugin.dll");

            // The plugin unloads at a later garbage collection, once nothing refers to its types.
        }

        // Keep everything that refers to the plugin in its own method, so no local variable in Main
        // still refers to it once this returns.
        [MethodImpl(MethodImplOptions.NoInlining)]
        private static void RunPlugin(ILifetimeScope container, string pluginPath)
        {
            // Only a collectible load context can unload.
            var loadContext = new AssemblyLoadContext("PluginContext", isCollectible: true);

            using (var scope = container.BeginLoadContextLifetimeScope(loadContext, builder =>
            {
                // Load the plugin while configuring the scope, and register its types only here.
                // LoadFromAssemblyPath needs an absolute path.
                var pluginAssembly = loadContext.LoadFromAssemblyPath(Path.GetFullPath(pluginPath));
                builder.RegisterAssemblyTypes(pluginAssembly).AsImplementedInterfaces();
            }))
            {
                // MyPlugin shares IPlugin with the application: the plugin's load context doesn't load
                // PluginDefinition itself, so it gets the copy the application uses.
                var plugin = scope.Resolve<IPlugin>();
                plugin.DoSomething();
            }

            // Disposing the scope disposed what it resolved and released Autofac's references to the
            // plugin's types, including the Repository<MyPlugin> that the container's registration made.
            // Unload the context only after that.
            loadContext.Unload();
        }
    }

``Unload`` only starts unloading. The context goes away at a later garbage collection, and only if nothing listed in :ref:`loadcontext-keep-alive` still refers to its types. ``BeginLoadContextLifetimeScope`` throws an ``InvalidOperationException`` for ``AssemblyLoadContext.Default``, whose assemblies never unload; use ``BeginLifetimeScope`` there.

How a Load Context Scope Differs from a Child Scope
===================================================

A load context scope behaves like any child lifetime scope, except for services that refer to a type from its load context. A service refers to a type when the type is the service type, one of its generic type arguments, or its array element type, or when the type, or an instance of it, is the service's key. ``IRepository<MyPlugin>``, ``Func<MyPlugin>``, ``IEnumerable<MyPlugin>``, and a service keyed with ``typeof(MyPlugin)`` all refer to ``MyPlugin``. ``IPlugin`` doesn't.

- The scope looks those services up itself, using the registrations and registration sources of the scopes above it, rather than asking those scopes. What the container's open generics, adapters such as ``Func<T>``, ``Lazy<T>``, and ``Owned<T>``, collections, and decorators make for them belongs to the load context scope and is released with it. In the example above, that's ``Repository<MyPlugin>``.
- A component made for one of those services is shared no higher than the load context scope. A ``SingleInstance`` component is one per load context scope, shared with the scopes created from it, and two load context scopes for the same load context each get their own. A component registered with ``InstancePerMatchingLifetimeScope`` for a scope above is kept in the load context scope instead.
- A registration source above the scope sees the scope's registrations when asked about one of those services, so it can find the plugin's own components.
- Every other service, including ``IPlugin`` and the application's own services, is looked up exactly as in any child scope, and a ``SingleInstance`` component for it is shared with the container.

A load context scope can be created from the container or from any lifetime scope. Create scopes from it with the usual ``BeginLifetimeScope``; they need no load context of their own, and a plugin can resolve ``ILifetimeScope`` to create them.

.. _loadcontext-keep-alive:

What Keeps a Load Context Alive
===============================

Autofac releases what it holds for a load context's types when the load context scope is disposed. The context stays loaded while any of these remain:

- References your code keeps to the plugin's types or instances, such as in a static field, an event handler, a cache, or a scope created from the load context scope that you hold on to. The .NET guide to `troubleshooting unloadability <https://learn.microsoft.com/en-us/dotnet/standard/assembly/unloadability#troubleshoot-unloadability-issues>`_ shows how to find them.
- Plugin types registered or resolved outside the load context scope, such as registering them in the container, or calling ``container.Resolve(typeof(IRepository<>).MakeGenericType(pluginType))``. Register and resolve the plugin's types only in the load context scope and the scopes created from it.
- A registration source in the container that returns plugin types for a service that doesn't refer to them, such as one that scans loaded assemblies for implementations of ``IPlugin``. The load context scope asks the container about ``IPlugin`` as any child scope would, and the container keeps what its source returns. Register such a source in the load context scope instead.
- A keyed service whose key is an application object holding a plugin type, such as a tuple. Use the plugin type itself, or an instance of it, as the key.

  .. sourcecode:: csharp

      using var scope = container.BeginLoadContextLifetimeScope(loadContext, builder =>
      {
          var pluginType = loadContext.LoadFromAssemblyPath(Path.GetFullPath(pluginPath)).GetType("MyPlugin");

          // Can unload: the key is the plugin type, so the service refers to it.
          builder.RegisterType(pluginType).Keyed<IPlugin>(pluginType);

          // Resolving this keeps the context alive. A tuple is an application type, so the scope asks
          // the container about the service, and the container keeps the key.
          builder.RegisterType(pluginType).Keyed<IPlugin>(("plugins", pluginType));
      });

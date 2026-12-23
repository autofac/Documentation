====================
Handling Concurrency
====================

Autofac is designed for use in highly-concurrent applications. The guidance below will help you be successful in these situations.

Component Registration
======================

``ContainerBuilder`` and ``ComponentRegistryBuilder`` **are not thread-safe** and are designed to be used only on a single thread at the time the application starts up. This is the most common scenario and works for almost all applications.

Service Resolution
==================

**All container operations are safe for use between multiple threads.**

To reduce locking overhead, each ``Resolve`` operation takes place in a 'context' that provides the dependency-resolution features of the container. This is the parameter provided to component registration delegates.

**Resolution context objects are single-threaded** and should **not** be used except during the course of a dependency resolution operation.

Avoid component registrations that store the context:

.. sourcecode:: csharp

    // THIS IS BROKEN - DON'T DO IT
    builder.Register(c => new MyComponent(c));

In the above example, the "c" ``IComponentContext`` parameter is being provided to MyComponent (which takes ``IComponent`` as a dependency).  This code is incorrect because the temporary "c" parameter will be reused.

Instead resolve ``IComponentContext`` from "c" to access the non-temporary context:

.. sourcecode:: csharp

    builder.Register(c =>
    {
      IContext threadSpecificContext = c.Resolve<IComponentContext>(); // access real context.
      return new MyComponent(threadSpecificContext);
    }

Take care also not to initialize components with closures over the "c" parameter, as any reuse of "c" will cause issues.

The container hierarchy mechanism further reduces locking, by maintaining local copies of the component registrations for any factory/container components. Once the initial registration copy has been made, a thread using an 'inner' container can create or access such components without blocking any other thread.

Shared Instances That Aren't Finished Yet
=========================================

A shared component, such as one registered with ``SingleInstance()`` or ``InstancePerLifetimeScope()``, is normally finished before any other thread can get it. Autofac builds it while holding a lock, and shares it only once its constructor, required properties, ``PropertiesAutowired()``, and ``OnActivating`` handlers have all run.

Two features share the instance first and finish it at the end of the resolve that created it:

- Properties set by ``PropertiesAutowired(PropertyWiringOptions.AllowCircularDependencies)``, including required properties from Autofac 10.0. Sharing the instance early is what lets the other side of a :doc:`circular dependency <circular-dependencies>` get it.
- ``OnActivated`` handlers.

Until that resolve finishes, another thread that resolves the same shared instance gets it with those properties unset and before its ``OnActivated`` handlers have run. Nothing reports this: the other thread just sees ``null`` properties. If setting one of those properties, or an ``OnActivated`` handler, throws, the instance stays shared in that state, and later resolves get it too.

To avoid this:

- Break the cycle instead of allowing it. Take a ``Lazy<T>`` or ``Func<T>`` on one side, so that dependency is resolved when first used, after the other component is finished. See :doc:`../resolve/relationships`. Don't use it in the constructor, which crashes the process; see :ref:`circular-dependencies-nested-resolve`.
- Resolve a ``SingleInstance()`` component once on a single thread before other threads can reach it, at application startup or with :doc:`AutoActivate() <../lifetime/startup>`. Every later resolve gets the finished instance. An ``InstancePerLifetimeScope()`` component is only at risk when several threads resolve from the same scope at once.
- Do work that other code relies on in ``OnActivating`` rather than ``OnActivated``. ``OnActivating`` runs before the instance is shared.

Lifetime Events
===============

When making use of the LifetimeEvents available, don't call back into the container in handlers for the ``Preparing``, ``Activating`` or ``Activated`` events: use the supplied ``IComponentContext`` instead.

Thread Scoped Services
======================

You can use Autofac to register services that are specific to a thread. The :doc:`instance lifetime scope <../lifetime/instance-scope>` page has more information on this.

Internals
=========

Keeping in mind the guidelines above, here's a little more specific information about thread safety and locking in Autofac.

Thread-Safe Types
=================

The following types are safe for concurrent access by multiple threads:

 * ``Container``
 * ``Disposer`` (default implementation of ``IDisposer``)
 * ``LifetimeScope`` (default implementation of ``ILifetimeScope``)

These types cover practically all of the runtime/resolution scenarios.

The following types are designed for single-threaded access at configuration time:

 * ``ContainerBuilder``
 * ``ComponentRegistryBuilder`` (default implementation of ``IComponentRegistryBuilder``)

So, a correct Autofac application will use a ``ContainerBuilder`` on a single thread to create the container at startup. Subsequent use of the container can occur on any thread.

Deadlock Avoidance
==================

Autofac is designed in such a way that deadlocks won't occur in normal use. This section is a guide for maintainers or extension writers.

Locks may be acquired in the following order:

 * A thread holding a lock for any of the following may not acquire any further locks:

   * ``Disposer``

 * A thread holding the lock for a ``LifetimeScope`` may subsequently acquire the lock for:

   * Its parent ``LifetimeScope``
   * Any of the items listed above

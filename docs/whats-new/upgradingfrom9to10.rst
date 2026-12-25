===================================
Upgrading from Autofac 9.x to 10.x
===================================

Registration Sources
====================

Autofac now asks a registration source for each service separately, so different services of one component can be initialized on different threads at once without returning a different component for each (`issue #1500 <https://github.com/autofac/Autofac/issues/1500>`_). The ``IRegistrationSource`` signature is unchanged, but what Autofac does with the result is not:

- What a source returns is added only for the service it was asked about. Before, a component that also exposed other services was added for them too, and the source was not asked about them. Components that don't expose the requested service are now ignored.
- A component that several services share must be returned as the same registration object for each of them. A source that builds a new registration on every call now gives each service its own component, so a single instance exposed as two services becomes two instances. See :doc:`../advanced/registration-sources`.
- The sources Autofac ships give each container their own registrations, even when one source is shared by two containers, such as one read from ``ComponentRegistry.Sources`` and registered in another. A source of your own that keeps registrations must do the same; see :doc:`../advanced/registration-sources`.
- ``AnyConcreteTypeNotAlreadyRegisteredSource`` only provides concrete types. If its ``RegistrationConfiguration`` adds interfaces, such as ``rb => rb.AsImplementedInterfaces()``, resolving the concrete type no longer makes those interfaces resolvable. Register the interfaces explicitly instead.
- An open generic service that doesn't determine every type argument of the implementation can't be resolved. For ``Fixed<T> : IA<T>, IFixed<int>`` registered as ``IA<>`` and ``IFixed<>``, ``IFixed<int>`` used to resolve once ``IA<int>`` had; now it never does. Open generic decorators behave the same way. Register the closed type instead: ``builder.RegisterType<Fixed<int>>().As<IA<int>>().As<IFixed<int>>()``.
- An open generic service is closed with the requested service's type arguments, whatever else was resolved before. For ``Reordered<T, U> : IA<T, U>, IB<U, T>, IC<T, U>`` with a variant ``IC<out T, in U>``, resolving ``IB<object, string>`` creates ``Reordered<string, object>``, which variance also lets serve as ``IC<object, string>``. It used to be added for ``IC<object, string>``, so ``IEnumerable<IC<object, string>>`` returned it, ``Reordered<object, string>``, or both, depending on what had been resolved first. Now it always returns ``Reordered<object, string>``. Register other closed types explicitly if you need them in the collection.
- An open generic decorator registered as more than one service decorates through each of them. For ``RegisterGenericDecorator(typeof(Decorator<>), typeof(IService<>), fromKey: "implementor").As(typeof(IService<>)).As(typeof(IOther<>))``, ``IOther<int>`` now resolves to the decorator over the ``IService<int>`` implementor, and appears in ``IEnumerable<IOther<int>>``. Before, it was registered only if ``IService<int>`` had been resolved first.

The sources Autofac ships, including open generics, adapters, and decorators, already follow these rules.

Load-Context Lifetime Scopes
============================

A scope from ``BeginLoadContextLifetimeScope`` now decides how to look up a service by the service itself. For a service whose type, key, or generic arguments come from a collectible load context that no load-context scope above was created for, the scope runs its own copy of each registration source above it rather than asking its parents. Every other service is looked up exactly as in an ordinary child scope. The context now unloads after resolving its types through open generics, adapters such as ``Func<T>`` and ``Lazy<T>``, decorators, and contravariance, and from under configured child scopes (`issue #1542 <https://github.com/autofac/Autofac/issues/1542>`_, `issue #1551 <https://github.com/autofac/Autofac/issues/1551>`_, `issue #1552 <https://github.com/autofac/Autofac/issues/1552>`_). What the container keeps for other services no longer depends on which scope looked them up first (`issue #1541 <https://github.com/autofac/Autofac/issues/1541>`_).

- What a container registration makes for a type from the load context belongs to the load-context scope, including ``SingleInstance`` components and instances a lifetime would share in a scope above, such as ``InstancePerMatchingLifetimeScope`` with an outer scope's tag. Sibling load-context scopes each get their own.
- A ``SingleInstance`` component that ``AnyConcreteTypeNotAlreadyRegisteredSource`` makes for a type outside the load context is shared with the container, whichever resolves it first. Before, the scope made its own if it resolved the type first.
- ``IPerScopeRegistrationSource`` is removed, and ``AnyConcreteTypeNotAlreadyRegisteredSource`` no longer implements it. Remove it from your own sources.
- A container registration source that returns the load context's types for a service of an application type, such as one that scans loaded assemblies for ``IPlugin``, keeps the context alive. Register it in the load-context scope instead. Before, this worked only for a source implementing ``IPerScopeRegistrationSource`` in a scope directly under the container.
- A keyed service whose key is an application object holding a type from the load context, such as a tuple, also keeps the context alive once the scope looks it up. Use the type itself, or an instance of a type from the load context, as the key.
- A registration source that throws during a load-context scope's lookup isn't asked again by the next lookup of that service, as in any other scope.

See :doc:`../advanced/scopes-loadcontexts`.

Decorator Registration
======================

``RegisterDecorator`` and ``RegisterGenericDecorator`` used to return ``void`` and now return a builder for configuring the decorator (`issue #1416 <https://github.com/autofac/Autofac/issues/1416>`_); see :doc:`../advanced/adapters-decorators`. The overloads that take a key are unchanged. Code that calls these methods needs only a recompile, unless it passes one as a method group where an ``Action`` is expected.

Registered Handlers and Deadlocks
=================================

A thread that looks up a service of a component while another thread is still raising ``Registered`` for it now waits for that thread. Before, it could get the component without the middleware or metadata the handler adds, or fail with "Component pipeline has not yet been built".

Don't resolve from the container inside a ``Registered`` handler. When threads wait for each other on Autofac's locks, Autofac now throws a ``DependencyResolutionException`` on one of them instead of letting them hang, including in cases that deadlocked in earlier versions. Besides handlers, this happens with registration sources and middleware sources that look up other services, and constructors that resolve from a lifetime scope they were given, when two threads do it at once. Waits that involve your own locks still deadlock. A registration source stopped this way is queried again; see :doc:`../advanced/registration-sources`. For handlers, see :doc:`../advanced/pipelines`.

An exception from a ``Registered`` or ``PipelineBuilding`` handler still leaves that component without a pipeline, so later resolves of any of its services fail. This now also happens when the lookup came from a load-context scope, where before the next lookup recreated the component.

Required Properties and Circular Dependencies
=============================================

On registrations using ``PropertiesAutowired(PropertyWiringOptions.AllowCircularDependencies)``, required properties are now set once the whole resolve has finished, like the other properties that option wires, so they can form circular dependencies (`issue #1380 <https://github.com/autofac/Autofac/issues/1380>`_). A required property that can't be supplied still fails the resolve before the instance is shared. ``OnActivating`` handlers, and components that use the instance during the same resolve, now see required properties unset; use ``OnActivated`` instead. Like the other properties that option sets, they can be unset when another thread gets the shared instance, and stay unset if resolving one throws; see :doc:`../advanced/concurrency`. Registrations without that option are unchanged; see :doc:`../register/prop-method-injection`.

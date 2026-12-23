=====================
Circular Dependencies
=====================

Circular dependencies are mutual runtime dependencies between components.

.. important::

  To resolve a circular dependency, Autofac shares one of the instances before its properties are set, and sets them at the end of the resolve. Until then, another thread that resolves the same instance gets it with those properties unset. If setting one throws, the instance stays shared without it. :doc:`concurrency` describes when this happens and how to avoid it, including breaking the cycle with ``Lazy<T>``.

Property/Property Dependencies
==============================

This is when you have one class (``DependsByProperty1``) that takes a property dependency of a second type (``DependsByProperty2``), and the second type (``DependsByProperty2``) has a property dependency of the first type (``DependsByProperty1``).

If you have this situation, there are some important things to remember:

 * **Make the property dependencies settable.** The properties must be writeable. From Autofac 10.0, they can also be :doc:`required properties <../register/prop-method-injection>`.
 * **Register the types using** ``PropertiesAutowired``. Be sure to set the behavior to allow circular dependencies.
 * **Neither type can be registered as** ``InstancePerDependency``. If either type is set to factory scope you won't get the results you're looking for (where the two types refer to each other). You can scope them however you like - ``SingleInstance``, ``InstancePerLifetimeScope``, or any other scope - just not factory.

Example:

.. sourcecode:: csharp

    class DependsByProp1
    {
      public DependsByProp2 Dependency { get; set; }
    }

    class DependsByProp2
    {
      public DependsByProp1 Dependency { get; set; }
    }

    // ...

    var cb = new ContainerBuilder();
    cb.RegisterType<DependsByProp1>()
      .InstancePerLifetimeScope()
      .PropertiesAutowired(PropertyWiringOptions.AllowCircularDependencies);
    cb.RegisterType<DependsByProp2>()
      .InstancePerLifetimeScope()
      .PropertiesAutowired(PropertyWiringOptions.AllowCircularDependencies);

Constructor/Property Dependencies
=================================

This is when you have one class (``DependsByCtor``) that takes a constructor dependency of a second type (``DependsByProperty``), and the second type (``DependsByProperty``) has a property dependency of the first type (``DependsByCtor``).

If you have this situation, there are some important things to remember:

 * **Make the property dependency settable.** The property on the type with the property dependency must be writeable.
 * **Register the type with the property dependency using** ``PropertiesAutowired``. Be sure to set the behavior to allow circular dependencies.
 * **Neither type can be registered as** ``InstancePerDependency``. If either type is set to factory scope you won't get the results you're looking for (where the two types refer to each other). You can scope them however you like - ``SingleInstance``, ``InstancePerLifetimeScope``, or any other scope - just not factory.

Example:

.. sourcecode:: csharp

    class DependsByCtor
    {
      public DependsByCtor(DependsByProp dependency) { }
    }

    class DependsByProp
    {
      public DependsByCtor Dependency { get; set; }
    }

    // ...

    var cb = new ContainerBuilder();
    cb.RegisterType<DependsByCtor>()
      .InstancePerLifetimeScope();
    cb.RegisterType<DependsByProp>()
      .InstancePerLifetimeScope()
      .PropertiesAutowired(PropertyWiringOptions.AllowCircularDependencies);

Constructor/Constructor Dependencies
====================================

Two types with circular constructor dependencies are **not supported**. You will get an exception when you try to resolve types registered in this manner.

You may be able to work around this using the DynamicProxy2 extension and some creative coding.

.. _circular-dependencies-nested-resolve:

Known Issue: Resolving in a Constructor
=======================================

Autofac finds a cycle only within one resolve. When a constructor resolves another service itself, through an injected ``IComponentContext``, ``ILifetimeScope``, ``Lazy<T>``, or ``Func<T>``, that starts a new resolve, and Autofac can't see a cycle that runs through it. If that service depends on the component being constructed, Autofac never throws: construction repeats until the stack runs out, and the process crashes with a ``StackOverflowException`` that can't be caught.

.. sourcecode:: csharp

    class A
    {
      // Crashes the process: resolving B needs an A, whose constructor resolves B again.
      public A(IComponentContext context) => context.Resolve<B>();
    }

    class B
    {
      public B(A a) { }
    }

To avoid this issue, don't resolve from the container in a constructor. Take the dependency as a constructor parameter instead, so Autofac reports the cycle as a ``DependencyResolutionException``. If you need a ``Lazy<T>`` or ``Func<T>`` to break a cycle, read ``Value`` or call the function only after the constructor returns. A registration delegate is not affected when it resolves through its ``c`` parameter, because that stays within the same resolve.

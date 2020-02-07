This .Net Standard library provides a service that can locate, resolve and inject dependencies.

> A dependency is a class that is used by another class. ie : in the MVC pattern, a controller that needs a service to update an entity.
>
> Dependency injection there will consist in dynamically creating an instance of the service and then inject it in the controler constructor.


# Install the library

## With the nuget package

_Comming soon !_

## From the source

[Installing from the source](./Installation/Install-From-The-Source.md)

# Use the library

## Class and method reference

Want to jump right in the code ? [It's right there](./Reference/Reference-Home.md)

## Long demo course

[[go there|Long-course]]
If you wish to follow a complete project, [go there](./Usage/Long-course.md)

## Short course :

Register a dependency :

```csharp
using Kuchulem.DotNet.DependencyInjectionService;

// register a transcient service (instanciated on each call)
DependencyInjectionService.Register<IServiceInterface, ServiceImplementation>();

// Register a singleton service (one single instance for the whole execution)
DependencyInjectionService.Singleton<ISingletonServiceInterface, SingletonServiceImplementation>();
```

Load a dependency :

```csharp
var service = DependencyInjectionService.Resolve<IServiceInterface>();
// For a singleton the same method is called.
// In that case the same instance is always returned
var singleton = DependencyInjectionService.Resolve<ISingletonServiceInterface>();
```

Inject dependencies to a service consumer class (not registered) :

```csharp
var serviceConsumer = DependencyInjectionService.Inject<ServiceConsumer>();
```
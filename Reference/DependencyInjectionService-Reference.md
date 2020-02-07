The central class for registering and resolving depedencies.

`DepedencyInjectionService` is a static class, no constructor is called.

Usage exemple :

```csharp
DependencyInjectionService.Register<IServiceInterface, ServiceImplementation>();
```

# Constructor

_Not applicable_

# Properties

_Not applicable_

# Methods

## Static methods

### Register

#### Usage

```csharp
void Register<TServiceInterface, TServiceImplementation>()
```

#### Description

This method will register a Transcient service that can then be loaded anywhere in the program.

#### parameters

`(Generic) TServiceInterface` : the interface the depedency will implement. It will also be the type returned by the `Resolve<TServiceInterface>()` method.

`(Generic) TServiceImplementation` : the implementation class that implements the `TServiceInterface` interface. The `Resolve<TServiceInterface>()` method will return an instance of the class, but the type will still be `TServiceInterface`. 

#### Returns

`void`

### Singleton

### Usage with generics only 

```csharp
void Singleton<TServiceInterface, TServiceImplementation>()
```

#### Description 
This method will register a Singleton service that can then be loaded anywhere in the program. As it is a singleton, the same instance will be returned by the `Resolve<TServiceInterface>()` method at each call. The instance is constructed on the first resolve and then passed to any other call.

#### Parameters

`(Generic) TServiceInterface` : the interface the depedency will implement. It will also be the type returned by the `Resolve<TServiceInterface>()` method.

`(Generic) TServiceImplementation` : the implementation class that implements the `TServiceInterface` interface. The `Resolve<TServiceInterface>()` method will return an instance of the class, but the type will still be `TServiceInterface`. 

#### Returns

`void`

### Usage with an instance

```csharp
void Singleton<TServiceInterface>(TServiceInterface implementation)
```

#### Description

This method will register a Singleton service that can then be loaded anywhere in the program. As it is a singleton, the instance passed as `implementation` parameter will be returned by the `Resolve<TServiceInterface>()` method at each call.

#### Parameters

`(Generic) TServiceInterface` : the interface the depedency will implement. It will also be the type returned by the `Resolve<TServiceInterface>()` method.

`(TServiceInterface) implementation` : an instance of any class implementing the `TServiceInterface` interface passed as generic. That instance will be used instead of constructing one on the first call. 

#### Returns

`void`

### Resolve

#### Usage

```csharp
TServiceInterface Resolve<TServiceInterface>()
```

#### Description

This method will resolve a dependency previously registered, either a transcient (registered with `Register` method) or a singleton (registered with `Singleton` method).

The `TServiceInterface` must have been registered previously.

#### parameters

`(Generic) TServiceInterface` : the interface the depedency will resolve. It will also be the type returned. 

#### Returns

`TServiceInterface` The implementation registered previously, either thranscient (on instance per call) or singleton (one instance for the whole program execution)

### Inject

#### Usage

```csharp
TServiceConsumer Inject<TServiceConsumer>()
```

#### Description

This method will inject any previously registered dependency to a newly created instance of `TServiceConsumer`.

The `TServiceConsumer` must be an instantiable class and do not need to be registered first.

#### parameters

`(Generic) TServiceConsumer` : the class to instanciate. 

#### Returns

`TServiceConsumer` The instanciated class with its dependencies resolved.
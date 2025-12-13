#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection')

## Resolver\<TType\> Class

A resolver to resolve a dependency to an instance\.

```csharp
public class Resolver<TType> : IdleOfTheAgesLib.DependencyInjection.IResolver<TType>, IdleOfTheAgesLib.DependencyInjection.IResolver
    where TType : class
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.Resolver_TType_.TType'></a>

`TType`

The type the resolver resolves for\.

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; Resolver\<TType\>

Implements [IdleOfTheAgesLib\.DependencyInjection\.IResolver&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1')[TType](Resolver_TType_#IdleOfTheAgesRuntime.DependencyInjection.Resolver_TType_.TType 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.TType')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1'), [IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')

| Constructors | |
| :--- | :--- |
| [Resolver\(\)](Resolver_TType_.Resolver_TType_#IdleOfTheAgesRuntime.DependencyInjection.Resolver_TType_.Resolver() 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.Resolver\(\)') | Initializes a new instance of the [Resolver&lt;TType&gt;](Resolver_TType_ 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>') class\. |
| [Resolver\(Type\)](Resolver_TType_.Resolver_TType_#IdleOfTheAgesRuntime.DependencyInjection.Resolver_TType_.Resolver(System.Type) 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.Resolver\(System\.Type\)') | Initializes a new instance of the [Resolver&lt;TType&gt;](Resolver_TType_ 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>') class\. |

| Properties | |
| :--- | :--- |
| [Factory](Resolver_TType_.Factory 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.Factory') | Gets or sets a factory that can be used to resolve the instance\. |
| [IsSingleton](Resolver_TType_.IsSingleton 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.IsSingleton') | Gets or sets a value indicating whether a boolean that indicates whether or not the target is a singleton\. |

| Methods | |
| :--- | :--- |
| [Resolve\(IServiceLibrary\)](Resolver_TType_.Resolve(IServiceLibrary) 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.Resolve\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | Resolves the dependency to the instance, creating a new one if one doesn't exist yet\. |
| [SetInstanceType\(Type\)](Resolver_TType_.SetInstanceType(Type) 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.SetInstanceType\(System\.Type\)') | Sets the type created instances should be\. |
| [ToInstance\(object\)](Resolver_TType_.ToInstance(object) 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.ToInstance\(object\)') | Sets the instance this resolver should use\. |

| Explicit Interface Implementations | |
| :--- | :--- |
| [IdleOfTheAgesLib\.DependencyInjection\.IResolver\.Resolve\(IServiceLibrary\)](Resolver_TType_.IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IServiceLibrary) 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.IdleOfTheAgesLib\.DependencyInjection\.IResolver\.Resolve\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | Resolves the dependency to the instance, creating a new one if one doesn't exist yet\. |

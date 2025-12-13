#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[Resolver&lt;TType&gt;](Resolver_TType_ 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>')

## Resolver\<TType\>\.Resolve\(IServiceLibrary\) Method

Resolves the dependency to the instance, creating a new one if one doesn't exist yet\.

```csharp
public TType Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.Resolver_TType_.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).serviceLibrary'></a>

`serviceLibrary` [IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

The [IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary') to obtain the dependencies from\.

Implements [Resolve\(IServiceLibrary\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1.resolve#idleoftheageslib-dependencyinjection-iresolver-1-resolve(idleoftheageslib-dependencyinjection-iservicelibrary) 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1\.Resolve\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)'), [Resolve\(IServiceLibrary\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver.resolve#idleoftheageslib-dependencyinjection-iresolver-resolve(idleoftheageslib-dependencyinjection-iservicelibrary) 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\.Resolve\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)')

#### Returns
[TType](Resolver_TType_#IdleOfTheAgesRuntime.DependencyInjection.Resolver_TType_.TType 'IdleOfTheAgesRuntime\.DependencyInjection\.Resolver\<TType\>\.TType')  
An instance of the dependency\.
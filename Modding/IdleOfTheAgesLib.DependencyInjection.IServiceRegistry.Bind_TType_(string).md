#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

## IServiceRegistry.Bind<TType>(string) Method

Obtains the [IResolver&lt;TType&gt;](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.md 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>') for the provided [TType](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind<TType>(string).TType') and [key](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).key 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind<TType>(string).key') combination.  
  
If no resolver exists, a new one will be created.  
  
Note that if no resolver exists and [TType](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind<TType>(string).TType') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving!

```csharp
IdleOfTheAgesLib.DependencyInjection.IResolver<TType> Bind<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType'></a>

`TType`

The type to get the resolver for.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific dependency required.

#### Returns
[IdleOfTheAgesLib.DependencyInjection.IResolver&lt;](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.md 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>')[TType](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind<TType>(string).TType')[&gt;](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.md 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>')  
The [IResolver&lt;TType&gt;](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_.md 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>') for the [TType](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind<TType>(string).TType') and [key](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).key 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind<TType>(string).key') combination.

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown if [TType](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind<TType>(string).TType') is null.
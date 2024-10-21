#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.Bind<TType>(string) Method

Obtains the [IdleOfTheAgesLib.DependencyInjection.IResolver&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver-1 'IdleOfTheAgesLib.DependencyInjection.IResolver`1') for the provided [TType](ServiceLibrary.Bind_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind<TType>(string).TType') and [key](ServiceLibrary.Bind_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).key 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind<TType>(string).key') combination.  
  
If no resolver exists, a new one will be created.  
  
Note that if no resolver exists and [TType](ServiceLibrary.Bind_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind<TType>(string).TType') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver<TType>> Bind<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType'></a>

`TType`

The type to get the resolver for.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific dependency required.

Implements [Bind&lt;TType&gt;(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind--1#IdleOfTheAgesLib_DependencyInjection_IServiceRegistry_Bind__1_System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind``1(System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.DependencyInjection.IResolver&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver-1 'IdleOfTheAgesLib.DependencyInjection.IResolver`1')[TType](ServiceLibrary.Bind_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind<TType>(string).TType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver-1 'IdleOfTheAgesLib.DependencyInjection.IResolver`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The [IdleOfTheAgesLib.DependencyInjection.IResolver&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver-1 'IdleOfTheAgesLib.DependencyInjection.IResolver`1') for the [TType](ServiceLibrary.Bind_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind<TType>(string).TType') and [key](ServiceLibrary.Bind_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).key 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind<TType>(string).key') combination.

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown if [TType](ServiceLibrary.Bind_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind<TType>(string).TType') is null.
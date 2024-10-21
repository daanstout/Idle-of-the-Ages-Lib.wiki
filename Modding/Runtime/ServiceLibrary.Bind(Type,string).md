#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.Bind(Type, string) Method

Obtains the [IdleOfTheAgesLib.DependencyInjection.IResolver](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver 'IdleOfTheAgesLib.DependencyInjection.IResolver') for the provided [type](ServiceLibrary.Bind(Type,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type, string).type') and [key](ServiceLibrary.Bind(Type,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).key 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type, string).key') combination.  
  
If no resolver exists, a new one will be created.  
  
Note that if no resolver exists and [type](ServiceLibrary.Bind(Type,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type, string).type') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> Bind(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to get the resolver for.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific dependency required.

Implements [Bind(Type, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind#IdleOfTheAgesLib_DependencyInjection_IServiceRegistry_Bind_System_Type,System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.DependencyInjection.IResolver](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver 'IdleOfTheAgesLib.DependencyInjection.IResolver')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The [IdleOfTheAgesLib.DependencyInjection.IResolver](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver 'IdleOfTheAgesLib.DependencyInjection.IResolver') for the [type](ServiceLibrary.Bind(Type,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type, string).type') and [key](ServiceLibrary.Bind(Type,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).key 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type, string).key') combination.

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown if [type](ServiceLibrary.Bind(Type,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type, string).type') is null.
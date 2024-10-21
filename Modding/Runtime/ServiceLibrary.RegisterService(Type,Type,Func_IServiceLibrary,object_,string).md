#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.RegisterService(Type, Type, Func<IServiceLibrary,object>, string) Method

Registers a service to the library.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService(System.Type interfaceType, System.Type? implementationType, System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object>? factory, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).interfaceType'></a>

`interfaceType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the interface.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).implementationType'></a>

`implementationType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the implementation.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).factory'></a>

`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IdleOfTheAgesLib.DependencyInjection.IServiceLibrary](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

A factory that is used to create the instance.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to store the service under.

Implements [RegisterService(Type, Type, Func&lt;IServiceLibrary,object&gt;, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService#IdleOfTheAgesLib_DependencyInjection_IServiceRegistry_RegisterService_System_Type,System_Type,System_Func{IdleOfTheAgesLib_DependencyInjection_IServiceLibrary,System_Object},System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,System.Func{IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,System.Object},System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.DependencyInjection.IResolver](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver 'IdleOfTheAgesLib.DependencyInjection.IResolver')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
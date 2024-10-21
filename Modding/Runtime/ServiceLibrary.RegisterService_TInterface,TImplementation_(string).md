#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.RegisterService<TInterface,TImplementation>(string) Method

Registers a service to the library.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface,TImplementation>(string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string).TInterface'></a>

`TInterface`

The type of the interface.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string).TImplementation'></a>

`TImplementation`

The type of the implementation.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to store the service under.

Implements [RegisterService&lt;TInterface,TImplementation&gt;(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService--2#IdleOfTheAgesLib_DependencyInjection_IServiceRegistry_RegisterService__2_System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService``2(System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.DependencyInjection.IResolver](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver 'IdleOfTheAgesLib.DependencyInjection.IResolver')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
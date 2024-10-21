#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.RegisterService<TInterface,TImplementation>(Func<IServiceLibrary,TInterface>, string) Method

Registers a service to the library.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface,TImplementation>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface>? factory, string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface'></a>

`TInterface`

The type of the interface.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TImplementation'></a>

`TImplementation`

The type of the implementation.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).factory'></a>

`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IdleOfTheAgesLib.DependencyInjection.IServiceLibrary](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TInterface](ServiceLibrary.RegisterService_TInterface,TImplementation_(Func_IServiceLibrary,TInterface_,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService<TInterface,TImplementation>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface>, string).TInterface')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

A factory that is used to create the instance.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to store the service under.

Implements [RegisterService&lt;TInterface,TImplementation&gt;(Func&lt;IServiceLibrary,TInterface&gt;, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService--2#IdleOfTheAgesLib_DependencyInjection_IServiceRegistry_RegisterService__2_System_Func{IdleOfTheAgesLib_DependencyInjection_IServiceLibrary,__0},System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService``2(System.Func{IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,``0},System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.DependencyInjection.IResolver](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IResolver 'IdleOfTheAgesLib.DependencyInjection.IResolver')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

## IServiceRegistry.RegisterService<TInterface,TImplementation>(Func<IServiceLibrary,TInterface>, string) Method

Registers a service to the library.

```csharp
IdleOfTheAgesLib.Result RegisterService<TInterface,TImplementation>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface>? factory, string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface'></a>

`TInterface`

The type of the interface.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TImplementation'></a>

`TImplementation`

The type of the implementation.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).factory'></a>

`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TInterface](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService<TInterface,TImplementation>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface>, string).TInterface')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

A factory that is used to create the instance.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to store the service under.

#### Returns
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the service was successfully registered, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.
#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

## IServiceRegistry.RegisterService<TInterface,TImplementation>(string) Method

Registers a service to the library.

```csharp
IdleOfTheAgesLib.Result RegisterService<TInterface,TImplementation>(string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string).TInterface'></a>

`TInterface`

The type of the interface.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string).TImplementation'></a>

`TImplementation`

The type of the implementation.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to store the service under.

#### Returns
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the service was successfully registered, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.
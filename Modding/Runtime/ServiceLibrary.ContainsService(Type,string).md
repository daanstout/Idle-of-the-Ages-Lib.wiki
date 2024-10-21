#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.ContainsService(Type, string) Method

Checks whether or not a service is registered with the given key.

```csharp
public bool ContainsService(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService(System.Type,string).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The service to check for.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService(System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to check with.

Implements [ContainsService(Type, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService#IdleOfTheAgesLib_DependencyInjection_IServiceLibrary_ContainsService_System_Type,System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type,System.String)')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the service exists, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.
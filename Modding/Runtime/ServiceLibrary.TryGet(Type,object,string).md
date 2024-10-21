#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.TryGet(Type, object, string) Method

Tries to get the instance for the requested [type](ServiceLibrary.TryGet(Type,object,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).type 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type, object, string).type').

```csharp
public bool TryGet(System.Type type, out object? result, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to get the instance for.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).result'></a>

`result` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

The instance.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific instance.

Implements [TryGet(Type, object, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet#IdleOfTheAgesLib_DependencyInjection_IServiceLibrary_TryGet_System_Type,System_Object@,System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,System.Object@,System.String)')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the instance was succesfully found. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.
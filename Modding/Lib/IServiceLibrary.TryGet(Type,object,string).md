#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

## IServiceLibrary.TryGet(Type, object, string) Method

Tries to get the instance for the requested [type](IServiceLibrary.TryGet(Type,object,string)#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type, object, string).type').

```csharp
bool TryGet(System.Type type, out object? result, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to get the instance for.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).result'></a>

`result` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

The instance.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific instance.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the instance was succesfully found. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.
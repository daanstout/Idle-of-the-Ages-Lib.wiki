#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

## IServiceLibrary.TryGet<TType>(TType, string) Method

Tries to get the instance for the requested [TType](IServiceLibrary.TryGet_TType_(TType,string)#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet<TType>(TType, string).TType').

```csharp
bool TryGet<TType>(out TType? result, string? key=null);
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType'></a>

`TType`

The type to get the instance for.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).result'></a>

`result` [TType](IServiceLibrary.TryGet_TType_(TType,string)#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet<TType>(TType, string).TType')

The instance.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific instance.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the instance was succesfully found. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.
#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.TryGet<TType>(TType, string) Method

Tries to get the instance for the requested [TType](ServiceLibrary.TryGet_TType_(TType,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet<TType>(TType, string).TType').

```csharp
public bool TryGet<TType>(out TType? result, string? key=null);
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).TType'></a>

`TType`

The type to get the instance for.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).result'></a>

`result` [TType](ServiceLibrary.TryGet_TType_(TType,string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet<TType>(TType, string).TType')

The instance.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific instance.

Implements [TryGet&lt;TType&gt;(TType, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet--1#IdleOfTheAgesLib_DependencyInjection_IServiceLibrary_TryGet__1___0@,System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet``1(``0@,System.String)')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the instance was succesfully found. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.
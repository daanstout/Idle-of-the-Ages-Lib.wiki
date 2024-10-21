#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.Get<TType>(string) Method

Gets the instance for the requested [TType](ServiceLibrary.Get_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get<TType>(string).TType').

```csharp
public TType Get<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).TType'></a>

`TType`

The type to get the instance for.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific instance.

Implements [Get&lt;TType&gt;(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get--1#IdleOfTheAgesLib_DependencyInjection_IServiceLibrary_Get__1_System_String_ 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get``1(System.String)')

#### Returns
[TType](ServiceLibrary.Get_TType_(string)#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get<TType>(string).TType')  
The requested instance.
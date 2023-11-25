#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection').[IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

## IServiceLibrary.Get<TType>(string) Method

Gets the instance for the requested [TType](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string)#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get<TType>(string).TType').

```csharp
TType Get<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType'></a>

`TType`

The type to get the instance for.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific instance.

#### Returns
[TType](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string)#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get<TType>(string).TType')  
The requested instance.
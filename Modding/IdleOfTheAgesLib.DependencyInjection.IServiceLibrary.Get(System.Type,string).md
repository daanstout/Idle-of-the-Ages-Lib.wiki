#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

## IServiceLibrary.Get(Type, string) Method

Gets the instance for the requested [type](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type, string).type').

```csharp
object Get(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to get the instance for.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific instance.

#### Returns
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
The requested instance.
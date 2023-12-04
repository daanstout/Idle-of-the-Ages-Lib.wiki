#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IElementLibrary](IElementLibrary 'IdleOfTheAgesLib.UI.IElementLibrary')

## IElementLibrary.RegisterElement(Type, Type, string) Method

Registers an element to the library.

```csharp
IdleOfTheAgesLib.Result RegisterElement(System.Type interfaceType, System.Type elementType, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement(System.Type,System.Type,string).interfaceType'></a>

`interfaceType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the interface of the element to register.

<a name='IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement(System.Type,System.Type,string).elementType'></a>

`elementType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the element to register.

<a name='IdleOfTheAgesLib.UI.IElementLibrary.RegisterElement(System.Type,System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key of the element.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
A [Result](Result 'IdleOfTheAgesLib.Result') object to check if the call was successful.
#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IElementLibrary](IElementLibrary 'IdleOfTheAgesLib.UI.IElementLibrary')

## IElementLibrary.GetElement(Type, string) Method

Gets the element registered for the provided interface.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Elements.IElement> GetElement(System.Type interfaceType, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IElementLibrary.GetElement(System.Type,string).interfaceType'></a>

`interfaceType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The interface to get the element for.

<a name='IdleOfTheAgesLib.UI.IElementLibrary.GetElement(System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key the element is stored under.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[IElement](IElement 'IdleOfTheAgesLib.UI.Elements.IElement')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The requested element.
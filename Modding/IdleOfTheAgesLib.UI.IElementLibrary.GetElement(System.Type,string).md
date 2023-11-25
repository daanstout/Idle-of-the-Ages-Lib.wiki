#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IElementLibrary](IdleOfTheAgesLib.UI.IElementLibrary.md 'IdleOfTheAgesLib.UI.IElementLibrary')

## IElementLibrary.GetElement(Type, string) Method

Gets the element registered for the provided interface.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.IElement> GetElement(System.Type interfaceType, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IElementLibrary.GetElement(System.Type,string).interfaceType'></a>

`interfaceType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The interface to get the element for.

<a name='IdleOfTheAgesLib.UI.IElementLibrary.GetElement(System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key the element is stored under.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[IElement](IdleOfTheAgesLib.UI.IElement.md 'IdleOfTheAgesLib.UI.IElement')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested element.
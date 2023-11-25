#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IElementLibrary](IdleOfTheAgesLib.UI.IElementLibrary.md 'IdleOfTheAgesLib.UI.IElementLibrary')

## IElementLibrary.GetElement<TElement>(string) Method

Gets the element registered for the provided interface.

```csharp
IdleOfTheAgesLib.Result<TElement> GetElement<TElement>(string? key=null)
    where TElement : IdleOfTheAgesLib.UI.IElement;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.IElementLibrary.GetElement_TElement_(string).TElement'></a>

`TElement`

The interface to get the element for.
#### Parameters

<a name='IdleOfTheAgesLib.UI.IElementLibrary.GetElement_TElement_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key the element is stored under.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[TElement](IdleOfTheAgesLib.UI.IElementLibrary.GetElement_TElement_(string).md#IdleOfTheAgesLib.UI.IElementLibrary.GetElement_TElement_(string).TElement 'IdleOfTheAgesLib.UI.IElementLibrary.GetElement<TElement>(string).TElement')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested element.
#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IUIService](IdleOfTheAgesLib.UI.IUIService.md 'IdleOfTheAgesLib.UI.IUIService')

## IUIService.GetElement<TElement>(string) Method

Gets an element that has been spawned.

```csharp
IdleOfTheAgesLib.Result<TElement> GetElement<TElement>(string identifier)
    where TElement : IdleOfTheAgesLib.UI.Element;
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.IUIService.GetElement_TElement_(string).TElement'></a>

`TElement`

The type of the element to obtain.
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIService.GetElement_TElement_(string).identifier'></a>

`identifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The unique identifier of the element.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[TElement](IdleOfTheAgesLib.UI.IUIService.GetElement_TElement_(string).md#IdleOfTheAgesLib.UI.IUIService.GetElement_TElement_(string).TElement 'IdleOfTheAgesLib.UI.IUIService.GetElement<TElement>(string).TElement')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested element.
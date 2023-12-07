#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IUIService](IUIService 'IdleOfTheAgesLib.UI.IUIService')

## IUIService.GetElement<TElement>(string) Method

Gets an element that has been spawned.

```csharp
IdleOfTheAgesLib.Result<TElement> GetElement<TElement>(string identifier)
    where TElement : IdleOfTheAgesLib.UI.Elements.Element;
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
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[TElement](IUIService.GetElement_TElement_(string)#IdleOfTheAgesLib.UI.IUIService.GetElement_TElement_(string).TElement 'IdleOfTheAgesLib.UI.IUIService.GetElement<TElement>(string).TElement')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The requested element.
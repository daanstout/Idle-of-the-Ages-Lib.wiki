#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IUIService](IdleOfTheAgesLib.UI.IUIService.md 'IdleOfTheAgesLib.UI.IUIService')

## IUIService.GetElement(string) Method

Gets an element that has been spawned.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Element> GetElement(string identifier);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIService.GetElement(string).identifier'></a>

`identifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The unique identifier of the element.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[Element](IdleOfTheAgesLib.UI.Element.md 'IdleOfTheAgesLib.UI.Element')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested element.
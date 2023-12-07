#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI').[IUIService](IUIService 'IdleOfTheAgesLib.UI.IUIService')

## IUIService.GetElement(string) Method

Gets an element that has been spawned.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Elements.Element> GetElement(string identifier);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IUIService.GetElement(string).identifier'></a>

`identifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The unique identifier of the element.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[Element](Element 'IdleOfTheAgesLib.UI.Elements.Element')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The requested element.
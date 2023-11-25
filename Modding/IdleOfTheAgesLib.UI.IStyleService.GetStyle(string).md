#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[IStyleService](IdleOfTheAgesLib.UI.IStyleService.md 'IdleOfTheAgesLib.UI.IStyleService')

## IStyleService.GetStyle(string) Method

Gets a style based on it's identifier.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Styles.IStyleEntry> GetStyle(string style);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.IStyleService.GetStyle(string).style'></a>

`style` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The style to request.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[IStyleEntry](IdleOfTheAgesLib.UI.Styles.IStyleEntry.md 'IdleOfTheAgesLib.UI.Styles.IStyleEntry')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested style.
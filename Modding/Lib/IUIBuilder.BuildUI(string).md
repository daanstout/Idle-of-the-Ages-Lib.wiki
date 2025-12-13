#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.UI\.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib\.UI\.Services').[IUIBuilder](IUIBuilder 'IdleOfTheAgesLib\.UI\.Services\.IUIBuilder')

## IUIBuilder\.BuildUI\(string\) Method

Builds a piece of UI based on the provided template\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Models.IUIElement> BuildUI(string templateID);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IUIBuilder.BuildUI(string).templateID'></a>

`templateID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The template to use\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IUIElement](IUIElement 'IdleOfTheAgesLib\.UI\.Models\.IUIElement')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The created UI element\.
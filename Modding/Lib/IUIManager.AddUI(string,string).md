#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.UI\.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib\.UI\.Services').[IUIManager](IUIManager 'IdleOfTheAgesLib\.UI\.Services\.IUIManager')

## IUIManager\.AddUI\(string, string\) Method

Adds a UI screen to the game\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Models.IUIElement> AddUI(string parentID, string templateID);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IUIManager.AddUI(string,string).parentID'></a>

`parentID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the parent element to add the UI to\.

<a name='IdleOfTheAgesLib.UI.Services.IUIManager.AddUI(string,string).templateID'></a>

`templateID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the template to add\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IUIElement](IUIElement 'IdleOfTheAgesLib\.UI\.Models\.IUIElement')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The newly created UI element\.
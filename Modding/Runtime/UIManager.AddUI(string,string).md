#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.UI\.Services](IdleOfTheAgesRuntime.UI.Services 'IdleOfTheAgesRuntime\.UI\.Services').[UIManager](UIManager 'IdleOfTheAgesRuntime\.UI\.Services\.UIManager')

## UIManager\.AddUI\(string, string\) Method

Adds a UI screen to the game\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Models.IUIElement> AddUI(string parentID, string templateID);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Services.UIManager.AddUI(string,string).parentID'></a>

`parentID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the parent element to add the UI to\.

<a name='IdleOfTheAgesRuntime.UI.Services.UIManager.AddUI(string,string).templateID'></a>

`templateID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the template to add\.

Implements [AddUI\(string, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ui.services.iuimanager.addui#idleoftheageslib-ui-services-iuimanager-addui(system-string-system-string) 'IdleOfTheAgesLib\.UI\.Services\.IUIManager\.AddUI\(System\.String,System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.UI\.Models\.IUIElement](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ui.models.iuielement 'IdleOfTheAgesLib\.UI\.Models\.IUIElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
The newly created UI element\.